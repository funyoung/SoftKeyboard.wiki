```
Every element of a software application - 
a component, a layer, a package, a class or a method 
should have one concern and implement it well.
```
SoftKeyboard本是一个小Demo，所以工程里的编程原则应用情况比较接近一个小开发团队或app自由开发者的应用。

这个app目标是简单演示怎么开发一个安卓软件盘，代码很大程度复用了安卓输入法框架提供的实现基类，对输入发应用的关注点分离也很简明。

各个粒度的元素
Component: 安卓app工程源码的一个module视为一个component，只有一个，想很多app开始的样子。
Layer:程序比较简单，没有进行分层，对3000行代码左右的小规模的程序只有一个层级，简单明了。
Package: 产品代码有com.inputmethodcommon和com.example.android.softkeyboard.
Class: 
 -CandidateView	
 -ImePreferences
 -LatinKeyboard	
 -LatinKeyboardView	
 -SoftKeyboard

 -InputMethodSettingsFragment
 -InputMethodSettingsImpl
 -InputMethodSettingsInterface
Method: 每个类里的方法

这些元素的关注点汇总起来有哪些，然后编程原则S.O.L.I.D在这些元素身上运用的怎么样？

面向接口编程
SoftKeyboard工具在xml文件里配置键盘布局信息，Keyboard类从xml里由类XmlResourceParser解析出信息。这里Keyboard类是Domain层的类，XmlResourceParser和xml属于Data层，它们之间是具体类实现依赖，没有接口抽象。因此，如果有需要从另一种格式（proto, json, ini,等）的布局配置加载键盘时，整个Keyboard类和依赖于它的UI层类都受到影响。

按照关注点分离原则和S.O.L.I.D原则，想要把变化影响范围限制，首先可以分层（java的package和Android Studio的module）都可以实现，层间依赖形成单向的，利用层与层之间的边界来隔断，限制变化只在它应该出现的层里。其次就是面向接口编程，Keyboard依赖于KeyboardProvider 接口加载键盘信息，而KeyboardXmlProvider实现接口。之后再加KeyboardIniProvider之类的实现OCP原则（对扩展开放）

依赖倒置原则DIP
高层级的类不能依赖低层级的类，Keyboard类是Domain层，而XmlResourceParser是Data层。Domain是应用逻辑相关，抽象层次更高，xml文件和它的Parser是平台服务框架，层次更低。因此Keyboard类不应该依赖xml，它们需要加接口阻断实现类的依赖。
UI -use-> Domain <-use- Data
KeyboardView(UI) -use-> Keyboard(Domain) -use-> KeyboardProvider(Domain, interface) <|-implement- XmlKeyboardProvider(Data, Adapter) -use-> XmlResourceParser(Data extension, 3rd lib)

