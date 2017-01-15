# UndoManager
UndoManager是一系列可以undo/redo的命令(Command)的集合，一个画布(Diagram)对象持有一个UndoManager的实例，用于管理所有发生在该画布上的命令序列。
一般情况下，应用不需要关心命令序列的管理，ternlight会根据用户的拖拽、键盘等对画布的操作自行维护命令历史。

应用在一些情况下可能需要通过API调用undo/redo特性，以下是一个例子，将“item在画布diagram上移动(x,y)的偏移位置”这一命令执行(调用redo方法)后加入UndoManager：
```javascript
        var cmd = new tern.Commands.MoveCommand([item], x, y);
        cmd.redo();
        diagram.undoManager.addCommand(cmd);
```
进而，应用也可以通过继承Command类实现自己的支持redo/undo特性的命令(例如，设置某个图元的某个属性)。        
## 公共方法
### void clear()
删除掉所有命令。
### void addCommand(cmd)
    
      参数cmd: 命令对象
向命令序列中增加一条命令。
### boolean canUndo()
判断当前是否支持undo操作。
### boolean canRedo()
判断当前是否支持redo操作。
### void undo()
执行一次undo操作。
### void redo()
执行一次redo操作。   

# Command
可undo/redo的命令，这是一个抽象类，具体的命令类须继承该类。
## 属性
### text: string
命令的标题，用于描述命令所完成的操作，可供使用者阅读。
## 公共方法
### void undo()
实现undo操作。
### void redo()
实现redo操作。
### string toString()
返回命令的标题。
# CompoundCommand
组合命令，继承自Command类，可由多个简单命令组成。其作用是将多个命令打包成一个事务，对CompoundCommand的一次undo/redo，其各个子命令将全部相应地执行undo/redo。
## 公共方法
### void addCommand(cmd)
    
      参数cmd: 命令对象
添加指定的命令对象作为组合命令的子对象。      
# 具体的命令类
## AddRemoveCommand
实现添加/删除图元的命令。
## 公共方法
### 构造函数： AddRemoveCommand(diagram,list,isAdded)
    
      参数diagram: 要将图元添加到的画布对象，或要删除图元所在的画布对象。
      参数list: 待操作的图元集合
      参数isAdded：指示是向画布添加还是删除图元      
## MoveCommand
实现在画布上移动图元的命令。
### 构造函数: MoveCommand(items,offsetX,offsetY)
    
      参数items: 待移动的图元集合
      参数offsetX: 横向移动的距离
      参数offsetY: 纵向移动的距离
## BindConnectorCommand
绑定/解绑定两个连接点，用于图形(Shape)和连线（Connection）之间的连接。
### 构造函数: BindConnectorCommand(child,parent,toAttach)
    
      参数child: 将要绑定到parent的连接点
      参数parent:将被child绑定的连接点
      参数toAttach： 为true--进行绑定 ；为false--进行解绑定
连接点与图形和连线之间的“粘合”关系，请参见[Connector](Connector.md) 。     
## ConnectorMoveCommand
将Connector移动一定的距离，用于用户在画布上拖拽连线（并非整体移动连线，而是移动其中的一个端点）。经过Connector的移动，连线可能会被延长，或者改变折线的走向。
### 构造函数: ConnectorMoveCommand(ct,offsetX,offsetY)
    
      参数ct:待移动的Connector，需是LineConnector类型。
      参数offsetX:横向移动的距离
      参数offsetY：纵向移动的距离
## ConvertConnectionCommand
实现连线的类型转换，如从直线转换成折线（反之亦然）。
### 构造函数: ConvertConnectionCommand(con)
    
      参数con:待转换的连线。
