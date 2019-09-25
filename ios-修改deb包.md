* dpkg-deb -x ./xxx.deb ./floder    执行命令时 floder自己新建  这个会生成 Library 和 Appliction（如果有的话）
* dpkg-deb -e ./xxx.deb ./floder/DEBIAN  
* 之后可以改里面的东西了，改好后重新生成deb，执行命令 dpkg-deb -Zgzip -b ./floder xxx2.deb