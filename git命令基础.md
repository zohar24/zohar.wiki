# 一. git介绍

### Git保存的文件对应4个状态:  
【Untracked】：没有加入Git管理的文件；  
【Unmodified】：已经提交文件（即已经存在于Git仓库中文件）；  
【Modified】：已经存在于Git仓库的文件，后面做了修改但是没有提交；  
【Staged】：存在于Git暂存区，待提交的文件   

![git](https://user-images.githubusercontent.com/34331065/56334313-6eb2a400-61ca-11e9-9caa-1a0a62bd9692.png)


### 四个区域
1. 【工作目录（Working Directory）】：PC上的一个目录，存放从 Git 仓库的压缩数据库中提取出来的文件，存放的文件状态
     **_Unmodified、Modified、Untracked_**
1. 【暂存区域（Staging Area）】：保存了下次提交的文件列表信息，文件状态：**_Staged_**
1. 【Git仓库目录（Local Repository）】：Git 用来保存项目的元数据和对象数据库的地方(存在于工作目录下的隐藏文件夹[.git]，备份这个文件夹即可备份整个仓库)，文件状态：**_Unmodified_**
1. 【远程仓库 （remote）】

![git三个区域](https://user-images.githubusercontent.com/34331065/56333521-1332e700-61c7-11e9-9099-072b3aa51a17.png)

### 三棵树

Working Directory：记录整个工作目录的文件树结构  
Index：预期的下一次提交的快照  
HEAD：上一次提交的快照，下一次提交的父结点  

![三棵树](https://user-images.githubusercontent.com/34331065/56334929-02856f80-61cd-11e9-8cc1-4dd67e2d411a.png)

# 二. git常用命令
### 1. 新建
1. 当前目录新建一个git代码库  
   > $git init
1. 新建一个目录，将其初始化为git代码库  
   > $git init [project-name]
1. **_下载一个项目和它的整个代码历史_**  
   > **_$git clone [url]_**

### 2. 配置

Git的设置文件为.gitconfig，它可以在用户主目录下（全局配置），也可以在项目目录下（项目配置）  
1. 显示当前的Git配置
   > $ git config --list

1. 编辑Git配置文件
   > $ git config -e [--global]

1. 设置提交代码时的用户信息
   > $ git config [--global] user.name "[name]"  
   > $ git config [--global] user.email "[email address]"

### 3. 增加/删除文件

1. **_添加指定文件到暂存区_**
   > **_$ git add [file1] [file2] ..._**

1. 添加指定目录到暂存区，包括子目录
   > $ git add [dir]

1. **_添加当前目录的所有文件到暂存区_**
   > **_$ git add ._**

1. 添加每个变化前，都会要求确认
1. 对于同一个文件的多处变化，可以实现分次提交
   > $ git add -p

1. 删除工作区文件，并且将这次删除放入暂存区
   > $ git rm [file1] [file2] ...

1. 停止追踪指定文件，但该文件会保留在工作区
   > $ git rm --cached [file]

1. 改名文件，并且将这个改名放入暂存区
   > $ git mv [file-original] [file-renamed]

### 4. 代码提交

1. **_提交暂存区到仓库区_**
   > **_$ git commit -m [message]_**

1. **_提交暂存区的指定文件到仓库区_**
   > **_$ git commit [file1] [file2] ... -m [message]_**

1. 提交工作区自上次commit之后的变化，直接到仓库区
   > $ git commit -a

1. 提交时显示所有diff信息
   > $ git commit -v

1. 使用一次新的commit，替代上一次提交
1. 如果代码没有任何新变化，则用来改写上一次commit的提交信息
   > $ git commit --amend -m [message]

1. 重做上一次commit，并包括指定文件的新变化
   > $ git commit --amend [file1] [file2] ...
   
   
### 5. 分支

1. **_列出所有本地分支_**
   > **_$ git branch_**

1. 列出所有远程分支
   > $ git branch -r

1. **_列出所有本地分支和远程分支_**
   > **_$ git branch -a_**

1. **_新建一个分支，但依然停留在当前分支_**
   > **_$ git branch [branch-name]_**

1. **_新建一个分支，并切换到该分支_**
   > **_$ git checkout -b [branch]_**

1. 新建一个分支，指向指定commit
   > $ git branch [branch] [commit]

1. 新建一个分支，与指定的远程分支建立追踪关系
   > $ git branch --track [branch] [remote-branch]

1. **_切换到指定分支，并更新工作区_**
   > **_$ git checkout [branch-name]_**

1. **_切换到上一个分支_**
   > **_$ git checkout -_**

1. 建立追踪关系，在现有分支与指定的远程分支之间
   > $ git branch --set-upstream [branch] [remote-branch]

1. 合并指定分支到当前分支
   > $ git merge [branch]

1. 选择一个commit，合并进当前分支
   > $ git cherry-pick [commit]

1. **_删除分支_**
   > **_$ git branch -d [branch-name]_**

1. 删除远程分支
   > $ git push origin --delete [branch-name]
   > $ git branch -dr [remote/branch]
   
   
### 6. 标签

1. 列出所有tag
   > $ git tag

1. 新建一个tag在当前commit
   > $ git tag [tag]

1. 新建一个tag在指定commit
   > $ git tag [tag] [commit]

1. 删除本地tag
   > $ git tag -d [tag]

1. 删除远程tag
   > $ git push origin :refs/tags/[tagName]

1. 查看tag信息
   > $ git show [tag]

1. 提交指定tag
   > $ git push [remote] [tag]

1. 提交所有tag
   > $ git push [remote] --tags

1. 新建一个分支，指向某个tag
   > $ git checkout -b [branch] [tag]
   
### 7. 查看信息

1. **_显示有变更的文件_**
   > **_$ git status_**

1. **_显示当前分支的版本历史_**
   > **_$ git log_**

1. 显示commit历史，以及每次commit发生变更的文件
   > $ git log --stat

1. 搜索提交历史，根据关键词
   > $ git log -S [keyword]

1. 显示某个commit之后的所有变动，每个commit占据一行
   > $ git log [tag] HEAD --pretty=format:%s

1. 显示某个commit之后的所有变动，其"提交说明"必须符合搜索条件
   > $ git log [tag] HEAD --grep feature

1. 显示某个文件的版本历史，包括文件改名
   > $ git log --follow [file]  
   > $ git whatchanged [file]  

1. 显示指定文件相关的每一次diff
   > $ git log -p [file]

1. 显示过去5次提交
   > $ git log -5 --pretty --oneline

1. 显示所有提交过的用户，按提交次数排序
   > $ git shortlog -sn

1. 显示指定文件是什么人在什么时间修改过
   > $ git blame [file]

1. **_显示暂存区和工作区的代码差异_**
   > **_$ git diff_**

1. 显示暂存区和上一个commit的差异
   > $ git diff --cached [file]

1. 显示工作区与当前分支最新commit之间的差异
   > $ git diff HEAD

1. 显示两次提交之间的差异
   > $ git diff [first-branch]...[second-branch]

1. 显示今天你写了多少行代码
   > $ git diff --shortstat "@{0 day ago}"

1. 显示某次提交的元数据和内容变化
   > $ git show [commit]

1. 显示某次提交发生变化的文件
   > $ git show --name-only [commit]

1. 显示某次提交时，某个文件的内容
   > $ git show [commit]:[filename]

1. 显示当前分支的最近几次提交
   > $ git reflog

1. 从本地master拉取代码更新当前分支：branch 一般为master
   > $ git rebase [branch]
   
### 8. 远程同步
   > **_$ git remote update  --更新远程仓储_**
1. 下载远程仓库的所有变动
   > $ git fetch [remote]

1. 显示所有远程仓库
   > $ git remote -v

1. 显示某个远程仓库的信息
   > $ git remote show [remote]

1. 增加一个新的远程仓库，并命名
   > $ git remote add [shortname] [url]

1. **_取回远程仓库的变化，并与本地分支合并_**
   > **_$ git pull [remote] [branch]_**

1. **_上传本地指定分支到远程仓库_**
   > **_$ git push [remote] [branch]_**

1. 强行推送当前分支到远程仓库，即使有冲突
   > $ git push [remote] --force

1. 推送所有分支到远程仓库
   > $ git push [remote] --all
   
### 9. 撤销

1. 恢复暂存区的指定文件到工作区
   > $ git checkout [file]

1. 恢复某个commit的指定文件到暂存区和工作区
   > $ git checkout [commit] [file]

1. 恢复暂存区的所有文件到工作区
   > $ git checkout .

1. 重置暂存区的指定文件，与上一次commit保持一致，但工作区不变
   > $ git reset [file]

1. **_重置暂存区与工作区，与上一次commit保持一致_**
   > **_$ git reset --hard_**

1. 重置当前分支的指针为指定commit，同时重置暂存区，但工作区不变
   > $ git reset [commit]

1. 重置当前分支的HEAD为指定commit，同时重置暂存区和工作区，与指定commit一致
   > $ git reset --hard [commit]

1. 重置当前HEAD为指定commit，但保持暂存区和工作区不变
   > $ git reset --keep [commit]

1. 新建一个commit，用来撤销指定commit
1. 后者的所有变化都将被前者抵消，并且应用到当前分支
   > $ git revert [commit]

1. 暂时将未提交的变化移除，稍后再移入
   > $ git stash
   > $ git stash pop
   
### 10. 其他

1. 生成一个可供发布的压缩包
   > $ git archive

# 三. git恢复被修改的文件
恢复到最后一次提交的改动：
```
git checkout -- + 需要恢复的文件名
```
但是，需要注意的是，如果该文件已经 add 到暂存队列中，下面的命令就不灵了  
需要先让这个文件取消暂存：
```
git reset HEAD -- + 需要取消暂存的文件名`
```
然后再使用第一条命令

如果感觉命令多了记不住，那就为git配置两个别名，比如：
```
git config --global alias.unstage 'reset HEAD --'
git config --global alias.restore 'checkout --'
```

我们拿 README.md 这个文件举例，比如修改了一段文字描述，想恢复回原来的样子：

`git restore README.md`

执行上面命令即可，  
如果修改已经被 git add README.md 放入暂存队列，那就要 依次执行 如下两条命令：
```
git unstage README.md
git restore README.md
```
如果不配置别名的话，命令应该为：
```
git reset HEAD -- README.md
git checkout -- README.md
```

## 补充
`git checkout . `

git checkout . 意思就是把当前副本的修改恢复。 . 代表当前路径下所有的  
所以想要恢复所有修改的文件，也可以使用此命令，不过注意当前是哪个路径下，恢复错误就傻眼了

# 四 clean的用法

&emsp;&emsp;git clean命令用来从你的工作目录中删除所有没有tracked过的文件  
&emsp;&emsp;git clean经常和git reset --hard一起结合使用.   
&emsp;&emsp;reset只影响被track过的文件, 所以需要clean来删除没有track过的文件. 结合使用这两个命令能让你的工作目录完全回到一个指定的<commit>的状态

1. git clean -n  
   > 是一次clean的演习, 告诉你哪些文件会被删除. 记住他不会真正的删除文件, 只是一个提醒
1. git clean -f  
   > 删除当前目录下所有没有track过的文件. 他不会删除.gitignore文件里面指定的文件夹和文件, 不管这些文件有没有被track过
1. git clean -f <path>  
   > 删除指定路径下的没有被track过的文件
1. git clean -df  
   > 删除当前目录下没有被track过的文件和文件夹
1. git clean -xf  
   > 删除当前目录下所有没有track过的文件. 不管他是否是.git ignore文件里面指定的文件夹和文件


  

