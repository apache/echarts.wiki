之前[canvas的包围盒计算](https://github.com/ecomfe/echarts/wiki/canvas%E4%B8%ADbounding-box%E7%9A%84%E8%AE%A1%E7%AE%97)一文中说过canvas作为一个比较底层的api，除了画图，其它什么都做不了，同样也不能像svg那样提供方便的鼠标事件。

模拟像dom那样的click，mouseover，mouseout等事件最关键的就是实现鼠标的拾取，如果只想像dom那样只做包围盒的拾取（鼠标在元素的包围盒里就触发事件）。在前文的基础上计算出每个图元的包围盒后就可以比较轻松的实现，但是如果想要做精确的拾取的话，就需要上一些奇技淫巧了，同样的根据不同类型的图形来说。

对于直线，圆，多边形，相交测试的算法很常见，而且速度也很快，所以没什么问题，但是对于带贝塞尔曲线的复杂图形，单纯通过数学计算可能就比较吃紧了，但是canvas非常贴心的提供了一个叫`isPointInPath`的方法，只要重绘一下这个图形，然后使用`isPointInPath`这个方法判断鼠标是否在path上。

使用`isPointInPath`的优点很多，比如单次判断很高效，还有比较通用，可以先用包围盒判断做粗略的筛选（还可以加入四叉树加速判断）。但是也有个不大的缺点就是如果只是像判断鼠标是否在线上的话就做不到了，而且如果某个图元的绘制很复杂，又要每次mousemove做相交判断，就会效率比较低下，不过这些场景都不太常见。

不过这篇文章主要要说的是另一个更加通用的方案，基于像素的拾取，最早接触这个概念是在Google Body中提到的GPU Picking，[这篇文章](https://docs.google.com/document/d/1abAaOgoYewyrP3gTbzgtyS0i93RzZuLrfEvopKeivAw/edit)中有讲到，尽管这个是WebGL的，但是思路差不多，大致就是对于场景中的每个图元，给它一个int的id，然后把这个id pack成一个rgb值，把这个rgb值作为绘制的颜色, 然后按照绘制的顺序把场景重新绘制一遍到一个看不见的画布上。接着只要在需要拾取的时候获取鼠标位置像素的rgb值，然后再unpack成id，最后就可以根据这个id索引到拾取到的元素。

绕了一堆，具体到canvas中的实现

+	创建一个看不见的同样大小的画布ghostCanvas
<pre>
var ctx = ghostCanvas.getContext("2d");
</pre>

+ 每次绘制场景的时候(先假设所有元素是线性存储的)，在ghostCanvas上也做一遍绘制

<pre>
var lookupTable = [];
elements.forEach(function(el){
	lookupTable.push(el);
	var id = lookupTable.length;
	var rgb = packId(id);
	ctx.strokeStyle = ctx.fillStyle = 'rgb(' + rgb.join(',') + ')';
	// 因为canvas的fillStyle, strokeStyle对所有path都是通用的
	// 所以不需要在buildPath里做这些设置
	el.buildPath(ctx);
});
var imageData = ctx.getImageData(0, 0, ghostCanvas.width, ghostCanvas.height).data;
</pre>

+ 在mousemove或者click事件触发的时候，获取鼠标位置(x, y)的像素

<pre>
x = Math.max(Math.min(x, ghostCanvas.width));
y = Math.max(Math.min(y, ghostCanvas.height)); 

var offset = ((y-1) * ghostCanvas.width + (x-1))*4;
var r = imageData[offset];
var g = imageData[offset+1];
var b = imageData[offset+2];

var id = unpackID(r, g, b);
if (id > 0) {
	// 最后拾取的元素
	var el = lookupTable[id];
}
</pre>

+ pack和unpack

<pre>
function packID(id){
    var r = id >> 16;
    var g = (id - (r << 8)) >> 8;
    var b = id - (r << 16) - (g<<8);
    return [r, g, b];
}

function unpackID(r, g, b){
    return (r << 16) + (g<<8) + b;
}
</pre>

经典的Tiger SVG以及把它绘制到ghostCanvas上的结果。

<img src="http://pissang.net/blog/wp-content/uploads/2013/08/QQ20130808-2.png" style="width:300px" />
<img src="http://pissang.net/blog/wp-content/uploads/2013/08/QQ20130808-3.png" style="width:300px" />

因为packId的时候id的低位是放在blue channel上所以可以看出来蓝色居多，蓝色越浅的id越大。

####AA的问题

如果只是像上面那样实现的话，就会发现在鼠标移到一些边缘位置的时候会触发一些远在其它地方的元素的事件，非常蛋疼，造成这个问题的主要原因是因为canvas里的anti-aliasing, 原来这是个挺好的东西，可以减少画出来的图形的锯齿感，但是同样的因为边缘做了anti-aliasing，导致一些像素被插值了，最后unpack出来的id也成了另外的一个不想关的id。关于anti-alising，Steven Wittens的这篇[Make WebGL Dance](http://acko.net/files/fullfrontal/fullfrontal/webglmath/online.html)里的演示非常生动形象（顺便刚看到这个presentation的时候惊呆了）。

之前是直接获取像素的alpha值然后判断alpha值是不是255来判断是不是被插值的像素，是的话就直接丢弃了，宁可放过一百，也不能错杀一个，但是最近突然发现所有像素的alpha都是255了，一阵菊紧，不管是不是浏览器的原因，这种方式还是不靠谱，因为anti-alising主要针对的是一些边缘上的像素，例如上面那个虎头上黑毛的边缘，所以可以做一下简单的边缘检测，除了获取当前鼠标位置的像素点之外，再采样它周围的N个像素，如果几个像素之间区别比较大的话就是边缘，然后丢弃，也可以从这几个像素中找到出现频率最高的一个作为拾取的目标像素。因为采样只是一个简单的数组索引，所以多采样几个也没效率影响。

####效率优化
每次绘制都难以避免getImageData这个操作，而这个操作又会有很多人担心其效率。getImageData确实有点慢，[这里](http://jsperf.com/getimagedata-multi-vs-once)我也写了一个简单的测试，一个是一次获取所有的像素然后频繁读取，还有一次是每次只获取一个像素的值，然后发现两个都很慢，不过选择哪个主要还是看事件触发的频率和重绘的频率的频率比。

下面也是在上面虎头绘制(1024*600)的时候做的一个profile，就是每次绘制的时候获取所有的像素，然后出发事件的时候直接读取像素里的值。
<img src="http://pissang.net/blog/wp-content/uploads/2013/08/QQ20130808-10.png" style="width:700px;" />

可以看出来用getImageData一次获取大量像素确实很耗时。

但是在大部分场景下其实不需要做到精确到像素的拾取，ghostCanvas完全可以是原画布的1/2甚至1/4。像素减少后可以大幅度提升getImageData的效率。

降采样为1/2:

<img src="http://pissang.net/blog/wp-content/uploads/2013/08/QQ20130808-9.png" style="width:700px;" />

降采样为1/4:

<img src="http://pissang.net/blog/wp-content/uploads/2013/08/QQ20130808-8.png" style="width:700px;" />

可以看到1/4之后这个开销基本上可以忽略了，而且在事件触发的手感上影响也不大。

#### 限制
最后说下一些限制，文字，图片这种不是path的需要单独处理，还有线条的宽度也需要单独设置，不然太不容易点中了，不过这些都是小问题，其它的一些问题因为还没在场景中大量运用所以可能还没呈现出来。