## iOS程序的内存布局

| (从地地址到高地址)保留区 |                            保留区                            |      |
| :----------------------: | :----------------------------------------------------------: | ---- |
|          代码段          |                        编译之后的代码                        |      |
|          数据段          |            字符串常量：比如NSString *str = @"123"            |      |
|        堆（heap）        | 堆：通过alloc、malloc、calloc等动态分配的空间，分配的内存空间地址越来越大 |      |
|       栈（stack）        |  栈：函数调用开销，比如局部变量。分配的内存空间地址越来越小  |      |
|          内核区          |                            内核区                            |      |

### 数据段

- 字符串常量：比如NSString *str = @"123"
- 已初始化数据：已初始化的全局变量、静态变量等
- 未初始化数据：未初始化的全局变量、静态变量等

### 堆区

-   堆：通过alloc、malloc、calloc等动态分配的空间，分配的内存空间地址越来越大  

### 栈区

-   栈：函数调用开销，比如局部变量。分配的内存空间地址越来越小  

## 内存管理方案

### Tagged Pointer

- 从64bit开始，iOS引入了Tagged Pointer技术，用于优化NSNumber、NSDate、NSString等小对象的存储
- 在没有使用Tagged Pointer之前， NSNumber等对象需要动态分配内存、维护引用计数等，NSNumber指针存储的是堆中NSNumber对象的地址值
- 使用Tagged Pointer之后，NSNumber指针里面存储的数据变成了：Tag + Data，也就是将数据直接存储在了指针中
- 当指针不够存储数据时，才会使用动态分配内存的方式来存储数据
- objc_msgSend能识别Tagged Pointer，比如NSNumber的intValue方法，直接从指针提取数据，节省了以前的调用开销
- 如何判断一个指针是否为Tagged Pointer？待确认

### NONPOINTER_ISA

- [ ] 查看内存管理的数据结构

### 散列表

- [ ] 查看内存管理的数据结构

## 数据结构

- 在64bit中，引用计数可以直接存储在优化过的isa指针中，也可能存储在SideTable类中(引用计数的存储)

  ```objective-c
  strct SliderTable {
      spinlock_t lock;
      RefcountMap refcnts;
      weak_table_t weak_table;
  }
  ```

  

- refcnts是一个存放着对象引用计数的散列表

### SplinLock_t(自旋锁)

1. SplinLock是自旋锁，忙等锁。
2. 适应于轻量级数据的访问
   - 内存管理的引用计数 + 1 - 1的操作

### RefcountMap（引用计数表）

### weak_table_t（弱引用表）

## ARC&MRC（AutoReference）

### 自动引用计数

1. ARC是LLVM和RunTime协作的结果
2. ARC中禁止调用retain/release/retainCount/dealloc
3. ARC中新增weak，strong属性关键字

### 手动引用计数

- 当调用alloc、new、copy、mutableCopy方法返回了一个对象，在不需要这个对象时，要调用release或者autorelease来释放它
- 想拥有某个对象，就让它的引用计数+1；不想再拥有某个对象，就让它的引用计数-1

## 引用计数

### alloc实现

### retain实现

### dealloc实现

- 当一个对象要释放时，会自动调用dealloc，接下的调用轨迹是
  - [ ] dealloc
  - [ ] _objc_rootDealloc
  - [ ] rootDealloc
  - [ ] object_dispose
  - [ ] objc_destructInstance、free
- 作用就是，清楚当前的成员变量，将指向当前对象的弱指针置为nil

## AutoReleasePool

- 自动释放池的主要底层数据结构是：__AtAutoreleasePool、AutoreleasePoolPage

- 调用了autorelease的对象最终都是通过AutoreleasePoolPage对象来管理的

- clang重写@autoreleasepool

  ```objective-c
  Class AutoreleasePoolPage {
      magic_t const magic;
      id *next;
      pthread_t const thread;
      AutoreleasePoolPage *const parent;
      AutoreleasePoolPage *child;
      unit32_t const depth;
      unit32_t hiwat;
  }
  ```

### 数据结构

