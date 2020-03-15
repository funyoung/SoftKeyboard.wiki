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