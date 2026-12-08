# 我的第一个 Git 仓库

这个文件夹由 DeepSeek Harness 帮你初始化成了一个 Git 仓库。

## 常用命令（在 `default-workspace` 目录下打开终端）

```powershell
git status              # 看当前有哪些改动
git add .               # 把改动加入暂存区
git commit -m "说明"     # 提交一次快照
git log --oneline       # 看提交历史
git diff                # 看具体改了什么
```

## 这个仓库的说明

- 主分支名：`main`
- 第一次提交已经由我完成，作者信息是占位的，请按下面改成你自己的：

```powershell
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

## 下一步可以做什么

1. 在你自己的 GitHub 账号上新建一个空仓库，然后：

   ```powershell
   git remote add origin <仓库地址>
   git push -u origin main
   ```

2. 或者把已有的项目克隆下来：

   ```powershell
   git clone <仓库地址>
   ```
