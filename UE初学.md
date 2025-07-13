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

## 第五天（2025年7月3日）
### 学习内容
今天是把第四天没搞懂的从头搞懂一次

1、先说弹簧臂组件和摄像机组件，弹簧杆是用于让摄像机可以适应场景的，这些组件都要附着于角色的根组件上，弹簧杆附着根组件，摄像机附着弹簧杆

2、为了不让角色跟着控制器动，比如左右旋转，可以通过bUseControllerRotationYaw=false设置，注意蓝图里面也会有对应的值，如果发现代码里面设置了但不生效的话可以检查蓝图

3、为了让摄像机能跟着控制器旋转，需要将弹簧杆的bUsePawnControlRotatio=true,同时摄像机的bUsePawnControlRotation=false。因为弹簧杆动了，摄像机也就会动，摄像机不需要随着控制器动，不然会叠加旋转。

4、蓝图中的MappingContext和InputAction搭配使用，这是UE的EnchanceInput的逻辑。首先生成InputAction后，MappingContext就可以选择到对应的InputAction，并可以设置将什么输入传给他。比如键盘输入，鼠标输入。

这里需要注意的是，鼠标输入，会传一个Vector2D进去，左右移动为X，上下移动为Y。一般3D游戏往上推实际是向下看，所以Y要设置负值取值，这些是蓝图里面设置的。

而键盘输入，实际上就是捕获键盘上的键被按下，生成的是一个(1,0,0)的向量，不管哪个键都是，在UE的坐标系中，往前是X轴，往右是Y轴，所以如果想按S键向后的话，要对X取负值。如果想A D键左右移动的话，需要先将输入调整成YXZ的读取，将（1，0，0）的1读取到Y那里去，然后A键再取负值。

5、上述的输入最终都会传给设置的input，而这些input会再代码里面需要有对应的指针。

6、mappingcontext也是有对应的指针的，而且还要用

```
UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(Player);
    if (DefaultMapping) {
        Subsystem->AddMappingContext(DefaultMapping, 0);
    }
```
这样的代码将他激活成这个角色使用的mappingcontext，这是因为一个角色能使用的mappingcontext可能不止一个，在不同的状态可能需要处理不同的逻辑，比如中debuff了方向调转之类的。

7、除了生成对应的指针后，再蓝图里面绑定InputAction资源外，还需要写对应的逻辑函数，并用
```
EnhancedInputComponent->BindAction(LookAction, ETriggerEvent::Triggered, this, &APlayerCharacter::Look);
```
的方式绑定到对应的函数，这样键盘等物理输入就会传到函数里面了

8、Look函数，就是移动鼠标的视角逻辑，取出来对应的2D向量，然后用
```
AddControllerYawInput(LookVector.X);
AddControllerPitchInput(LookVector.Y);
```
添加给控制器即可

9、Move函数比较特别
```
//这两个实际就是拿到控制器的水平旋转
const FRotator Rotation = Controller->GetControlRotation();
const FRotator YawRotation(0, Rotation.Yaw, 0);

//这里就是将水平旋转向量转成世界坐标系下的向量
const FVector ForwardDirection = FRotationMatrix(YawRotation).GetUnitAxis(EAxis::X);
const FVector RightDirection = FRotationMatrix(YawRotation).GetUnitAxis(EAxis::Y);
AddMovementInput(ForwardDirection, MoveVector.X);
AddMovementInput(RightDirection, MoveVector.Y);
```
首先这里是希望按X键的时候，角色是朝当前的控制器视角的前方行走的，就是正对屏幕。所以是先取出来了控制器的水平旋转，然后换成世界坐标系下的旋转向量。将世界坐标系的旋转向量的X，和Y取出来，就是控制器的前方和右方。这时候让控制器朝这两个方向移动即可。

这段代码是第三人称的标准移动逻辑

## 第六天（2025年7月4日）
### 学习内容
今天学习的是动画，以让这个角色跑步的时候变成跑的动画，静止变成静止动画为例

动画也是需要生成C++类，然后生成对应的蓝图，蓝图里面首先要添加一个状态机。点进去状态机，添加跑和静止两种状态，这两种状态在对应条件可以互相转转变

这个条件就是角色的Speed是否大于0，大于就是跑，等于就是静止。

这个Speed是写在c++类里面的，Anim类有个方法NativeInitializeAnimation代表初始化，在这个初始化中要取到角色的移动Movement，然后还有个NativeUpdateAnimation是逐帧调用的函数，这里通过Movement取到速度赋值给Speed

蓝图获取到这个Speed，放到状态机中的判断条件里里面。然后将动画放入状态机中的节点

