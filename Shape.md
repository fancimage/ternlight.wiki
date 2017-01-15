# Shape
图形对象，继承自[DiagramItem](DiagramItem.md)。该类型仍然是一个抽象类型，具体的图形对象需要应用自行定义并实现，但必须从Shape类继承。
# RectangleShape
ternlight内置的唯一图形对象实现，继承自Shape类，实现了一个形状为矩形的图元对象。该对象在矩形的上下左右四条边的中间各放置一个Connector对象，用于和连线进行连接。
# Demo: MyShape
在ternlight示例中，实现了一个自定义的图形对象类型，该类型显示为一个图标，在图标下显示一个文本。实现一个具体的Shape类型，需完成：
    
    * 定义一个从tern.Shape继承的类
    * 在图形的合适位置添加Connector对象
    * 实现该类的paint方法，绘制图形

如下，为代码实现：    
    

```javascript
    var terntest = namespace('terntest');
    window.terntest = terntest;

    var icon = new Image();   
    icon.src="resource.png";  

    var _shapeWidth = 56;
    var _shapeHeight = 60;
    
    terntest.classdef('MyShape',tern.Shape,{
        MyShape: function(str,editable){
            tern.Shape.call(this);
            this.width = _shapeWidth;
            this.height = _shapeHeight;
    
            this.label = new tern.Text('myshape',true);
    
            this.label.height = 20;
            this.label.x = 0;    
            this.label.y = _shapeHeight-this.label.height;
            this.label.width = _shapeWidth;
            this.label.align = 'center';
            this.label.valign= 'middle';
    
            this.addChild(this.label);

            //connectors
            this.addConnector(new tern.ShapeConnector(_shapeWidth/2,0));
            this.addConnector(new tern.ShapeConnector(_shapeWidth/2,_shapeHeight-labelHeight));
            this.addConnector(new tern.ShapeConnector(0,(_shapeHeight-labelHeight)/2));
            this.addConnector(new tern.ShapeConnector(_shapeWidth,(_shapeHeight-labelHeight)/2));
        },

        paint: function(context) {
            var labelHeight = this.label.height;
    
            //drawimage(32*32)
            var left = (_shapeWidth - 32)/2;
            var top = (_shapeHeight - labelHeight - 32)/2;
            context.drawImage(icon,left,top,32,32);

            terntest.MyShape.superClass.paint.call(this,context);
        },

    });
```