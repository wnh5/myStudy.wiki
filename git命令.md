# git fetch
从git服务器上获取所有分支元数据到本地
# git checkout 分支名
从git服务器上获取分支代码
# git pull
当前分支代码拉取到本地
# git config --global core.autocrlf false
停止自动换行替换(linux下\n,windows下\r\n),避免在不同环境下因为换行符的不同而提交代码
# git revert
代码恢复到上次提交时的状态

# 编写.gitignore文件后，发现没有起作用，此时需要清理一下cache
#.idea文件夹,-r 表示删除cache文件夹

git rm -r --cache .idea

git commit -m '(gitignore commit and remove .idea)'
