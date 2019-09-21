# phpstorm 调试 php web page

## 下载安装xdebug

- 浏览器上输出phpinfo()的信息，然后右键，查看网页源代码，全部复制
  ![1569051729359](C:\Users\74750\Desktop\1.png)

- https://xdebug.org/wizard.php 进入这个网址，将刚才复制的源代码，放进去，然后点击 analyse my phpinfo() output

  ![1569037626333](C:\Users\74750\Desktop\2.png)

- 根据提示修改配置文件

  ![1569052011054](C:\Users\74750\AppData\Roaming\Typora\typora-user-images\1569052011054.png)



## 配置phpstorm

- 打开phpstorm，点击右上角的下三角符号，再点击 edit...

  ![1569052191613](C:\Users\74750\AppData\Roaming\Typora\typora-user-images\1569052191613.png)

- 点击加号，选择 php web page

  ![1569052299365](C:\Users\74750\AppData\Roaming\Typora\typora-user-images\1569052299365.png)

- Server 旁边的三个点，点击进入编辑

  ![1569052707838](C:\Users\74750\AppData\Roaming\Typora\typora-user-images\1569052707838.png)

- ![1569052841523](C:\Users\74750\AppData\Roaming\Typora\typora-user-images\1569052841523.png)

- ![1569052900095](C:\Users\74750\AppData\Roaming\Typora\typora-user-images\1569052900095.png)

- 最后，重启服务器，即可开始调试了