## 安装

    1.下载 zip包

    2.解压zip包

    3.sublime  选择首选项 ->浏览插件

    4.然后把解压的目录 拖到插件目录

    5.重启sublime  

---

https://www.cnblogs.com/zhiyingzhou/p/5922420.html

## 下面以安装emmet插件为例:

首先访问github：https://github.com/

![](https://images2015.cnblogs.com/blog/939525/201609/939525-20160929234553016-1707061641.png)

然后在搜索框中输入emmet，按星最多的排序.

进入这个仓库然后找到下载链接:

![](https://images2015.cnblogs.com/blog/939525/201609/939525-20160929234729516-168041685.png)

 

 将下载下来的zip包，解压缩,会得到和压缩包同名的目录:

![](https://images2015.cnblogs.com/blog/939525/201609/939525-20160929234822641-1463197850.png)

打开sublime选择Preferences>Browser Packages，你会进入到sublime的插件目录,将上面解压缩得到的emmet目录拷贝或剪切到此目录，目录名称可以修改，不会对功能造成影响,只会影响在sublime编辑器中这个emmet插件的名称显示.记得安装完成后重启sublime。

现在我们新创建一个html文件来测试这个手动安装的插件是否可用：


提示我们去github中的pyv8仓库下载并手动去安装这个插件:

拷贝pyv8的github地址，并下载这个pyv8解压缩,将会得到下面三个文件:



按上面的步骤进入到sublime插件目录的父级目录,找到Installed Packages,在Installed Packages目录下创建PyV8目录，将上面解压缩得到的三个文件放入到这个新创建的目录中,重启sublime，会发现emmet已经有用了 