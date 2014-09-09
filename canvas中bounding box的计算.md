canvas作为一个底层的绘图api，跟svg相比很多东西都得亲力亲为，比如问题所说的包围盒(Bounding Box)，svg中可以直接使用getBoundingClientRect来获取浏览器帮你计算好的包围盒, 但是在canvas中需要根据自己画的东西自己计算。

包围盒是能够完整包围一个shape/geometry的最小封闭空间，常用的有轴对齐包围盒（Axis Align Bounding Box）和定向包围盒(Oriented Bounding Box), 主要用来加速碰撞检测和拾取的计算，或者在局部刷新时用到，OBB相对于AABB来说就是使用了和物体相同的坐标系，更加贴合物体的形状。所以下面主要还是讲的是几种常见的shape的AABB的计算，OBB在AABB的基础上对四个点做一次坐标变换就能得到。

对于Polygon，Line，Rectangle这种shape包围盒的计算比较简单，求出所有顶点在x轴和y轴上的最小值和最大值就行了。

###Bezier

比较麻烦的就是[贝塞尔曲线](http://en.wikipedia.org/wiki/B%C3%A9zier_curve)，并没有直接计算的方法，暴力点可以根据贝塞尔曲线的公式采样得到曲线上的几个或者几十个点，然后从这些点中求出包围盒，尽管不太精确，但是已经够用了。

不过对于一个像贝塞尔曲线这样的连续函数来说，可以求出这个函数曲线的极值（一阶导为零二阶导不为零的点），再加上两个端点，也能求出包围盒。

先从简单点二阶的Quadratic Bezier说起，wiki可以直接看到公式

![](http://upload.wikimedia.org/math/2/d/5/2d5e5d58562d8ec2c35f16df98d2b974.png)

它的一阶导数

![](http://upload.wikimedia.org/math/e/0/2/e0288487bb9614866c5e8f722949a3ba.png)

因为二阶导数是个常数所以只要计算这个一阶导数为0时的`t`值，可以简单推导得到这个一阶导为0时`t`的公式是

	t = (p0 - p1) / (p0 + p2 - 2p1)
	
要注意的是`t=0.5`时`p0 + p2 - 2p1`为0，不能直接给除0了，还有因为`t`是在0-1之间的，所以对于大于1或者小于0的值都可以舍去。

得到`t`值后再套入Quadratic Bezier的公式可以直接分别x轴上和y轴上的极值点，然后对这两个点加上两个函数的端点做包围盒的计算，比起暴力的分成几十段来计算自然是快多了。

但其实平时用的更多的可能还是三阶的Cube Bezier

![](http://upload.wikimedia.org/math/5/7/6/5763bbda8a3420e33422c2dae2a5c13a.png)

它的一阶导数是一个二次函数所以要复杂一点

![](http://upload.wikimedia.org/math/0/e/6/0e6e805a66780eabc7988903aa14dd1a.png)

再使用二次函数的求解公式得到0，1或者2个值，然后丢弃掉大于1或者小于0的值。

不像Quadratic Bezier，Cube Bizier就还要再计算一次二阶导数，把求得的`t`代入二阶导数函数中，二阶导数不为0（大于0是极小值，小于0是极大值）的才是极值。

###Arc

然后是canvas里的另一种曲线arc, 即圆的某段圆弧，对于圆来说包围盒计算很简单，而对于圆弧来说，得首先确定它与坐标轴有哪些交点，参考stack overflow上的一个[回答](http://stackoverflow.com/questions/1336663/2d-bounding-box-of-a-sector
)，就是从圆弧与坐标轴的交点（最多4个），圆弧的两个端点这几个点中求出包围盒。
