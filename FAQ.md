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
1. 首先用arcmap将shp转换为json格式 
2. http://esritogeo.herokuapp.com/ 将得到的json文件到这个网址上去转换为geojson格式。 