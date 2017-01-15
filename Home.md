# ternlight
ternlight基于html5 canvas组件，提供了一组易于使用的Javascript类和接口，方便应用实现流程图、或类似viso的功能。 
## 使用
ternlight提供了一个简单的demo(源码位于[demos](https://github.com/fancimage/ternlight/tree/master/demos)目录下)，可供参考。应用使用ternlight，主要有以下几个步骤：    
* 建立html页面，并引入ternlight的js文件，例如
```html
    <script type="text/javascript" src="js/ternlight-1.0.min.js"></script>
```
* 通过javascript实现自己的Shape类型    
  可参考demo中MyShape.js中定义的MyShape类型，或参考[Shape](Shape.md)中的说明。
* 在html页面中加入canvas对象   

```html
    <div>
        <canvas id="mycanvas" width="700" height="500"/>
    </div>
```   

* 在页面初始化中(如load事件中)，使用js建立画布对象    
    
```javascript
    var diagram = new tern.Diagram('mycanvas'); /*mycanvas为html页面中canvas对象的id*/
````

* 建立各个Shape，并通过Connection连接相关的Shape    
```javascript
    var rectShape1 = new tern.RectangleShape();  //第一个Shape对象
    rectShape1.x = 20;
    rectShape1.y = 20;
    rectShape1.width = 100;
    rectShape1.height = 100;       
    diagram.addChild(rectShape1);
       
    rectShape2 = new tern.RectangleShape();   //第二个Shape对象
    rectShape2.x = 220;
    rectShape2.y = 120;
    rectShape2.width = 100;
    rectShape2.height = 100;
    diagram.addChild(rectShape2);

    /*将以上两个Shape对象用连线连接起来*/
    rectShape1.connectors[1].connectTo(rectShape2.connectors[2],'v');
```

## 设计思路
ternlight设计思路来自于.net上的NetronLight，这是一款优秀的开源流程图绘制库。    
这里有几个基本的概念，这些概念也对应到ternlight中定义的类：
* 画布([Diagram](Diagram.md))    
  用于管理HTML Canvas上所有绘制并显示出的图形，并支持对这些图形通过鼠标、键盘进行操作，以移动、添加、删除、改变各个图形。    
  整个画布可以视为一个大的图形，由各个子图形所组成。
* 图元([DiagramItem](DiagramItem.md))    
  画布的直接下级，这里称之为图元。图元分为形状和连线，当ternlight用于建模，那么Shape就是用于表示概念或实体，而Shape之间通过连线的连接就代表着实体之间的关系。
  * 形状([Shape](Shape.md))    
    字义上形状和图形很接近，刻意的区分反而容易造成混淆。为了方便，后续在描述Shape也称为图形。    
    这里的Shape是指在画布上的显示对象，并且Shape之间可以通过连线连接。
  * 连线([Connection](Connection.md))    
    用于连接Shape，代表着Shape之间的关系。
* 连接点([Connector](Connector.md))    
  Shape上并非每一个区域（或点）都能被连线连接，为了明确标识出Shape中可用于连线连接的区域，ternlight提出了连接点的概念。    
  同样，Connection上也只有首尾的端点才能去连接到Shape，这两个端点也成为连接点；当Connection为折线时，为了方便鼠标拖动来改变折线的延伸和走向，除端点之外，在各个折点和线段的中间也放置了连接点，但只能用于鼠标拖动。 
* 可绘制对象([UIElement](UIElement.md))      
  以上的概念，无论画布、图元还是连接点，都是需要通过HTML5 Canvas API进行绘制的，统称为可绘制对象。对应地，在ternlight的类设计中，Diagram、DiagramItem等都是从UIElement直接或间接继承来的。    
  简单的可绘制对象在实现时可直接继承自UIElement，而复杂的、由简单对象组合而成的可绘制对象（可作为其他对象的容器），由类[UIContainer](UIContainer.md)来实现，Diagram、DiagramItem均继承自UIContainer。
