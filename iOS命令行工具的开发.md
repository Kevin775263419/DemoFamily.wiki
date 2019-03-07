OC下生成命令行工具，需要xCode进行编译运行，而不是真的运行出来界面。运行之后生成的可执行文件，运行方式。

#### main函数的处理

1. Appdelegate中的main函数直接Return 0 之后，xcode运行之后，不会生成界面。

2. 编译运行尽量选择在Release环境下运行

3. 将生成的可执行未见copyy到  /usr/bin/execute file.就可以用命令行进行运行，如果报错误群贤不足。

4. chmod + x  top 路径 修改群贤，在用命令行直接执行就可以运行了

5. 打包签名的证书，已经用xcode已经处理过了，不需要惊醒额外的，手动编译，签名的处理。如果用自己的证书有期限到期的风险。

   注意：其他需要加载动态库的文件都必须得删除，例如，AppDelegate，storyBoard等等，只保留且能编译过项目。同时还得注意对于新的Mac系统来说 ，可执行文件已经没有办法copy到 /usr/bin/execute file 中。可以参考这种方式。https://blog.csdn.net/cjh965063777/article/details/53196388 

##### 静态功能分析，读取magic类型

1. 给定一个APP的可执行文件，得先分析文件类型，胖二进制文件，或者是arm64架构的文件，或者 v6 v7的文件
2. 读取可执行文件的前4个字节，就可以判断出类型，NSFileHandle类型进行字节的读取
3. 0x%x,以十六进制打印出来这些数据

##### 参数 argv【】接受

1. main函数接受的参数类型，argv【0】 第一个参数，可执行文件的路径
2. argc是参数的个数。

##### 权限类型

1. 当加入参数的时候，读取权限就出现了问题，NSFileHandle，对象类型传入的信息就是nil

2. 签名- 给可执行文件签上一定的权限，让他可以访问其他APP可执行文件的权限。这个签名就是钱权限

3. ldid -e executeFile  > entitlements 导入查看权限，参考springboard（最高级的权限读取） 进行签名权限。 还有另外一种签名权限，CodeSign

