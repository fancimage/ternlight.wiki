# UIElement
UIElement是所有能够在canvas进行绘制的对象的基类，图形对象Shape和连线对象Connection等都间接继承自该对象。
## 属性
### x: number
对象的横坐标位置，该坐标是一个相对于其父对象的相对坐标。
### y: number
对象的纵坐标位置，该坐标是一个相对于其父对象的相对坐标。
### visible: boolean
对象是否可见，为false，则对象不会进行绘制并显示。
### parent: UIContainer
父对象，为UIContainer类型。一个或多个UIElement类型对象可组成更为复杂的显示对象。例如一个自定义的Shape对象，可能有连接点Connector、文本Text、图标icon等子对象组成。
## 公共方法
### void paint(context)    
    
      入参context：HTML5 CanvasRenderingContext2D对象。
继承自UIElement的各个可绘制对象需要重写该方法，利用HTML5 CANVAS API来绘制对象。
### Point pointToGlobal(x,y)    
    
      参数x:横坐标
      参数y:纵坐标
把一个相对于该可绘制对象的相对坐标转换成全局坐标，返回坐标对象(tern.Point对象)。
### Point pointToLocal(x,y)    
    
      参数x:横坐标
      参数y:纵坐标
把一个全局坐标转换为相对当前可绘制对象的的相对坐标。
### testInRect(x,y,width,height,isLocal)    
    
      返回值：boolean
      参数x: 待测试区域的横坐标位置
      参数y: 待测试区域的纵坐标位置
      参数width:待测试区域的长度
      参数height:待测试区域的高度
      参数isLocal：x和y是否为相对坐标
测试矩形区域(x,y,width,height)是否和当前对象的范围(绘制区域)相交(即有重叠区域)。    
### getDiagram()
得到可绘制对象所在的画布(tern.Diagram)对象。

## 私有方法
### _onPaint(context,isLocal)
当画布要绘制对象时，实际上调用的是对象的_onPaint方法，该方法又调用paint()方法来实际完成绘制。
### _testInRect(x,y,width,height)
testInRect方法的底层实现，此时坐标x、y已经转换成为了本地相对坐标。