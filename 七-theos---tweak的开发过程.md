这里只是简单的看到主要开发流程，细节需要去看theos.pdf文档
需要查看theos.pdf文档的发邮件775263419@qq.com 注明theos.pdf。

|          |       |       |      |      |      |
| :------: | :---: | :---: | ---- | ---- | ---- |
|          | dylib |       |      |      |      |
| Tweak.xm |       | deb包 |      |      |      |
|          | plist |       |      |      |      |
|          |       |       |      |      |      |

在mac端进行操作  Tweak.xm进行make 编译成dylib 和plist 文件，在通过make Package打包成deb包。在通过make install 通过ssh链接 在cydia安装之后就可以运行成功。