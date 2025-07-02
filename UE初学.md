## 第一天（2025年06月29日）

### 学习内容
安装UE，配置VS，初步认识UE的界面，功能，视角移动等

学习路径是从UE的官网上学习

https://dev.epicgames.com/documentation/zh-cn/unreal-engine/code-a-firstperson-adventure-game-in-unreal-engine

### 问题

问题1：在做到自定义GameMode的时候，按教程的做法，无法选择到自己生成的蓝图，同时重启之后蓝图会找不到父类。但这个只在5.6引擎版本出现，5.5.4是没有这个问题的

然后发现是因为在生成项目的时候是用蓝图初始化，如果用的是CPP初始化也没有问题

## 第二天（2025年06月30日）
### 学习内容
通过B站视频进行学习

https://www.bilibili.com/video/BV1af421R7BD?spm_id_from=333.788.player.switch&vd_source=af77a8cccb5e41dbd9d987e2ba0130ec&p=3

讲的还是比较好的，学习了两节内容

先学完这个入门课程，然后去学习

https://www.bilibili.com/video/BV1Le411w7FC/?spm_id_from=333.788.recommend_more_video.1&vd_source=af77a8cccb5e41dbd9d987e2ba0130ec

这个课程

### 问题
UE5.6的第一人称射击项目初始化蓝图转C++彻底不行，转为UE5.5

## 第三天（2025年07月01日）
### 学习内容
继续B站视频的学习

学了添加c++类，从c++类生成蓝图，指定pawn，c++中的蓝图属性，实际跟装饰器差不多，修饰变量和函数的。蓝图的初步使用。摄像机组件，摄像杆组件。UE的组件和cocos的也很像，也是一个树状结构，比如角色类的组件就是一棵树，有一个根节点，然后把相机组件附着到这个节点上就可以了

## 第四天（2025年7月2日）
### 学习内容
继续B站视频的学习

今天主要是学行为输入，也就是视角和移动，目前只是照着教程写了一遍代码，各逻辑什么意思没有搞懂，需要专门一个个的去弄懂他们。