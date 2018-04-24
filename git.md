# git 相关

## 过滤文件不被git监控
git目录  .gitgnore 文件内添加需要过滤的文件或文件夹名   按行分隔即可  前面加# 代表注释  

## 常用命令
添加指定文件到暂存区 <code>git add [file1] [file2] ...</code>

添加所有文件到暂存区 <code>git add --all</code>

提交暂存区到仓库区  <code>git commit -m [message]</code>

提交暂存区的指定文件到仓库区   <code>git commit [file1] [file2] ... -m [message]</code>

推送到远程仓库   <code>git push origin [branch]</code>

列出所有本地分支  <code>git branch</code>

新建一个分支并切换到该分支  <code>git checkout -b [branch]</code>

切换到指定分支，并更新工作区   <code>git checkout [branch-name]</code>

合并指定分支到当前分支  <code>git merge [branch]</code>


