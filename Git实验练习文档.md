# Git 实验练习文档

这份文档使用当前真实仓库完成练习。命令默认在 PowerShell 中运行，仓库路径为：

```text
D:\Desktop\ailearn\Practice\git_exp
```

每个实验都包括目标、操作、预期现象和收尾方式。不要一次粘贴全部命令；逐条执行并观察结果，学习效果最好。

## 实验前检查

进入仓库：

```powershell
cd "D:\Desktop\ailearn\Practice\git_exp"
git status
git remote -v
git log --oneline --graph --all --decorate
```

你需要始终能回答三个问题：

1. 当前位于哪个分支？  main
2. 修改位于工作区、暂存区还是版本库？   工作区
3. 下一条命令会改变文件、提交历史，还是分支指针？   

---

## 实验一：观察工作区、暂存区和版本库

### 目标

理解 Git 最核心的三层结构，以及 `status`、`diff`、`add`、`commit` 的关系。

### 操作

打开 `demo/tasks.md`，在末尾增加：

```text
- [ ] 完成第一次实验提交
```

查看未暂存修改：

```powershell
git status -s
git diff
git diff --cached
```

预期现象：`git status -s` 显示 ` M demo/tasks.md`；`git diff` 有内容；`git diff --cached` 没有内容。

放入暂存区：

```powershell
git add demo/tasks.md
git status -s
git diff
git diff --cached
```

预期现象：状态变为 `M  demo/tasks.md`；普通 `diff` 变空；`diff --cached` 显示修改。

提交：

```powershell
git commit -m "docs(tasks): 添加第一次实验任务"
git status
git log --oneline -3
```

预期现象：工作区干净，历史中增加一条提交。

---

## 实验二：一个文件同时具有已暂存和未暂存修改

### 目标

理解 `git add` 保存的是执行命令那一刻的文件快照，而不是持续跟踪后续修改。

### 操作

在 `demo/profile.txt` 末尾增加：

```text
已掌握：git status
```

暂存它：

```powershell
git add demo/profile.txt
```

然后再向同一文件末尾增加：

```text
正在学习：git diff
```

检查三种差异：

```powershell
git status -s
git diff
git diff --cached
git diff HEAD
```

预期现象：状态是 `MM demo/profile.txt`。第一列表示暂存区相对 `HEAD` 有修改，第二列表示工作区相对暂存区也有修改。

提交全部内容：

```powershell
git add demo/profile.txt
git commit -m "docs(profile): 更新 Git 学习进度"
```

---

## 实验三：撤销未提交修改

### 目标

区分 `restore` 恢复工作区和取消暂存的两种用法。

### 放弃工作区修改

随意修改 `demo/config.example`，然后执行：

```powershell
git diff demo/config.example
git restore demo/config.example
git status -s
```

预期现象：修改消失，文件恢复为暂存区中的版本。

### 取消暂存但保留修改

再次修改该文件：

```powershell
git add demo/config.example
git status -s
git restore --staged demo/config.example
git status -s
git diff demo/config.example
```

预期现象：修改仍在文件中，但从暂存区退回工作区。

最后可以选择提交，或用下面的命令放弃：

```powershell
git restore demo/config.example
```

---

## 实验四：创建分支开发功能

### 目标

在不影响 `main` 的情况下开发新内容，并比较分支差异。

### 操作

确保工作区干净：

```powershell
git status
git switch -c feature/task-priority
```

把 `demo/tasks.md` 中的任务改成类似下面的形式：

```text
- [高] [ ] 学会查看仓库状态
- [中] [ ] 理解工作区和暂存区
```

提交功能：

```powershell
git add demo/tasks.md
git commit -m "feat(tasks): 添加任务优先级"
git log --oneline --graph --all --decorate
```

切换回主分支观察文件变化：

```powershell
git switch main
Get-Content demo/tasks.md
git diff main..feature/task-priority
git switch feature/task-priority
Get-Content demo/tasks.md
```

预期现象：同一路径下的文件会随分支切换呈现不同内容。

---

## 实验五：合并分支并推送到真实远端

### 目标

将功能分支合并到 `main`，理解本地分支和远端跟踪分支。

### 操作

```powershell
git switch main
git merge --no-ff feature/task-priority -m "merge: 合并任务优先级功能"
git log --oneline --graph --all --decorate
git push origin main
```

可选：把功能分支也推送到 GitHub：

```powershell
git push -u origin feature/task-priority
```

查看跟踪关系：

```powershell
git branch -vv
git remote show origin
```

`--no-ff` 会保留合并节点，使分支开发过程在历史图中可见。

---

## 实验六：真实制造并解决合并冲突

### 目标

理解冲突产生原因，并掌握解决流程。

### 创建第一种修改

```powershell
git switch main
git switch -c experiment/light-theme
```

把 `demo/config.example` 第一行改为：

```text
theme=light-blue
```

然后提交：

