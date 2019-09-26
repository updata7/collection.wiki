# 使用[frida-iOS-dump]((https://github.com/AloneMonkey/frida-ios-dump))遇到问题及解决方法

## 问题1

CryptographyDeprecationWarning: Support for unsafe construction of public numbers from encoded data will be removed in a future version. Please use EllipticCurvePublicKey.from_encoded_point  self.curve, Q_S_bytes

## 原因

paramiko 2.4.2 依赖 cryptography，而最新的cryptography==2.5里有一些弃用的API。

## 解决

```
pip uninstall cryptography==2.5
pip install cryptography==2.4.2
```



## 问题2

Authentication failed.



## 原因及解决

dump.py 里需要修改下账号或密码

User = 'root'
Password = 'abc123'
Host = 'localhost'
Port = 2222



## 问题3

Failed to enumerate applications: unable to connect to remote frida-server: Unable to connect (connection refused)

*** Caught exception: <type 'exceptions.TypeError'>: 'NoneType' object is not iterable

Traceback (most recent call last):

  File "dump.py", line 312, in <module>

​    (session, display_name, bundle_identifier) = open_target_app(device, name_or_bundleid)

  File "dump.py", line 255, in open_target_app

​    for application in get_applications(device):

TypeError: 'NoneType' object is not iterable



## 原因

手机没有安装frida



## 解决

打开*cydia* 添加源:https://build.*frida*.re 







ps:本机使用命令 python2 ./dump.py app_name

