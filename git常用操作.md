#### 分支操作
##### 创建分支
> git branch dev
##### 切换分支
> git checkout dev
##### 创建并切换分支
> git checkout -b dev
##### 查看分支
> git branch <br>
> git branch -r(查看远程分支)
##### 删除分支(不能在dev分支)
> git branch -d dev
##### 合并分支dev到当前分支
> git merge dev
##### 拉取远程分支（不能在本地分支x）
> git checkout -b 本地分支名x origin/远程分支名x <br>
> git fetch origin 远程分支名x:本地分支名x <br>
> git pull origin dev <br>
##### 将分支push到远程分支
> git push origin dev <br>
> git push origin <local_branch_name>:<remote_branch_name> <br>
##### 设置git push,pull默认的提交获取分支
> git branch --set-upstream-to=origin/dev 
##### 取消对master的跟踪
> git branch --unset-upstream master
##### 删除远程分支
> git branch -r -d origin/branch-name  <br>
> git push origin :branch-name

#### 合并commit
#####
[「Git」合并多个 Commit](https://www.jianshu.com/p/964de879904a)

### 工作区，暂存区， 版本库 <br>
#### 别名 <br>
>  git config --global alias.co checkout <br>
#### 把add到stage状态的文件撤回，用HEAD时，表示最新的版本。不丢弃工作区
> $ git reset HEAD -- <br>
#### 撤销上一次commit
> git reset HEAD～1
#### 编辑commit历史
比如合并某几个commit，撤销某个commit，或者编辑一个commit log
> git rebase -i HEAD~[n]  //如果要编辑前面3个commit，则n=3
#### 丢弃工作区的修改
> git checkout -- \<file\> <br>
The special "option" -- means "treat every argument after this point as a file name, no matter what it looks like." <br>
git checkout -- master  # discard uncommitted changes to the _file_ "master"
git checkout其实是用版本库里的版本替换工作区的版本，无论工作区是修改还是删除，都可以“一键还原”。<br>
有两种情况： <br>
　　一种是readme.txt自修改后还没有被放到暂存区，撤销修改就回到和版本库一模一样的状态； <br>
　　一种是readme.txt已经添加到暂存区后，又作了修改，撤销修改就回到添加到暂存区后的状态。<br>
#### 删除文件
> git rm test.txt <br>
> git commit -m "remove test.txt" <br>
#### 查看日志
> git log <br>
> git log --pretty=oneline <br>
#### 查看commit id
> git reflog <br>
#### 提交
> git push --set-upstream origin new_branch <br>

#### 暂存
暂存当前状态<br>
> git stash <br>
可以对进度添加备注
> git stash [save message] [-k|--no-keep-index] [--patch] <br>
显示暂存列表 <br>
> git stash list <br>
恢复暂存区和工作区进度
> git stash pop <br>
> git stash pop [--index] [stash@{0}] <br>
> git stash apply [--index] [<stash>] 不删除已恢复的进度，其他同git stash pop <br>
> git stash drop [<stash>] 删除某一个进度，默认删除最新进度 <br>
> git stash clear 删除所有进度 <br>
> git stash branch <branchname> <stash> 基于进度创建分支 <br>
