### 使用
--创建本地分支 <br>
$ git checkout -b b_test_0729 <br>

-- 修改代码， 然后提交 <br>
$ git add . && git commit -m "test" <br>

--创建 revision 并提交到 phabricator <br>
$ arc diff b_test_0729 <br>

--上面命令会弹出 vim ，需要填写一些信息，如下 <br>
<\<Replace this line with your revision title\>  -- title 必填 <br>
Summary:  -- 简述 必填 <br>
Test Plan:  -- 测试计划 必填，如果没有，可以填： NO <br>
Reviewers:  -- 指定审核人，必填，注意审查人是在 phabricator 上注册的用户账号，而且 Reviewers: 与审查人之间不能有空格，这是个坑 <br>
Subscribers: -- 可删除 <br>

\# NEW DIFFERENTIAL REVISION <br>
\# Describe the changes in this new revision. <br>
\# <br>
\# arc could not identify any existing revision in your working copy. <br>
\# If you intended to update an existing revision, use: <br>
\# <br>
\#   $ arc diff --update <revision> <br>

### 提交
如果 Reviewer 审查通过，就可以用 arc 进行提交了 <br>
$ arc land  -- 会自动合并到 origin master 并且删除当前本地分支 <br>

[phabricator 结合 arcanist 使用](https://www.cnblogs.com/grissom007/p/7257297.html) <br>

> arc list：列出当前peding的revision <br>
> arc patch：将pha上的revision变更patch到本地工作拷贝上 <br>
> arc amend：更新git commit的message，即：可以把pha上某个revision的message应用到本地git的某个commit上 <br>
> arc land：git专用，pha上评审完毕后，将本地分支做git push，所以需要有 origin <br>

[git与phabricator](https://www.jianshu.com/p/e8d520f65916) <br>
[Arcanist Workflows](https://secure.phabricator.com/w/guides/arcanist_workflows/)