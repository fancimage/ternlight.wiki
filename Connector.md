# Connector
连接点，顾名思义就是用于去辅助连接画布上的图元对象。Shape对象之间通过连线[Connection](Connection.md)来彼此连接，这确定了流程的走向（如果你的应用是流程图类型的话）；然而Connection和Shape之间的粘合，是通过Connector对象实现的。    
Connector类型为抽象类，实际使用中的连接点分别是LineConnector和ShapeConnector。    
通常来说：
    
    * 连线Connection：至少有首尾两个Connector对象，分别处于起点和终点；对于折线来说，还要有折点处的Connector以及折线每个线段中间的Connector，折线的这些“中间”的Connector并不实际具有粘合Shape的能力，但可用来拖动以改变折线的长短、走向。
    * 图形Shape: 可以有多个连接点，都用于连线上的Connector来进行连接。
所谓的粘合，是Connector之间进行的，一个去吸附其他的Connector，另一个则被吸附，前者就是Connection的起始两个Connector([LineConnector](#LineConnector))，后者则是Shape对象上的Connector([ShapeConnector](#ShapeConnector))。     
对于连接点的类型，有如下的枚举值来定义：

    tern.ConnectorType = {
        Attachable: 1,//可以被LineConnector所吸附的Connector类型，ShapeConnector均是这种类型。
        Endpoint:  2, //连线的起/始连接点，可以吸附到ShapeConnector上
        RightAngle: 3,//折线中转折点的连接点
        Middle:     4 //折线中一段线段中间的连接点。
    };  
## 属性
### type: ConnectorType
连接点类型。
### attachable:  AttachType
连接点可被吸附的类型，根据吸附方向的不同。可分为四种类型，由枚举值   tern.AttachType所定义：
    
    tern.AttachType = {
        None: 0, //不可吸附，实际就是LineConnector
        Out:  1, //只能引出连线
        In:   2, //只能引入连线
        Both: 3, //即可引出连线，也可引出连线
    };
通过该属性的设置，一些Shape可以只允许引出连线到其他Shape，或者只允许引入连线。
### attachTo: Connector
当前连接点所“吸附”到的连接点对象。
### draggable: boolean
是否可以被拖动。通常LineConnector都是可以被拖动的，而ShapeConnector不能。
## 公共方法
### ItemState getState()
得到连接点的状态（Normal、Hover、Selected）。
### boolean canAttached(ct)
    
      参数ct: 要吸附的连接点对象
判断本连接点是否能够被指定的连接点所吸附。
### Point getPoint()
得到本连接点的坐标对象。 
## 私有方法
### onSelectedStateChanged(flag)
当选中状态发生变化时，会被画布所调用。
### onHovered(flag)  
当Hover状态变化时， 会被画布所调用。  
### stress()
当需要突出显示时，会被画布所调用。 
### beginDrag()
当被鼠标开始拖动时，会被画布所调用。 

# ShapeConnector
## 属性
### attachedConnectors: array
吸附到当前连接点的Connector集合。
## 公共方法
### Connection connectTo(ct,polys)
    
      参数ct: 要连接到的目标Connector对象
      polys: 如果是需要连接为折线，则需要在该参数中描述折线的走向。
目标ct也必须是一个ShapeConnector，该方法，意在为两个Shape之间生成一条连线，且连线的起始点与本连接点“粘合”，终点则与ct参数指向的连接点粘合。

注： polys参数为空，则生成的是一条直线。为折线时，该参数描述折线的走向，其详细格式详见 [Connection](Connection.md) 的getPointsString()方法的说明。     
### void addAttached(ct)
    
      参数ct: 目标连接点对象
将本连接点和目标连接点ct粘合起来。
### void removeAttached(ct)

      参数ct: 目标连接点对象
拆除本连接点和目标连接点ct之间的粘合关系。            
# LineConnector 
## 公共方法
### boolean isStartPoint()
判断当前连接点是否是连线的起始点。
