### category的结构

```c
struct category_t (
const char *name ; .
classref_t cls;
struct method_ list_ ,t *instanceMethods;
struct method_ list_ ,t *classMethods;
struct protocol_ list_ t *protocols;
struct property. list_ ,t *instanceProperties; .
11 Fields below this point are not always present on disk.
struct property. list. .t *_ classProperties;
method_ list_ ,t *methodsForMeta(bool isMeta) f
if (isMeta) return classMethods;
else return instanceMethods;
Y
property_ list_ t *propertiesForMeta (bool isMeta, struct header_ info *hi);
);
```

### Category的加载处理过程

1. category的本质也是一个结构体，里面放着 对象方法，类方法，协议等等，而不是直接生成这些东西添加到原来的类的方法列表
2. 通过Runtime加载某个类的所有Category数据
3. 把所有Category的方法、属性、协议数据，合并到一个大数组中
   - 后面参与编译的Category数据，会在数组的前面
4. 将合并后的分类数据（方法、属性、协议），插入到类原来数据的前面

### 给分类“添加成员变量”

- 默认情况下，因为分类底层结构的限制，不能添加成员变量到分类中。但可以通过关联对象来间接实现。下面会写到关联对象

### 分类的作用

1. 声明私有方法
2. 分解体积庞大的类文件
3. 把Framework的私有方法公开

## +load方法，+initialize方法

### +load方法

- +load方法会在runtime加载类、分类时调用
- 每个类、分类的+load，在程序运行过程中只调用一次
- 调用顺序
  - 先调用类的+load
    - 按照编译先后顺序调用（先编译，先调用）
    - 调用子类的+load之前会先调用父类的+load
  - 再调用分类的+load
    - 按照编译先后顺序调用（先编译，先调用）
- tips： +load方法是根据方法地址直接调用，并不是经过objc_msgSend函数调用

### +initialize方法

- +initialize方法会在类第一次接收到消息时调用
- 调用顺序
  - 先调用父类的+initialize，再调用子类的+initialize
  - (先初始化父类，再初始化子类，每个类只会初始化1次)
- +initialize和+load的很大区别是，+initialize是通过objc_msgSend进行调用的，所以有以下特点
  - 如果子类没有实现+initialize，会调用父类的+initialize（所以父类的+initialize可能会被调用多次）
  - 如果分类实现了+initialize，就覆盖类本身的+initialize调用