安卓app架构与示例

1. 架构是什么？[原文](https://medium.com/@asheshb/what-is-architecture-android-app-architecture-by-example-part-1-7ffa2cbfc0df)
1. 编程原则[原文](https://medium.com/@asheshb/programming-principles-android-app-architecture-by-example-part-2-5-41d87eaf30bf)
1. 层级架构[原文](https://blog.usejournal.com/layered-architecture-android-app-architecture-by-example-part-3-5-1ed5c644a152)
1. Clean 架构[原文](https://medium.com/@asheshb/clean-architecture-android-app-architecture-by-example-part-4-5-360c792d3fa7)
1. 示例[原文](https://medium.com/@asheshb/sample-app-android-app-architecture-by-example-part-5-5-a57ec04a93d9)

这5篇文章的目标是想介绍开发安卓主流app主流的架构。首先简要介绍什么是架构？计算机和电子工业以IEEE的定义作为开发标准：
```
The fundamental concepts or properties of a system in its environment embodied in its elements, relationships, and in the principles of its design and evolution. — IEEE
```
这个定义的关键字有：系统的基本概念和基本属性，系统的环境，系统的设计和演变进化，元素，关系和原则。对于安卓app开发，可以把定义的范围缩小到Android平台下，面向对象语言(Java/Kotlin, c/c++)。
```
Architecture can be simply described as the placement of classes in an app and how they communicate. We draw an overview of roles and responsibilities of these classes while grouping them.
```
App架构简化描述为类和它们之间通信，并在总结类分组时给它们赋予它们的职责与角色。说到架构时，只关心类的职责与角色，小心不要掉入类的实现细节的诱惑中。架构要看它的先决条件，它的优点好处，也要考虑它的成本代价。
