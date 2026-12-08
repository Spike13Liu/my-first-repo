# Git 常用命令速查

## 每天的进货流程

| 步骤 | 命令 | 干什么 |
|---|---|---|
| 1 | `git status` | 看门口有哪些货、哪些已上架 |
| 2 | `git add .` | 把所有变动上架（也可 `git add 具体文件`） |
| 3 | `git commit -m "说明"` | 打包入库，说明写清楚改了什么 |
| 4 | `git push` | 发到 GitHub |

## 查看与回退

```powershell
git log --oneline          # 看所有入库记录
git diff                   # 看还没上架的改动细节
git diff --staged          # 看已上架、还没打包的改动
git restore 文件名          # 丢弃工作区改动，回到上次入库的样子
git restore --staged 文件名 # 把货从货架上拿下来（不删文件）
```

## 分支

```powershell
git switch -c 新分支名      # 开一条新流水线
git switch main            # 回到主流水线
git merge 分支名            # 把分支合进当前分支
```

## 从别人的仓库拉货

```powershell
git clone 仓库地址          # 整个仓库搬一份到本地
git pull                   # 把云端新货拉下来
```

## 不要做的事

- 不要在没 `commit` 的情况下关掉电脑，改动还在但没入库
- 不要手动改 `.git` 文件夹里的东西
- 不要把密码、密钥提交上去（用 `.gitignore` 挡住）
