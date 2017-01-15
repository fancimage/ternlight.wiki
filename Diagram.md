# Diagram
画布对象，继承自[UIContainer](UIContainer.md)，是所有可绘制对象的父对象。在页面上使用ternlight绘制和显示对象，首先要初始化一个Diagram对象，并与HTML中的canvas对象关联。如：    
```javascript    
    var diagram = new tern.Diagram('mycanvas');
```    
对应的HTML页面中，需有id为mycanvas的DOM节点：    
```html
    <canvas id="mycanvas" height="500" width="700"/>    
```    
## 构造函数: Diagram(canvasId,readonly)
    
      canvasId: HTML页面中canvas元素的id值
      readonly: 画布是否是“只读”的，该参数可选，画布默认是可编辑的

## 属性
### context: CanvasRenderingContext2D
canvas对象的绘制上下文，提供了一组用来在画布上绘制的图形函数，具体可参加HTML5相关的API文档。
### width: number
画布对象的宽度。
### height: number
画布对象的高度。
### backgroundColor: 背景色
默认为空。
### undoManager: UndoManager
画布的命令序列管理对象，为画布提供undo/redo能力。详见[Command](Command.md)，一般情况下，应用不需要关心命令序列的管理，ternlight会根据用户的拖拽、键盘等对画布的操作自行维护命令历史；如果应用要通过API方式操作画布并希望操作能纳入undo/redo机制，则可使用undoManager。
## 公共方法
### array getSelectedItems()
得到画布中被选中的图元对象集合。
### void setSelectedItems(items)    
    
      参数items:图元对象集合
将指定集合中的图元对象设定为在画布中被选中状态。      
### void selectedChange(fn)    
    
      参数fn: 事件处理函数
设定'onSelectedChange'事件的处理函数，当被选中的图元对象改变时触发该事件。
### void bind(name,fn)    

      参数name:事件名称    
      参数fn: 事件处理函数
指定事件处理函数。Diagram支持的事件有onSelectedChange、onAdded、onRemoved等，具体请参见“事件”部分。        
### void resize(w,h)    
    
      参数w:画布新尺寸的宽度
      参数h:画布新尺寸的高度
改变画布的大小（限定了画布的尺寸最小为(100,100)）。 
### void toolbox(obj,ghost,itemClass)    
    
      参数obj:工具箱项目对应的HTML DOM元素，可以是DOM节点对象或是id值；
      参数ghost:在拖拽的过程中显示的DOM元素，若为空，则直接显示obj参数指向的对象；
      参数itemClass:工具箱项目对应的图元对象（如tern.Connection）类型，或者是一个可返回图元对象的函数。
用于初始化应用的“工具箱”，工具箱中的项目可以通过鼠标拖拽到画布中生成新的图元对象。例如：    
    
    diagram.toolbox(element,null,tern.Connection);
或者：    

    diagram.toolbox(element,null,function(){
        return new tern.Connection([new tern.Point(10,10),new tern.Point(100,100)]);
    });
如果需要在图元添加到画布上之前做一些初始化的工作，则建议采取第二种方式。              
### Connector findConnectorAt(x1,y1,x2,y2)   
    
      参数x1:区域起始点横坐标
      参数y1:区域起始点纵坐标
      参数x2:区域结束点横坐标
      参数y1:区域结束点纵坐标
得到指定区域范围内的Connector(连接点)对象。
### DiagramItem findAt(x,y)      
    
      参数x:横坐标
      参数y:纵坐标
得到指定坐标位置处的子对象，优先返回Connector类型的对象。  
### void setReadonly(value)  

      参数value: true-只读 , false:可编辑
改变画布的只读属性。
### boolean isReadonly()
得到画布的只读属性。        
### void setMaxFrameRate(count)    
    
      参数count:画布每秒刷新的次数
设定画布每秒刷新(重绘)的次数。画布在可编辑模式下，图元对象会经常被拖动，因此整个画布需如动画一样定时刷新，以保持显示最新的图元。默认的count值为20，一般无需修改。      
### Point offset()
计算HTML5 Canvas对象在页面中的偏移位置。鼠标事件处理中，将当前鼠标在屏幕中的坐标减去offset()方法计算中的偏移，就是鼠标在画布中的相对坐标值。
### void drawBackGround(context)    
    
      参数context:canvas对象的绘制上下文。
