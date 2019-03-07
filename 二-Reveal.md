Reveal是一款调试iOS程序UI界面的神器

官网：https://revealapp.com

下载：https://revealapp.com/download/

- 建议至少下载Reveal4版本，支持USB链接的调试，速度快，低版本的只能wifi链接调试

##### 调试环境配置1

1. iphone上安装Reveal Loader
   - 软件源：http://apt.so/codemjlee
   - 不要安装其他源的版本，有可能不支持新版的Reveal

##### 调试环境配置2

1. 安装完Reveal Loader之后，打开设置，选择需要调试的APP
   - 把需要调试的APP进行选中之后

##### 调试环境配置3



1. 找到Mac的Reveal中的RevealServer文件，覆盖iphone的
   $$
   /library/RhRevealLoader/RevealServer
   $$
   文件

2. 重启SpringBoard或者重启手机，可以在iPhone上输入终端命令

   - 重启SpringBoard：Killall SpringBoard
   - 重启手机：reboot

3. 找到Mac中的文件需要， Help - Show Reveal Libray in Finder - iOS libray - framework - RevealServer文件