# 名称空间namespace
ternlight提供了全局函数namespace，用于创建一个名称空间，这样便于组织和调用各个API。每个名称空间都会提供两个函数：
  * namespace(name)
    用于创建下级名称空间。
  * classdef(clsName,parentClass,prototypes)  
    用于在该名称空间下声明和实现类。
        
        clsName: 类名称(string型)
        parentClass: 要继承的父类，此为可选参数，若无父类则省略该参数
        prototypes: 类的成员函数声明(JSON对象)


  ternlight中大部分对外暴露的类和函数都存在于tern名称空间下，tern下有两个下级名称空间Commands和Actions，分别用于定义和实现命令(参见[Command](Command.md))对象和动作对象。  

  通过classdef定义的类，可通过tern.isAssignableFrom(childType,parentType)函数来判断类型childType是否是从parentType继承而来的。    

# Javascript类的定义
由于Javascript语法的原因，声明与实现一个类(class)比较繁琐，因此ternlight提供了classdef函数来简化类的声明与实现。
例如，ternlight中tern.Connector的类的定义：
```javascript    
    tern.classdef('Connector',tern.UIElement,{
        /*static members*/
        width: 4,
        strokeStyle: 'rgba(175,175,170,255)',

        Connector: function(x,y){
            //....
        },

        getState: function(){return this._state;},

        //...
    });
```    
说明如下：
  * 上例是通过tern名称空间调用classdef，生成的Connector类也位于tern名称空间（使用其他名称空间调用classdef，作用亦类似，生成的类将位于相应的名称空间）； 因此代码中引入该类，应使用tern.Connector。  
  * prototypes中声明的与类名同名的函数将扮演构造函数的角色。(这个例子中就是Connector函数)
  * width、strokeStyle字段相当于类tern.Connector的静态成员变量；
  * prototypes中声明的其他函数，就是类的成员函数；
  * 建议遵循以下约定：
     * 1 私有函数或类的名称以双下划线开头，如：__init
     * 2 内部使用的（如ternlight内部使用，但不推荐应用直接调用的）函数或类的名称以单个下划线开头，如：_ToolDrager。

     ternlight尽量遵循以上约定（未完全遵循）。 
# 其他实用类     
## Point
坐标类，用于描述画布上一个点的位置。
### 属性
#### x: number
横坐标值
#### y: number
纵坐标值

## Text
继承自UIElement，可在画布上显示一段文本，并具有编辑能力——用户短时间内点击该text文本两次即可进入编辑状态，画布中出现文本框供用户输入，当再点击画布其他区域，则会结束编辑。
### 构造函数: Text(str,editable)
    
    str: 初始化显示文本
    editable: 指示是否可编辑
### 函数: edit() 
指示该Text对象进入编辑状态。   