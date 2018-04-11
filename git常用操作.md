工作区，暂存区，
#### 别名 <br>
>  git config --global alias.co checkout <br>
#### 把add到stage状态的文件撤回
> $ git reset HEAD -- <br>
#### 撤销上一次commit
> git reset HEAD～1
#### 编辑commit历史
比如合并某几个commit，撤销某个commit，或者编辑一个commit log
> git rebase -i HEAD~[n]  //如果要编辑前面3个commit，则n=3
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
