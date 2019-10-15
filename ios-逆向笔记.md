## ios10系统以上安装ssh
	cydia -> 添加源 http://apt.abcydia.com -> 搜索 Dropbear 安装（用于ssh）
	cydia -> 搜索安装 openssh （openssh含有scp命令，故此安装用于scp命令）

## ios10系统以下安装 openssh
	cydia -> 搜索安装 openssh

# 砸壳

* [frida-ios-dump](https://github.com/AloneMonkey/frida-ios-dump)

        手机需要安装 frida，添加源 https://build.frida.re/frida/

# class-dump

* 用ps找出对应app，然后scp拷贝到电脑，class-dump -S -s -H app -o floder

## cycript 作用

	命令行 cycript -p bid 直接附加到进程
	可看ui层次、内存等，也可以运行自己的cycript脚本
	如遇 "Can't find variable: UIApplication" 的错误，则手机重装cycript

#### 	打印当前界面
	  cy# [[UIApp keyWindow] recursiveDescription] 没有自动换行不方便查看subview和superview
	
	  cy# UIApp.keyWindow.recursiveDescription().toString() 有自动换行 一般用这个

#### 	栗子 button 的调用class及method
	  cy# button = #address
	  cy# [button allTargets]
	  [NSSet setWithArray:@[#"<WCAccountLoginControlLogic: 0x17965090>"]]]
	  cy# [button allControlEvents]
	  64
	  cy# [button actionsForTarget: #0x17965090 forControlEvent: 64]
	  @["onFirstViewLogin"]
	  WCAccountLoginControlLogic:onFirstViewLogin 	目标函数



## otool 查看是否有加壳
	otool -l xxx.decrypted | grep crypt

        cryptoff 16384
        cryptsize 34816000
        cryptid 1
        cryptoff 16384
        cryptsize 39239680
        cryptid 1

        cryptid 为1表示未砸壳
## lipo 给脱壳的程序瘦身
	lipo -thin armv7 xxx.decrypted -output xxx_armv7.decrypted
	lipo -thin armv64 xxx.decrypted -output xxx_arm64.decrypted

## LLDB 与 debugserver 一起用
	iphone 连接 mac 调试 会在手机 /Application/usr/bin/ 下生成 debugserver
	拷贝 debugserver 到电脑 之后用 lipo 瘦身成 iphone对应ARM的格式，然后拷贝到 iphone /usr/bin/ 之后：
	
	1、iphone： debugserver -x backboard *:1234 target
	2、mac: lldb
	process connect connect://ip:1234

## FLEXLoader
        越狱插件，可以在手机上直观显示ui

## Tweak项目，不连接数据线到电脑，查看日志
        1、cydia 下载安装 syslogd to /var/log/syslog，添加源：BigBoss 一般自带
        2、grep xxx /var/log/syslog 可以查看NSLog输出的日志，如NSLog(@"xxx log");
        3、清空日志，远程到设备，cat /dev/null > /var/log/syslog