#### 其别名 <br>
>  git config --global alias.co checkout <br>
#### 把add到stage状态的文件撤回
> $ git config --global alias.unstage 'reset HEAD --' <br>
然后就可以使用  git unstage [FileA] 来撤销。<br>
#### 撤销上一次commit
> git reset HEAD～1
#### 编辑commit历史
比如合并某几个commit，撤销某个commit，或者编辑一个commit log
> git rebase -i HEAD~[n]  //如果要编辑前面3个commit，则n=3