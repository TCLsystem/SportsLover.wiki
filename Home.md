新建文件夹并创建一个本地git库：
  $mkdir <name> 
  $cd <name>
  $git init

配置用户名以及邮箱：  
  $git config --global user.name zhijiao.li
  $git config --global user.email zhijiao.li@tcl.com

创建一个本地分支：
  $git checkout -b master

将本地git库与远程git库关联：
  $git remote add origin git@github.com:TCLsystem/SportsLover.git

查看是否关联成功：
  $git remote

将远程库的内容同步到本地：
  $git pull origin master

在本地库提交一次修改：
  $git add Gittest.txt
  $git status
  $git commit -m "大概说明有提交内容" 

将本地库的内容提交到远程库： 
  $git push origin master

附加推荐:最好在各自的分支内进行开发，然后再merge到master分支

批量提交修改：
   $git add .

查看分支：$git branch

创建分支：$git branch <name>

切换分支：$git checkout <name>

创建+切换分支：$git checkout -b <name>

合并某分支到当前分支：$git merge <name>

删除分支：$git branch -d <name>

创建与远程分支相同的本地分支：
git checkout -b 0.2 origin/0.2  
