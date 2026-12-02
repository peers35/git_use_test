# 学习 git

## git 安装与账号

### git 安装
powershell 中执行
```
winget install --id Git.Git -e --source winget
```

### git 账号配置
```
git config --global user.name "peers35"  
git config --global user.email "pmm0001@qq.com"
```
查看配置
```
git config --list
```

## 远程 git
```
git init
git add .
git commit -m "commit description"
git branch -M main
// 在网页端创建一个新的仓库 repo_name
git remote add origin https://github.com/peers35/repo_name.git
git push -u origin main
```

## git 基础命令

```
# 查看 commit 日志
git log
# 查看最近 6 次 commit 日志
git log --oneline 6
# commit
git add . # . 表示所有文件 或者指定文件或目录
git commit -m "commit description"
# 查看状态
git status
# 查看新增、修改、删除的文件
git diff
```

```
# 查看分支
git branch -a
# 切换分支
git switch branch_name
# 创建分支，基于当前分支
git branch branch_name 
# 删除分支
git branch -d branch_name
```

```
#回退到上一个 commit
git reset --hard HEAD~1
# 回退到指定 commit
git reset --hard commit_id
```