```powershell
git add demo/config.example
git commit -m "style(config): 使用浅蓝主题"
```

### 创建冲突修改

```powershell
git switch main
git switch -c experiment/dark-theme
```

把同一行改为：

```text
theme=dark
```

提交后合并第一条分支：

```powershell
git add demo/config.example
git commit -m "style(config): 使用深色主题"
git merge experiment/light-theme
```

预期现象：Git 报告内容冲突。查看冲突：

```powershell
git status
Get-Content demo/config.example
```

文件中会出现 `<<<<<<<`、`=======`、`>>>>>>>`。手动决定最终主题并删除这些标记，然后：

```powershell
git add demo/config.example
git commit -m "merge: 解决主题配置冲突"
```

如果不想解决，可以在提交前运行：

```powershell
git merge --abort
```

---

## 实验七：stash 临时保存工作

### 目标

在修改尚不适合提交时安全切换任务。

修改 `demo/tasks.md`，但不要提交：

```powershell
git status -s
git stash push -m "尚未完成的任务修改"
git status
git stash list
git stash show -p
git stash pop
```

预期现象：`stash` 后工作区恢复干净；`pop` 后修改重新出现。

若要同时储藏未跟踪文件，使用：

```powershell
git stash -u
```

---

## 实验八：reset 与 revert

### 目标

理解“移动历史”与“新增反向提交”的区别。

### reset：只在未共享的实验分支使用

```powershell
git switch -c experiment/reset main
Add-Content demo/tasks.md "- [ ] 临时 reset 实验"
git add demo/tasks.md
git commit -m "test: 创建 reset 实验提交"
git reset --soft HEAD~1
git status -s
git reset HEAD
git status -s
git restore demo/tasks.md
```

观察：`--soft` 后修改仍在暂存区；默认 `reset` 后修改在工作区。

### revert：适合已经推送的提交

```powershell
Add-Content demo/tasks.md "- [ ] 临时 revert 实验"
git add demo/tasks.md
git commit -m "test: 创建 revert 实验提交"
git revert HEAD
git log --oneline -3
```

观察：原提交没有消失，Git 新增了一条反向提交，因此共享历史保持完整。

---

## 实验九：标签与版本发布

### 目标

给稳定提交一个容易识别的版本名称。

```powershell
git switch main
git tag -a v1.0.0 -m "完成 Git 基础实验"
git tag
git show v1.0.0
git push origin v1.0.0
```

标签通常用于发布版本，不会像分支一样随新提交移动。

---

## 实验十：fetch、pull 与远端差异

### 目标

理解下载远端信息和合并远端修改是两个动作。

先在 GitHub 网页上编辑 `README.md` 并提交，然后在本地运行：

```powershell
git fetch origin
git log HEAD..origin/main --oneline
git diff main..origin/main
```

此时本地 `main` 还没有改变。确认远端内容后再执行：

```powershell
git pull --ff-only
```

`fetch` 只更新远端跟踪引用；`pull` 会下载并整合。`--ff-only` 在存在分叉时拒绝自动制造合并提交，便于初学阶段保持历史清晰。

---

## 实验十一：cherry-pick 选择单个提交

```powershell
git switch main
git switch -c experiment/tip
Set-Content demo/tip.txt "提交应当小而完整，并说明修改原因。"
git add demo/tip.txt
git commit -m "docs: 添加提交小贴士"
git log -1 --oneline
```

复制刚才的提交哈希，然后：

```powershell
git switch main
git cherry-pick <提交哈希>
```

观察：只复制指定提交的内容，不需要合并整个分支。

---

## 实验十二：使用 reflog 找回提交

只在实验分支执行：

```powershell
git switch -c experiment/reflog main
Set-Content demo/lost.txt "请通过 reflog 找回我"
git add demo/lost.txt
git commit -m "test: 创建待找回提交"
git reset --hard HEAD~1
git reflog -5
```

找到 `test: 创建待找回提交` 的哈希后：

```powershell
git reset --hard <找到的哈希>
```

`reflog` 记录本地引用移动历史，是误操作后的重要恢复工具。

---

## 日常命令速查

```powershell
# 当前状态
git status -s

# 未暂存和已暂存差异
git diff
git diff --cached

# 全部分支历史图
git log --oneline --graph --all --decorate

# 本地与远端分支关系
git branch -vv
git remote -v

# 最近的引用操作
git reflog -10
```

## 安全原则

- 修改前后多运行 `git status` 和 `git diff`。
- `git clean` 先用 `git clean -n` 预览。
- `reset --hard` 只在确定可以丢弃修改时使用。
- 已经推送并与他人共享的提交，优先使用 `git revert`。
- 不要提交私钥、密码、访问令牌或真实 `.env` 文件。
- 私钥 `C:\Users\11604\.ssh\id_ed25519` 永远不能上传；公钥 `.pub` 才可以添加到 GitHub。

