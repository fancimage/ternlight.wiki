# Connection
连线对象，继承自[DiagramItem](DiagramItem.md)。连线有两种类型：直线、折线，tern.LineType枚举值定义了连线的类型：
    
    tern.LineType = {
        Straight: 1,     //直线类型
        RightAngle: 2    //折线类型
    };
生成新的连线对象时，要指定连线的各个端点以及连线的类型，例如：

    var line = new tern.Connection( [new tern.Point(70,120),new tern.Point(70,170),new tern.Point(220,170)],
                                  tern.LineType.RightAngle);
    diagram.addChild(line); 
在ternlight中连线都是有方向的，并在终点处画有箭头表示方向。    
## 属性
### type: LineType 
连线的类型。
### strokeStyle: color
连线的颜色。
## 公共方法
### string getPointsString()
该方法针对折线类型，返回折线的走向描述。举例说明：
    
    * v 
    表明折线从起点垂直向下（或向上）后，又水平走向达到连线的终点。
    * h 
    表明连线从起点水平向左（或向右）后，又垂直走向达到连线的终点。
    * v40,h
    v和h组合，以逗号分开，可以表现更复杂的走向。v或h后的数字表示垂直或水平延续的长度，最后一段走向可以不指定数字，画布自动计算横向或纵向延续的长度。这个例子中，表示折线从起点开始，先垂直向下延伸40px，再横向向终点靠近，最终垂直达到终点。
当应用要保存画布中各个图元的信息，则折线类型的走向信息可以通过该方法获取。[Connector](Connector.md)对象的connectTo()方法，可以将折线走向信息字符串作为参数传入，在画布中生成两个Connector之间的连线。  
### boolean draggable() 
判断连线是否可拖动（移动）。 
### Shape getStartShape()  
得到连线起点所连接的[Shape](Shape.md)图元对象。   
### Shape getEndShape()  
得到连线终点所连接的[Shape](Shape.md)图元对象。 
### void convert(type)

      参数type: 要转换成的连线类型
将当前连线转换成指定类型的连线对象。目前只支持直线和折线，因此type若为空，则原本为折线会被转换成直线，反之亦然。          