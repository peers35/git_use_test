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

git init
git add .
git commit -m "commit description"
git branch -M main
// 在网页端创建一个新的仓库 repo_name
git remote add origin https://github.com/peers35/repo_name.git
git push -u origin main

## git 基础命令

