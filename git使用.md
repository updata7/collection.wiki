## 更新远程github库到本地

- 1.git status -- 查看是否有冲突

- 2.没冲突的话，直接到第三步，有冲突的话，想忽略本地的修改：

  ​		git reset --hard origin/master

     不想忽略本地的修改：

  ​		git add filename

  ​		git commit -m "message"

    如果合并后觉得混乱

  ​		git reset --hard HEAD

- 3.git pull



## 上传本地的文件

​		git add .

​		git commit -m 'something'

​		git push



## 上传大文件 超过100M的

​		安装 git-lfs

​		brew install git-lfs

​		git lfs track “*.zip” --这里的 “ *.zip " 就是要上传的大文件的路径

​		git add .gitattributes

​		git add demo.gif

​		git commit -m "xxx"

​		git push 

