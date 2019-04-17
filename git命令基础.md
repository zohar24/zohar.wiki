# git恢复被修改的文件
恢复到最后一次提交的改动：

`git checkout -- + 需要恢复的文件名`

但是，需要注意的是，如果该文件已经 add 到暂存队列中，下面的命令就不灵了  
需要先让这个文件取消暂存：

`git reset HEAD -- + 需要取消暂存的文件名`

然后再使用第一条命令

如果感觉命令多了记不住，那就为git配置两个别名，比如：

`git config --global alias.unstage 'reset HEAD --'`
`git config --global alias.restore 'checkout --'`


我们拿 README.md 这个文件举例，比如修改了一段文字描述，想恢复回原来的样子：

`git restore README.md`

执行上面命令即可，  
如果修改已经被 git add README.md 放入暂存队列，那就要 依次执行 如下两条命令：

`git unstage README.md`
`git restore README.md`


如果不配置别名的话，命令应该为：

`git reset HEAD -- README.md`
`git checkout -- README.md`


## 补充
`git checkout . `

git checkout . 意思就是把当前副本的修改恢复。 . 代表当前路径下所有的  
所以想要恢复所有修改的文件，也可以使用此命令，不过注意当前是哪个路径下，恢复错误就傻眼了
