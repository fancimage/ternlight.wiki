# DiagramItem
图元对象，继承自[UIContainer](UIContainer.md)。图形(Shape)、连线(Connection)都是图元对象，这些具体的图元对象均需继承自DiagramItem。画布[diagram](Diagram.md)的子对象都是图元类型对象。
## 属性
### connectors: array
图元对象中的[连接点](Connector.md)对象集合。图元对象直接的连接都需要通过连接点来完成。
## 公共方法
### Connector insertConnector(index,child)

      参数index:插入的位置索引值
      参数child:待插入的Connector对象
将指定的连接点插入到connectors集合的指定位置。
### Connector addConnector(child)
将指定的连接点插入到connectors集合的末尾。
### boolean removeConnectorAt(index)
    
      参数index: 待删除的索引位置
删除connectors集合中指定位置的连接点对象。
### boolean removeConnector(child)

      参数child: 待删除的连接点对象
在connectors集合中删除指定的连接点对象。
### boolean isDraggable()
判断当前图元是否是可以被拖动(移动)的。
### boolean isSelected()
判断当前对象是否处于被选中状态。
### ItemState getState()
得到当前对象的状态（tern.ItemState枚举类型），可能的状态有：
  * Normal : 常规状态
  * Hover:   鼠标悬停于图元之上时的状态
  * Selected: 选中状态

### Connector findConnector(x1,y1,x2,y2)
      参数x1:区域起始点横坐标
      参数y1:区域起始点纵坐标
      参数x2:区域结束点横坐标
      参数y1:区域结束点纵坐标
得到指定区域范围内的Connector(连接点)对象。   
## 私有方法
### move(offsetX,offsetY)
    
      参数offsetX: 横向移动的位置
      参数offsetY：纵向移动的位置
将图元在画布上移动指定的偏移位置。但该方法不建议应用直接调用，而是用tern.Commands.MoveCommand来完成图元的移动（这样图元相关联的对象也能随之移动，并支持undo/redo特性）。例如(将item图元对象移动指定的偏移)：
    
        var cmd = new tern.Commands.MoveCommand([item], x, y);
        cmd.redo();
        diagram.undoManager.addCommand(cmd); 
### void stress(flag)

      参数flag:boolean类型，指明是否突出显示图元
在图元为Hover、Selected状态时，画布会自动调用图元的stress方法突出显示该图元。
### void onSelectedStateChanged(flag) 
当图元的选中状态发生改变时，画布会自动调用图元的onSelectedStateChanged方法。
### void onHovered(flag)
画布会根据图元的状态变化自动调用该方法。                        