画布用于绘制背景的函数。画布的backgroundColor属性不为空时，按该属性指定的颜色绘制背景；否则，(默认)该方法将绘制一个渐变色作为背景。应用若有特殊的背景绘制需求，可替换该方法。  ### string getCursor() 
得到画布上的鼠标显示样式。  
### void setCursor(cursor)    
    
      参数cursor:鼠标显示样式
设定画布上的鼠标显示样式。      
## 事件
ternlight只在画布这一对象层次提供事件特性，要注册事件处理函数，需调用画布的bind()函数。例如：
```javascript
    diagram.selectedChange(function(items){ //selectedChange()为bind('onSelectedChange')的简写 
        //items参数为当前的被选中图元的集合      
    }).bind('onAdded',function(item){
        //item参数为刚刚新增到画布中的图元对象
    });
```    
目前支持的事件类型有：
### onSelectedChange
当画布中被选中的图元对象发生变化时触发，触发时携带参数为新的被选中图元集合（如上例）。
### onMove
当图元在画布中被移动时触发，携带参数为发生移动的图元集合。
```javascript
    diagram.bind('onMove',function(items){
        //参数items为发生移动的图元集合
    });
``` 
### onAdded
当图元被加入到画布中时触发。
```javascript
    diagram.bind('onAdded',function(item){
        //参数item为新增的图元对象
    });
``` 
### onRemoved
当图元被从画布中删除时触发。
```javascript
    diagram.bind('onRemoved',function(item){
        //参数item为被删除的图元对象
    });
``` 
### onTextChange
当Text对象被编辑修改后触发。
```javascript
    diagram.bind('onTextChange',function(obj,text){
        //参数obj为Text对象（通过obj.parent可得到父对象）
        //参数text为变化后的文本字符串
    });
``` 
### onAttached
当两个连接点发生粘合时触发，这也意味着一个Shape和一条Connection发生了连接。
```javascript
    diagram.bind('onAttached',function(ctLine,ctShape){
        //ctLine为连线上的端点连接点，去连接Shape
        //ctShape为图形对象上的连接点，被连线连接
    });
``` 
### onDettached
当两个连接点解除粘合关系时触发，这意味着一个Shape和一条Connection解除了连接关系。
```javascript
    diagram.bind('onDettached',function(ctLine,ctShape){
        //ctLine为连线上的端点连接点，去连接Shape
        //ctShape为图形对象上的连接点，被连线连接
    });
``` 
### onBeforeRemoved
当图元被从画布上删除前触发，携带参数为待删除的图元集合。处理该事件，应用将有机会决定是否允许删除一些特殊的图元(如一般流程图中的“开始节点”是不允许删除的)。下面的例子中，应用能够阻止用户删除wf.StartShape类型的图元对象。
```javascript
    diagram.bind('onBeforeRemoved',function(items){
        //参数items为待被删除的图元对象集合
        for(var i=0;i<items.length;i++){
            if( items[i] instanceof wf.StartShape ){
                return false;  /*返回false将阻止删除动作*/
            }
        }
        return true;
    });
``` 
### onRectOut
当Shape在移动过程中超出了画布的范围，将触发该事件(连线的移动不会触发该事件)，携带的参数为超出后的建议画布大小，应用可以根据该建议重新设置画布的大小，以达到动态扩充画布的范围、完整显示所有图元的目的。
```javascript
    diagram.bind('onRectOut',function(w,h){
        //w,h为新的画布建议尺寸
        diagram.resize(w,h);  //根据建议调整画布的大小
    });
``` 
## 私有方法
### void _onMouseEvent(e)
响应并处理鼠标事件。该方法通过一系列tern.Action的派生类来响应mousedown、mouseup、mousemove的鼠标事件，完成图元的选取，拖动，连接、编辑等动作。
### void _onKeyDown(e)
响应并处理键盘按键事件，以完成图元的移动（通过左右上下方向键）、删除以及undo、redo等命令。
### void _onKeyUp(e)
响应并处理键盘按键事件，以终止图元的连续移动命令。
### void __timerHandler()
定时器响应事件，调用画布的_onPaint()方法定时重绘整个画布。
