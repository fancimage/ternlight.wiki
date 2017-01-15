# UIContainer
可以拥有子对象的可绘制对象，继承自UIElement。
## 属性
### children: array
子对象集合。
## 公共方法
### findElementsIn(x,y,width,height,handler)    
    
      参数x: 待搜索区域的横坐标位置
      参数y: 待搜索区域的纵坐标位置
      参数width:待搜索区域的长度
      参数height:待搜索区域的高度
      参数handler：搜索到对象后，回调handler函数
在子对象中进行搜索，符合条件的对象需和矩形区域(x,y,width,height)相交。
### insertChild(index,child)    
    
      参数index: 子对象插入的位置索引
      参数child：待插入的子对象
将一个子对象插入到本对象children集合的指定位置。
### addChild(child)
insertChild的简化版本，用于将子对象插入children集合的末尾位置。
### removeChild(child)    
    
      参数child：待删除的子对象
删除指定的子对象。
### removeAllChildren()
清空所有子对象。