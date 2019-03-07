Mach-O文件。iOS中编译product中，生成ipa的时候会产一个可执行文件，他的格式就是Mach-O格式的文件。还有很多其他的类似 dyld，静态库，动态库，之类的就是Mach-O文件。

##### APP从开发到安装到手机的过程

1. iOS代码经过，编译，链接，签名之后会在Products文件夹下形成一个.app的文件，显示包内容就可以找到跟项目名同名的可执行文件。
2. .app经过压缩zip格式，修改文件后缀之后可以将包变成ipa格式，进行越狱应用的安装（通过pp助手或者同步助手）
3. 还可以通过将ipa文件上传到appstore商店，进行商店下载

##### 逆向APP的思路

1. 界面分析
   - Cycript, Reveal
2. 代码分析
   - 对Mach-O文件的静态分析
   - MachOView、class-dump、Hopper Disassembleer、 ida等
3. 动态调试
   - 对运行中APP进行调试
   - debugserver、LLDB
4. 代码编写
   - 注入代码到APP中
   - 必要时还可能需要重新签名、打包ipa

##### class-dump

1. 顾名思义，它的作用就是把Mach-O文件的class信息给dump出来（把类信息给导出来），生成对应的.h头文件。
2. 官网地址：http://stevenygard.com/projects/class-dump/
3. 下载完工具包后将class-dump文件复制到Mac的/usr/local/bin目录，这样在终端就能识别class-dump命令了
4. 常用格式
   - class-dump  -H  Mach-O文件路径  -o  头文件存放目录
   - -H表示要生成头文件
   - -o用于制定头文件的存放目录

##### 代码编译的过程

1. OC语言—>汇编语言—>机器指令语言。 正常编译流程（机器指令语言就是最终生成的Mach-O文件）。
2. 机器指令语言—>汇编语言—>（失败）OC语言。反编译流程。
3. 在同一种架构平台下，每一条汇编指令都有与之对应的唯一的机器指令。
4. 不同的OC代码，编译出来的汇编代码可能是一样的

##### Hopper Disassmbler

1. Hopper Disassmbler能够将Mach-O文件的机器语言代码反编译成汇编代码、OC伪代码或者Swift伪代码。（不同的OC代码，编译出来的汇编代码可能是一样的会照成，所以读取汇编代码，会造成一定的代码误差）。
2. 常用快捷键：'Shift + Option + X' 找出哪里引用了这个方法

##### 动态库共享缓存（dyld share cache）

1. 从iOS3.1开始，为了提高性能，绝大部分的系统动态库文件都打包存放到了一个缓存文件中（dyld shared cache）。
   - dyld_shared_cache_armX的X代表ARM处理器指令集架构
   - v6架构
     - iPhone、iPhone3G
     - iPod Touch、iPod Touch2
   - v7架构
     - iPhone3GS、iPhone4、iPhone4S
     - iPad、iPad2、iPad3(The New iPad)
     - iPad mini
     - iPod Touch3G、iPod Touch4、iPod Touch5
   - v7s架构
     - iPhone5、iPhone5C
     - iPad4
   - arm64架构
     - iPhone5S、iPhone6、iPhone6 Plus、iPhone6S、iPhone6S Plus
     - iPhoneSE、iPhone7、iPhone7 Plus、iPhone8、iPhone8 Plus、iPhoneX
     - iPad5、iPad Air、iPad Air2、iPad Pro、iPad Pro2
     - iPad mini with Retina display、iPad mini3、iPad mini4
     - iPod Touch6
2. 所有指令集原则上都是向下兼容的。
3. 动态库共享缓存一个非常明显的好处是节省内存。
4. 现在的ida、Hopper反编译工具都可以识别动态库共享缓存。
5. 多个APP可以访问同一个UIKit，MapKit，等库，但是在实际访问的过程中基本上会访问UIkit，MapKit，的共享缓存库。

##### 动态库的加载

1. 在Mac\iOS中，是使用了/usr/lib/dyld程序来加载动态库
   - dyld
     - dynamic link editor，动态链接编辑器。
     - dynamic loader，动态加载器。
   - dyld源码
     - <https://opensource.apple.com/tarballs/dyld/>
2. 从动态库共享缓存抽取动态库
   - 可以使用dyld源码中的launch-cache/dsc_extractor.cpp
   - 将#if 0前面的代码删除（包括#if 0），把最后面的#endif也删掉
   - 编译dsc_extractor.cpp
     - clang++ -o dsc_extractor dsc_extractor.cpp
   - 使用dsc_extractor
     - ./dsc_extractor  动态库共享缓存文件的路径   用于存放抽取结果的文件夹!

#### 