我不想使用全局设置的tooltip或默认的tooltip的显示方式，
当鼠标悬停在markPoint上时
我想只显示数据，或者不显示。

有没有这种方式：
```
var option1 = {
     series: [
       {
         type: 'bar',
         markPoint: {
           formatter: ''
         }
       }
     ]
}
```
或者
```
var option2 = {
    tooltip: {
       show: (function(){
          if(this.type == 'markPoint') {
             return false;
          }
          return true;
       })(),
       formatter: ''
    }
    series: [

    ]
  
}
```