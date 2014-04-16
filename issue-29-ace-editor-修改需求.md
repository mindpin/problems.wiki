基于 ACE Editor 来开发便于自己使用的 Markdown 语法编辑器。

ACE Editor 下载地址：
http://ace.c9.io/#nav=about

希望能够做成一个 gem ，便于在不同的工程里引用。gem 的文件组织形式和调用方法都可以参考：
https://github.com/samknight/gollum_editor

------------------------

贴图特性：

类似 github issue comment 的体验：

![](http://mindpin.oss-cn-hangzhou.aliyuncs.com/image_service/images/a1Kl3fxC/a1Kl3fxC.png)

当剪贴板中有图片信息时，在输入框内按 ctrl + v 会触发上传逻辑，输入框内显示这样的文字。

![](http://mindpin.oss-cn-hangzhou.aliyuncs.com/image_service/images/Xr8VUgdw/Xr8VUgdw.png)

当图片上传完毕后，输入框内文字转为正确的 markdown 图片引用语法。

图片上传的后台可以基于 img.4ye.me 来做。

----------------------------

一些需要调研的地方：
ACE Editor 是封装好的编辑器，可能修改他的 ctrl + v 事件会比较麻烦。<br/>
我注意到一个事实，github 上所有用到 ACE Editor （或其他类似等宽编辑器，支持tab缩进）的地方，都没有图片粘贴上传机制。<br/>
issue comment 框有图片粘贴上传机制，但是不是等宽缩进语法高亮的编辑器。

所以，如果 ACE Editor 好改的话，就在 ACE Editor 上附加这种功能特性。<br/>
如果不好改的话，就做两种编辑器，<br/>
一种是普通的支持 Markdown 编辑的 ACE Editor。（简单配置它的参数即可，不用修改它）
另一种是编辑体验类似 github issue comment 的普通输入框，但是有贴图上传功能和磁盘图片上传功能。

![](http://mindpin.oss-cn-hangzhou.aliyuncs.com/image_service/images/TQ2U2lX8/TQ2U2lX8.png)

看这里，github issue comment 输入框支持三种图片引用方法，我们做的话只做两种，拖拽那个就算了。