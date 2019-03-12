### KVO的简介

- KVO的全称是Key-Value Observing，俗称“键值监听”，可以用于监听某个对象属性值的改变

- ###### 当观察对象时，KVO机制动态创建一个新的名为：NSKVONotifying_对象名 的新类，该类继承自目标对象的本类，且 KVO 为 NSKVONotifying_对象名 重写观察属性的 set 方法。在这个过程，被观察对象的 isa 指针从指向原来的对象，被 KVO 机制修改为指向系统新创建的子类 NSKVONotifying_对象名 类，来实现当前类属性值改变的监听，这也就是前面所说的“黑魔法”

  | instance对象 |        NSKVONotifying_对象名        | class对象  |
  | :----------: | :---------------------------------: | :--------: |
  |              |                 isa                 |    isa     |
  |              |             superclass              | superclass |
  |     isa      | setAge：（_NSSetIntValueAndNotify） |  setAge:   |
  |              |                class                |    age     |
  |              |               dealloc               |    ...     |
  |              |               _isKVO                |            |

  如图示：KVO的原理就是 让instance对象的isa 指针指向个由运行时，决定的的新类（NSKVONotifying_class对象），重写了class对象的方法。调用NSSetIntValueAndNofiy进行监听。

### _NSSet*ValueAndNotify的内部实现

```objective-c
[self willChangeValueForKey:@"age"];
//setter代码的实现
[self didChangeValueForkey:@"age"];
```

- 调用willChangeValueForKey:
- 调用原来的setter实现
- 调用didChangeValueForKey:
  - [x] didChangeValueForKey:内部会调用observer的observeValueForKeyPath:ofObject:change:context:方法

### KVO典型用法实例

YYKit](https://github.com/ibireme/YYKit)，很强大的开源类库。里面有个扩展类[NSObject+YYAddForKVO](https://github.com/ibireme/YYCategories/blob/master/YYCategories/Foundation/NSObject%2BYYAddForKVO.h)，里面对kvo做了一下封装，用起来方便好多。他通过运行时，动态的给类添加了属性，存储了所有的keyPath和回调。