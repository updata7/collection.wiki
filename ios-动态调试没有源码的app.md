## 1、环境： 越狱ios、mac电脑



## 2、为ios拷贝debugserver

- 2.1 找到mac下的 /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/DeviceSupport/XX系统/DeveloperDiskImage.dmg  双击DeveloperDiskImage.dmg

- 2.2 得 /usr/bin/debugserver 将其拷贝到某个目录

- 2.3 对debugserver进行瘦身，

  lipo -thin arm64 ./debugserver -output ./debugserver

  其中arm64要根据测试的ios设备型号作修改

  关于指令集如下参考：

  ARMv8/ARM64: iPhone 6(Plus), iPhone 5s, iPad Air(2), Retina iPad Mini(2,3)

  ARMv7s: iPhone 5, iPhone 5c, iPad 4 

  ARMv7: iPhone 3GS, iPhone 4, iPhone 4S, iPod 3G/4G/5G, iPad, iPad 2, iPad 3, iPad Mini 

  ARMv6: iPhone, iPhone 3G, iPod 1G/2G

- 2.4 给debugserver添加task_for_pid权限。
  2.4.1 查看原始的debugserver的签名属性命令：ldid -e ./debugserver

   如果结果显示出现乱码，就证明ldid有问题

  2.4.2 新建一个entitlement.plist文件，内容为以下内容：
        <?xml version="1.0" encoding="UTF-8"?>

  ```
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/ PropertyList-1.0.dtd">
    <plist version="1.0">
    <dict>
    <key>com.apple.springboard.debugapplications</key>
    <true/>
    <key>run-unsigned-code</key>
    <true/>
    <key>get-task-allow</key>
    <true/>
    <key>task_for_pid-allow</key>
    <true/>
    </dict> 
    </plist>
  ```

  2.4.3 替换原始的属性列表，执行命令：

  ​		codesign -s - --entitlements entitlement.plist -f debugserver

  2.4.4 拷贝debugserver 到手机 

  ​		scp debugserver root@yourPhoneIp:/usr/bin/

  2.4.5 如果使用失败先看下debugserver有没有可执行权限，如果没有，则给予r权限：

  ​      chmod 777 /usr/bin/debugserver

  

## 3、手机端，执行命令：debugserver *:1212 -a "WeChat"    --假设是对WeChat这个app



## 4、mac端，执行 lldb，然后 process connect connect://yourPhoneIp:1212