|        AutoreleasePoolPage        |        AutoreleasePoolPage        |        AutoreleasePoolPage        |
| :-------------------------------: | :-------------------------------: | :-------------------------------: |
|        magic_t const magic        |        magic_t const magic        |        magic_t const magic        |
|             id *next              |             id *next              |                                   |
|      pthread_t const thread       |      pthread_t const thread       |      pthread_t const thread       |
| AutoreleasePoolPage *const parent | AutoreleasePoolPage *const parent | AutoreleasePoolPage *const parent |
|    AutoreleasePoolPage *child     |    AutoreleasePoolPage *child     |    AutoreleasePoolPage *child     |
|       unit32_t const depth        |       unit32_t const depth        |       unit32_t const depth        |
|          unit32_t hiwat           |          unit32_t hiwat           |          unit32_t hiwat           |
|                ….                 |                …..                |                …..                |
|               …...                |               …...                |               …...                |

- 每个AutoreleasePoolPage对象占用4096字节内存，除了用来存放它内部的成员变量，剩下的空间用来存放autorelease对象的地址
- 所有的AutoreleasePoolPage对象通过双向链表的形式连接在一起（是用栈为节点）
- AutoreleasePool可以嵌套使用，多次嵌套就是多次插入哨兵对象

### 使用流程

1. 调用push方法会将一个POOL_BOUNDARY入栈，并且返回其存放的内存地址

2. 调用pop方法时传入一个POOL_BOUNDARY的内存地址，会从最后一个入栈的对象开始发送release消息，直到遇到这个POOL_BOUNDARY

3. id *next指向了下一个能存放autorelease对象地址的区域  

   总结：当使用autoReleasePoolPage时除了首先安置他内部的对象，例如magic,next(指向下一个autoRelease对象的内存地址)，还有以双向链表链接的下一个AutoReleasePoolPage或者上一个。安置好他内部的对象之之后，首先会执行第一步Push一个标志（边界）进栈，然后执行对需要autorelease的对象，入栈。等需要释放对象的时候，会按照出栈的顺序，对需要release的对象进行释放，也就是执行第二步，知道遇到第一次的POOL_BOUNDARY（第一次push插入标志），就结束释放对象。

### 使用场景

在for循环alloc图片数据等内存消耗较大的场景手动插入AutoReleasePool

## 弱引用

1. 初始化时：runTime会调用object_initWeak函数，初始化一个新的weak指针指向对象的地址

2. 添加引用的时候：object_initWeak函数会调用object_storeWeak。

   - object_storeWeak的作用就是更新指针指向，创建对应的弱引用表

3. 释放时调用clearDeallocating函数，clearDeallocating函数首先根据对象地址获取获取所有weak指针值的数组，然后遍历这个数组，把其中的数据设为nil，最后找到entry从weak表中删除，最后清理对象的记录

   总结：添加weak变量   object_initWeak   object_storeWeak  weak_register_no_lock()

   ​            清除weak变量，同时设置指向nil  dealloc()  weak_clear_no_lock()

## 循环引用

- [ ] 请查看CADisplayLink，NSTimer使用注意中当中提到解决方案

## CADisplayLink、NSTimer使用注意

- CADisplayLink、NSTimer会对target产生强引用，如果target又对它们产生强引用，那么就会引发循环引用

### 解决方案

1. 用block，用weakSelf

   ```objective-c
       __weak typeof(self) weakSelf = self;
       self.timer = [NSTimer scheduledTimerWithTimeInterval:2.0 repeats:YES block:^(NSTimer * _Nonnull timer) {
           [weakSelf CharReverse:nil];
       }];
   ```

2. 使用代理对象（NSProxy）

   ```objective-c
   //待放....
   ```

## GCD定时器

- NSTimer依赖于RunLoop，如果RunLoop的任务过于繁重，可能会导致NSTimer不准时

- 而GCD的定时器会更加准时

  ```objective-c
      //创建一个定时器
      dispatch_source_t timer = dispatch_source_create(DISPATCH_SOURCE_TYPE_TIMER, 0, 0, <#dispatchQueue#>);
      
      //设置时间 几秒后执行  以及时间间隔
      dispatch_source_set_timer(timer, DISPATCH_TIME_NOW, <#intervalInSeconds#> * NSEC_PER_SEC, <#leewayInSeconds#> * NSEC_PER_SEC);
      
      //设置回调
      dispatch_source_set_event_handler(timer, ^{
          <#code to be executed when timer fires#>
      });
      
      //启动定时器
      dispatch_resume(timer);
  ```

  