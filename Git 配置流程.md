# Git 配置流程

## 1. 安装 Git

从 https://git-scm.com/downloads/win 下载并安装。

## 2. 配置用户信息

```bash
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub邮箱"
```

## 3. 初始化本地仓库

```bash
cd "E:\EHANG\亿航智能\20260407-CATIA Companion"
git init
```

## 4. 添加 .gitignore（排除非必要文件）

创建 `.gitignore` 文件：

```
*.exe
*.dll
*.lic
*.ttf
```

## 5. 添加文件并提交

```bash
git add .
git commit -m "Initial commit"
```

## 6. 连接远程 GitHub 仓库

```bash
git remote add origin https://github.com/你的用户名/你的仓库名.git
git branch -M main
git push -u origin main
```

## 常见操作

| 操作 | 命令 |
|---|---|
| 查看分支 | `git branch` |
| 创建分支 | `git branch 分支名` |
| 切换分支 | `git checkout 分支名` |
| 推送到远程 | `git push origin 分支名` |
| 拉取更新 | `git pull` |
