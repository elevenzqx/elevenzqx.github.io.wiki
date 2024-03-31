Redis 上的报错：Failed to configure LOCALE for invalid locale name.

当前使用 ubuntu gcc 镜像：
 
```
dpkg-reconfigure locales
```

要想达到应用程序中正常显示中文字符的目的，要下面的三个变量应该如下

```
LANG=zh_CN.UTF-8   
LANGUAGE=zh_CN:zh:en_US:en   
LC_ALL=LC_ALL=zh_CN.UTF-8
```