整个动画逻辑就做好了，然后将BP_Player的Animation换成这个蓝图即可

然后还继续学习了虚幻中的继承和组合，继承跟c++的一样，但是更推荐用组合，实际这里说的不太对，这两个不是同样的使用场景，UE中只有单继承，但可以用接口实现多继承的效果，这个还没研究。

然后了解了Actor Pawn Character的关系 Actor是很基础的对象类了，在场景中的对象都可以用它，Pawn复杂一些，可以加骨骼，比如小猫小狗可以用这个，他是继承Actor的，Character一般是用于人形对象的，他是继承Pawn的。

## 第七日（2025年7月6日）
今天学的内容比较的杂，挑重点记录

TArray，UE使用这个作为数组使用，替代vector，这个还是好理解的，当作普通数组用就可以了

Line Trace:射线检测，实际就是从两个坐标点画一条线，检查这条线上的物体，使用LineTraceSingleByChannel，这里需要说一下Channel，Channel我认为就是UE指定的碰撞方式，比如想检测物理碰撞，那各个有实体物体的都会标识实体Channel，但如果是可视检查，一些透明的物体就不会标识不可见的Channel。类似这样

组件化，就是将逻辑抽象到一个组件里面，组件可以附着于Actor对象的根节点上。这样是方便组件复用

生成子弹，这里着重说一下SpawnActor，首先会有一个TSubclassOf<T> bpclass; 这个bpclass在蓝图里可以被绑定一个继承T的蓝图类，实际在运行时bpclass就代表这个蓝图类了

SpawnActorDeferred<ABallProjectile>(BallProjectileClass, SpawnTransform);

SpawnActor<ABallProjectile>(BallProjectileClass, SpawnLocation, GetActorRotation());

这两个用法都类似，上面是延迟生成，延迟生成的意思就是我先弄出来一个对象给你，你可以设置他的属性，然后再生成。下面那个就是直接生成，我感觉很多此一举

这两个的<ABallProjectile>实际只是检测用的，关键还是后面的BallProjectileClass，这个就是bpclass。这两个都是用来生成Actor的

FTimerHandle 定时器，通过GetWorldTimerManager().SetTimer(FireTimerHandle, this, &AEnemy::Fire, FireInterval, true, FireDelay);这样来调用

还是好理解的，定时器的句柄，调用对象，调用函数，间隔，是否循环，延迟

注意这里的是否循环，代表是否不断循环这个定时器，直到执行ClearTimer，省去自己写了

## 第八-九日（2025年07月09日）
昨天和今天都在摸索碰撞检测

现在已知的是，一定要在蓝图里勾了simulation generates hit events，碰撞回调函数才会被触发

现在没完全搞懂的就是Collision Enable里面的Query Only和 Physics Only

我比较怀疑的就是使用 Physics Only就是交给物理系统去做碰撞检测，但如果物体的simulate physics没开，那就等于是没有检测了

而使用query only则是通过block overlap ignore的设置去做碰撞判断的

但开了simulate physics后，如果设置ignore的话，也是会穿过去的，这里还是比较迷

## 第十日 （2025年07月10日）
今天学习的是接口类，接口类还是挺好懂的，就是将方法抽象出来服用，但UE里面有点神奇
```
UFUNCTION(BlueprintNativeEvent, Category = "Health")
void Death();
virtual void Death_Implementation() = 0;
```
要类似这样的实现接口了类，调用的时候就是XXInterface::Execute_Death

BlueprintNativeEvent 会将修饰的函数映射到接口反射系统里面去，调用Execute_Death实际就是调用Death

Death又会根据是否是蓝图事件判断执行蓝图的Death相关还是还是Death_Implementation

## 第十一天（2025年07月11日）
今天学习的是Widget和Controller，Controller就是控制器，Widget类似UI，Widget里面可以加文本，加按钮这类东西

按钮的触发是通过对操作添加映射做的OnClicked.AddDynamic，跟子弹的OnHit很像

当需要操作UI菜单时，要调用SetInputMode(FInputModeUIOnly());

当要恢复操作时要调用，SetInputMode(FInputModeGameOnly()); 

UGameplayStatics::OpenLevel(this, FName(*UGameplayStatics::GetCurrentLevelName(this))); 这个调用方式时重载当前关卡

## 第十二天（2025年07月13日）
今天把入门学习完了，最后学习的时HealthWidget，HUD，和 声音，特效，都比较简单。

入门课程还是可以的，带着走了一遍，虽然比较啰嗦，有些深一点的地方没讲清楚，但总算时入门了，跨出了第一步。后面就要开始按项目去制作学习了

等到项目制作完毕了之后，再深入的研究DS

