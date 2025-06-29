## 第一天（2025年06月29日）

### 学习内容
安装UE，配置VS，初步认识UE的界面，功能，视角移动等

学习路径是从UE的官网上学习

https://dev.epicgames.com/documentation/zh-cn/unreal-engine/code-a-firstperson-adventure-game-in-unreal-engine

### 问题

问题1：在做到自定义GameMode的时候，按教程的做法，无法选择到自己生成的蓝图，同时重启之后蓝图会找不到父类。但这个只在5.6引擎版本出现，5.5.4是没有这个问题的

然后发现是因为在生成项目的时候是用蓝图初始化，如果用的是CPP初始化也没有问题