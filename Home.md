# joint_chart
> joint_chart主要用于流程图的渲染，交互(此处指基本交互，与业务流程无关的交互，如：拖动图元，连线等)。

目录

1. 概览类图
2. Cell & CellView
3. Element & ElementView
4. shape.basic.Generic 
5. shape.devs.Model & shape.devs.ModelView
6. shape.simple.Generic & shape.simple.GenericView
7. shape.uml.*
8. shape.node.Model & shape.node.ModelView
9. shape.node_red.*

***

**1. 概览类图**
> 1. joint_chart使用mvc模式，任何一个图元必须包含两个类，一个Model,一个View类(View的类名约定为:Model类名+View构成;例如:StateModel->StateModelView)  
> 2. 下面的类图既是Model的类图,也是View的类图，图中的类名采用缩写，具体类名请查阅具体API。




**2. Cell & CellView**  
######2.1 Cell属性
###### 功能
> Cell是所有图元Model的父类，主要实现了最基本的功能：  
> 1.为每个图元生成唯一的id;  
> 2.设置默认属性；  
> 3.规范接口

###### 属性
> |属性名|默认值|说明|
> |:-----   |:-----|-----     
> |redID    |  id   |用于和node-red通信：例如joint_chart删除了redID=xxx的图元，则通过事件通知node-red,该图元已被用户删除
> |defaults |  {}  |用于子类拓展，子类可以设置各自的属性，及相应的默认值

###### 方法
> |函数名|返回值|说明  
> |:-----  |:-----|-----  
> |isLink  | bool | 判断是非为link
> |toFront | void | 改变z值，移到前面
> |remove  | void | 移除
> |focus   | void | 设置selected为true
> |unfocus | void | 设置selected为false


######2.2 CellView属性
###### 功能
> CellView是所有图元View的父类，主要实现了最基本的功能：  
> 1.;  
> 2.设置默认属性；  
> 3.规范接口


###### 触发事件
* cell:mouseover 
* cell:pointermove
* cell:pointerdown
* cell:pointerup
* cell:pointerdblclick
* cell:pointerclick

###### 使用示例
`cellView.on('cell:mouseover', function() { alert('cell mouseover') })`

**2. Element & ElementView** 
######2.1 Element属性
###### 功能
> Element：  
> 1.;  
> 2.设置默认属性；  
> 3.规范接口

###### 属性
> |属性名|默认值|说明|
> |:-----   |:-----|-----     
> |defaults.position |  {x:0,y:0}  | 图元的位置信息
> |defaults.size		  |{width:1,height:1} | 图元的宽高
> |defaults.angle     |			0	  |  图元的角度
> |defaults.selected  |     fase   |	  图元是否被用户选中

###### 方法
> |函数名|返回值|说明  
> |:-----  |:-----|-----  
> |translate | void | 改变position
> |resize  | void | 改变大小

######2.2 ElementView属性

###### 方法
> |函数名|返回值|说明  
> |:-----  |:-----|-----  
> |render | void | 渲染图元
> |renderView  | void | 供子类实现
> 

###### 触发事件

* element:pointermove
* element:pointerdown
* element:pointerup


###### 使用示例
`elementView.on('element:pointermove', function() { alert('element mouseover') })`

**4. shape.basic.Generic** 
######4.1 shape.basic.Generic属性
###### 功能
> 1. type属性;  
> 2. attrs属性，用于设置图元的css； 
> 3. markup属性: 设置需要渲染的svg DOM

###### 属性
> |属性名|默认值|说明|
> |:-----   |:-----|-----     
> |defaults.position |  {x:0,y:0}  | 图元的位置信息
> |defaults.size		  |{width:1,height:1} | 图元的宽高
> |defaults.angle     |			0	  |  图元的角度
> |defaults.selected  |     fase   |	  图元是否被用户选中
> |type | 'basic.Generic'  | 用于joint_chart查找相应的View
> |attrs	  | 见shape.basic.js | css样式（用法见附录B joint_chart_attrs）
> | markup	  | 见shape.basic.js | 设置需要渲染的svg DOM  

###### 方法
> |函数名|返回值|说明  
> |:-----  |:-----|-----  
> |translate | void | 改变position
> |resize  | void | 改变大小


**5. shape.devs.Model & shape.devs.ModelView** 
######5.1 shape.devs.Generic属性
###### 功能  
> 1. portMarkup,给图元增加port渲染svg dom  
> 2. inPorts,outPorts,设置图元的入口和出口

###### 属性
> |属性名|默认值|说明|
> |:-----   |:-----|-----     
> |type | 'devs.Generic'  | 用于joint_chart查找相应的View
> |portMarkup	  | 见shape.devs.js | 给图元增加port渲染svg dom  
> |inPorts      | [] | 如果有多个入口，则设置为['in1','in2']
> |outPorts     | [] | 如果有多个出口，则设置为['out1','out2']


**6. shape.simple.Generic & shape.simple.GenericView** 
######6.1 shape.simple.Generic属性
###### 功能
> 1. 悬浮显示连接port,单击连线;  

###### 属性
> |属性名|默认值|说明|
> |:-----   |:-----|-----     
> |type | 'simple.Generic'  | 用于joint_chart查找相应的View
> |attrs	  | 见shape.simple.js | css样式（用法见附录B joint_chart_attrs）

###### 方法
> |函数名|返回值|说明  
> |:-----  |:-----|-----  
> |getPortAttrs | void | 设置多个port的css
> |focus        | void | 设置该图元被用户选中后的样式
> |unfocus	   | void | 恢复原来的样式



######6.2 shape.simple.GenericView属性

###### 方法
> |函数名|返回值|说明  
> |:-----  |:-----|-----  
> |addTipMagnet | void | 显示提示连线的tip-port
> |removeTipMagnet  | void | 隐藏tip-port
> 

###### 触发事件



###### 使用示例
`elementView.on('element:pointermove', function() { alert('element mouseover') })`




# 附录A-Event
### link

1. `link:pointerdown`  

> 参数:x,y 表示用户点击的坐标  

示例:  

```javascript
  chart.on('link:pointerdown',function(cellView,event,x,y){
  	if(cellView instanceof org.dedu.draw.LinkView){
  		...
  	}
  }
```

2. `link:pointerup`
> 参数:x,y 表示用户点击的坐标

3. `link:pointermove`
> 参数:x,y 表示用户点击的坐标

4. `blank:pointerdblclick`
> 参数:x,y 表示用户点击的坐标

### graph

1. `node-red:node-link-removed`  

> 参数:array 表示被移除图元的IDs

2. `node-red:node-link-added`  

> 参数:id 表示新增图元的ID

### state
1. `blank:pointerdblclick`
> 参数:x,y 表示用户点击的坐标

# 附录B-Css Attribute

### 特殊的css属性
> 这些是joint_chart自己实现的css属性

* ref:'css selector'
> 比如图元中的label使用svg的text标签实现，label相对于图元处于正中间，这种相对定位，使用ref属性。
* ref-x:[.5/'50%'/20]
> 相对于ref的参照物，x轴的相对距离，如果使用[0,1]或百分比的形式表示比例，或者20表示20px的相对偏移
* ref-y:与ref-x相似
* ref-dx,ref-dy:与ref-x相似，不过是相对于ref参照物的右侧
* x-alignment:如果设置为'middle',子元素会相对于该元素水平居中
* y-alignment:垂直居中
* text: 对所有text标签的子元素生效
* magnet:仅对port有效，只有magnet为true的port才可以成为link的source或target

