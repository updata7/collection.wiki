# ios 逆向笔记

## 10系统以上SSH连接不上

```
cydia -> 添加源 http://apt.abcydia.com -> 搜索 Dropbear 安装
```

## ios 安装 scp命令

```
cydia->搜索安装 openssh
```

## cycript 作用

```
命令行 cycript -p bid 直接附加到进程
可看ui层次、内存等，也可以运行自己的cycript脚本
```

#### 打印当前界面

```
cy# [[UIApp keyWindow] recursiveDescription] 没有自动换行不方便查看subview和superview

cy# UIApp.keyWindow.recursiveDescription().toString() 有自动换行 一般用这个
```

#### 栗子 button 的调用class及method

```
cy# button = #address
cy# [button allTargets]
[NSSet setWithArray:@[#"<WCAccountLoginControlLogic: 0x17965090>"]]]
cy# [button allControlEvents]
64
cy# [button actionsForTarget: #0x17965090 forControlEvent: 64]
@["onFirstViewLogin"]
WCAccountLoginControlLogic:onFirstViewLogin 	目标函数
```



## otool 查看是否有加壳

```
otool -l xxx.decrypted | grep crypt
```

## lipo 给脱壳的程序瘦身

```
lipo -thin armv7 xxx.decrypted -output xxx_armv7.decrypted
lipo -thin armv64 xxx.decrypted -output xxx_arm64.decrypted
```

## LLDB 与 debugserver 一起用

```
iphone 连接 mac 调试 会在手机 /Application/usr/bin/ 下生成 debugserver
拷贝 debugserver 到电脑 之后用 lipo 瘦身成 iphone对应ARM的格式，然后拷贝到 iphone /usr/bin/ 之后：

1、iphone： debugserver -x backboard *:1234 target
2、mac: lldb
	process connect connect://ip:1234
```
![test](/Users/chenk/Documents/ours/Dad/回忆/IMG_20180626_201942.jpg)