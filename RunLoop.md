## RunLoop基本概念

### 什么是RunLoop

- 运行循环。
- 在程序运行过程中循环做一些事情。
- 是通过内部维护的事件循环来对事件或者消息进行管理的一个对象
- TIPS： 如果没有RunLoop程序就会直接退出

### 事件循环的效果

- [ ] 没有消息处理，休眠避免资源浪费
- [ ] 有消息处理，立刻被唤醒
- [ ] 用户态和内核态之间的切换

### 应用范畴

- 定时器（Timer）、PerformSelector
- GCD Async Main Queue
- 事件响应、手势识别、界面刷新
- 网络请求
- AutoreleasePool

## Runloop数据结构

### NSRunLoop

- iOS中有2套API来访问和使用RunLoop
  - [ ] Foundation：NSRunLoop
  - [ ] Core Foundation：CFRunLoopRef
- NSRunLoop和CFRunLoopRef都代表着RunLoop对象
  - [ ] NSRunLoop是基于CFRunLoopRef的一层OC包装
  - [ ] CFRunLoopRef是开源的
    - <https://opensource.apple.com/tarballs/CF/>

### NSRunLoop相关类

1. CFRunLoopRef
2. CFRunLoopModeRef
3. CFRunLoopSourceRef
4. CFRunLoopTimerRef
5. CFRunLoopObserverRef

### 关系CFRunLoopRef

CFRunLoopRef包含下面这几项

|     pthread     | 线程与Runloop一对一 |
| :-------------: | :-----------------: |
|  currentModel   |     当前的Model     |
|     models      |       models        |
|  commonModels   |    commonModels     |
| commonMoelItems |                     |
|                 |                     |
|                 |                     |

### 关系CFRunLoopModelRef

1. CFRunLoopModeRef代表RunLoop的运行模式
2. 一个RunLoop包含若干个Mode，每个Mode又包含若干个Source0/Source1/Timer/Observer
3. RunLoop启动时只能选择其中一个Mode，作为currentMode
   - [ ] 不同组的Source0/Source1/Timer/Observer能分隔开来，互不影响
4. 如果需要切换Mode，只能退出当前Loop，再重新选择一个Mode进入
5. 如果Mode里没有任何Source0/Source1/Timer/Observer，RunLoop会立马退出
6. 常见的2种Mode
   - kCFRunLoopDefaultMode（NSDefaultRunLoopMode）：App的默认Mode，通常主线程是在这个Mode下运行
   - UITrackingRunLoopMode：界面跟踪 Mode，用于 ScrollView 追踪触摸滑动，保证界面滑动时不受其他 Mode 影响

### 关系CFRunLoopObserverRef

#### 类型

可以为RunLoop添加Observer监听RunLoop的所有状态

```objective-c
typedef CF_OPTIONS(CFOptionFlags, CFRunLoopActivity) {
    kCFRunLoopEntry = (1UL << 0), //即将进入RunLoop
    kCFRunLoopBeforeTimers = (1UL << 1), //即将处理Timer
    kCFRunLoopBeforeSources = (1UL << 2),//即将处理 Sources
    kCFRunLoopBeforeWaiting = (1UL << 5),//即将进入休眠
    kCFRunLoopAfterWaiting = (1UL << 6),//即将从休眠中唤醒
    kCFRunLoopExit = (1UL << 7),//即将推出RunLoop
    kCFRunLoopAllActivities = 0x0FFFFFFFU
};
```

## 事件的循环机制

### Model(currentModel)中对应的功能

|          Source0          |       Source1        |                 Timers                 |             Observers             |
| :-----------------------: | :------------------: | :------------------------------------: | :-------------------------------: |
|       触摸事件处理        | 基于Port的线程间通信 |                NSTimer                 |       用于监听RunLoop的状态       |
| performSelector:onThread: |     系统事件捕捉     | performSelector:withObject:afterDelay: |      UI刷新（BeforeWaiting）      |
|                           |                      |                                        | Autorelease pool（BeforeWaiting） |

### 循环机制详解

- [x] 01、通知Observers：进入Loop

- [x] 02、通知Observers：即将处理Timers

- [x] 03、通知Observers：即将处理Sources

- [x] 04、处理Blocks

- [x] 05、处理Source0（可能会再次处理Blocks）

- [x] 06、如果存在Source1，就跳转到第8步

- [x] 07、通知Observers：开始休眠（等待消息唤醒）

- [x] 08、通知Observers：结束休眠（被某个消息唤醒）

  - - 01> 处理Timer

  - - - 02> 处理GCD Async To Main Queue

      - - 03> 处理Source1

- [x] 09、处理Blocks

- [x] 10、根据前面的执行结果，决定如何操作

- [x] 11、通知Observers：退出Loop

## RunLoop休眠的实现原理

|   用户态   |   内核态   |
| :--------: | :--------: |
| mach_msg() | mach_msg() |
|  处理消息  |            |
|            |            |

#### 内核态在等待消息

上面的表显示是用户态和内核态通过mach_msg()进行消息交互

1. 如果有消息就唤醒线程
2. 如果没有的话就让线程休眠

## RunLoop与线程

### 基本理解

- 每条线程都有唯一的一个与之对应的RunLoop对象
- RunLoop保存在一个全局的Dictionary里，线程作为key，RunLoop作为value
- 线程刚创建时并没有RunLoop对象，RunLoop会在第一次获取它时创建
- RunLoop会在线程结束时销毁
- 主线程的RunLoop已经自动获取（创建），子线程默认没有开启RunLoop

### 怎样实现一个常驻线程

1. 为当前线程开启一个RunLoop
2. 向该RunLoop中添加一个port/Sorce等来维持RunLoop的事件玄幻
3. 启动该Runloop

## RunLoop与NSTimer

默认情况下滑动tableView的时候定时器会失效

解决方案切换RunLoop的model的形式一般会从NSDefaultRunLoopMode到UITrackingRunLoopMode

## RunLoop在实际开中的应用

- 控制线程生命周期（线程保活）
  - 请查看怎么实现一个常驻线程
- 解决NSTimer在滑动时停止工作的问题
  - 请查看RunLoop与NSTimer
- 监控应用卡顿
  - YYKit中用定时器生成FPSLabel，用CADisplaylink也算是定时器的一种，来监控应用的卡顿
- 性能优化
  - 事务的处理，layer层的处理，在RunLoop结束休眠的时候异步处理任务，后续在详细讲解