ECharts相关常见问题，欢迎补充！

### 关于使用
+  一、j2EE部署echarts时遇到的问题：

  问题描述：在ie8浏览器下查看demo发现toolbox位置出现一条浅蓝色的蓝条遮挡主了功能按钮。但切换Firefox时未出现问题。

  问题探究：是否引用了其他css样式？ 

  问题定位：【<!DOCTYPE> 类型的设置】例子中用的是<!DOCTYPE html> j2ee采用的是jsp页面 按照这样设置在文件头<!DOCTYPE jsp>之后问题得到了解决

### 关于Option设计
+ 占位
+ legend为什么还要单独有一个data属性。为什么不直接让它的默认等于series.data里面的name？
  echarts还是demo时确实是这样做的，但使用发现局限性更大，包括多系列数据时的重复，类目自动生成，格式化等等，涉及到交互后就更多局限了。这种抽取其实很简单，如果你的需求基本稳定，完全是可以自己封装一层做数据上的格式化。
  
  同样的解析适合categoryAxis为啥需要个data而不是让series里的data换成json格式自动抽取，1个系列看起来美好，多个系列后就变得冗余和不灵活了。

### 拓展地图数据的方法
 [黄平](http://my.oschina.net/u/3293)找到一种自己拓展地图的方法了，刚刚试着转换了一次，数据格式是对的。推广一下。
+ 首先用arcmap将shp转换为json格式 
+ http://esritogeo.herokuapp.com/ 将得到的json文件到这个网址上去转换为geojson格式。 

### ECharts能够支持哪些图表和组件？

- ECharts共支持12类图表和10个组件。
    - 图表包括：柱状图（Bar）、折线图（Line）、散点图（Scatter）、K线图（K）、Pie（饼图）、雷达图（Rador）、和弦图（Chord）、力导布局图（Force）、地图（Map）、仪表图（Gauge）、漏斗图（Funnel）、孤岛（island）;
    - 组件包括：坐标轴（Axis）、网格（Grid）、极坐标（Polar）、标题（Title）、提示（Tooltip）、图例（Legend）、数据区域缩放（DataZoom）、数据漫游（DataRange）、工具箱（ToolBox）、时间轴（TimeLine）。
    - 官网上ECharts的架构图中显示了组件的分层，但其实组件间并没有完全的直接相互依赖，例如：只有直角系的四个图表依赖axis和grid，只有雷达图依赖极坐标polar。 

### 如何在散点图上应用dataZoom？
 
- 坐标轴有两种类型，类目型和数值型，他们的区别在于：
    - 类目型：需要指定类目列表，坐标轴内有且仅有这些指定类目坐标。
    - 数值型：需要指定数值区间，坐标轴内包含数值区间内容全部坐标。
    - dataZoom 可以用到直角系内，但前提是必须作用在类目轴上，我们如果想在散点图上用dataZoom，只能让其中一个维度映射到类目上。实例请戳：[scatter5](http://echarts.baidu.com/doc/example/scatter5.html)

### 孤岛是如何生成的？
   	
- 孤岛是一个特殊的图表，他不能直接生成，而是通过<strong>拖拽重计算</strong>,把数据拖拽到不被图表接收的空白处而得到的。比如，把某个扇形拖出饼图，被拖出数据成为一个“数据孤岛”，饼图内剩下的数据会重新计算成一个完整的饼图；被拖出的“数据孤岛”可以随时拖拽回去融入饼图，或者可以拖拽到某个扇形上，产生数据的合并。

### ECharts更新日志在哪里？
      
- 请戳 [changelog](http://echarts.baidu.com/doc/changelog.html)

### ECharts有哪些特性？
   
- 支持用户修改图表中的数据：拖拽重计算、数据视图
- 帮助用户进行信息筛选：数据区域缩放功能、值域漫游
- 支持用不同的方式解读同样的数据：动态类型切换、多图联动、多维度堆积、混搭

### 如何引入ECharts？
- 有三种方式引入ECharts。请戳 [官方文档](http://echarts.baidu.com/doc/doc.html#引入ECharts)
    <table style="font-size:13px;font-family:微软雅黑">
	<tbody>
	<tr><td>类型</td><td>特点</td><td>适用于</td></tr>
	<tr><td>模块化包引入</td><td>文件未被合并压缩，所有的错误能立刻定位到出错的地方。可参考<a href="http://echarts.baidu.com/doc/example/demo.html">demo</a></td><td>模块化开发，AMD规范，开发阶段使用</td></tr>
	<tr><td>模块化单文件引入</td><td>上线时通过自动化工具根据依赖关系把需要的模块组件重新打包成文件，是连解压缩好的单文件。例子见<a href="http://echarts.baidu.com/doc/example/www/index.html">ECharts单一文件引入</a></td><td>模块化开发，AMD规范，上线时使用</td></tr>
	<tr><td>标签式单文件引入</td><td>采用srcipt标签式引入，srcipt标签引入echarts后将可以直接使用两个全局的命名空间：echarts，zrender，可参考<a href="http://echarts.baidu.com/doc/example/www2/index.html">ECharts标签式引入</a></td><td>项目本身并不是基于模块化开发的，或者是基于CMD规范</td></tr>
	</tbody>
	</table>
- 总结来说，模块化引入ECharts，需要如下4步：
    - 引入一个模块加载器esl.js或者require.js
    - 为ECharts准备一个具备大小（宽高）的Dom（当然可以是动态生成的）
    - 为模块加载器配置echarts的路径，从当前页面链接到echarts.js
    - 动态加载echarts然后在回调函数中开始使用

### 如何初始化出一个ECharts实例？
-  使用init函数，根据引入方式的不同在合适的时机通过ec接口调用。请戳官方文档 [初始化](http://echarts.baidu.com/doc/doc.html#初始化)。  

