### 更换pip镜像的方法
在C:\Users**\AppData\Roaming中新建pip文件夹，并添加pip.ini内容如下：
```
[global]
index-url = http://mirrors.aliyun.com/pypi/simple/

[install]
trusted-host=mirrors.aliyun.com 
```