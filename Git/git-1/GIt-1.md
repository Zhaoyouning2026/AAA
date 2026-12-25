## 查看git版本

> git --version

## git config --global（只需要设置一次）

- 全局配置git用户名、邮箱，提交记录会携带该信息：
  - git config --global user.name "张三"
  - git config --global user.email "zhangsan@example.com"

## 初始化git仓库

> git init

- 在当前目录初始化git仓库，生成隐藏 `.git` 目录，git所有版本管理数据都存放在该目录。

## 查看git仓库状态

> git status

- 查看当前仓库文件状态：未跟踪文件、已修改文件、暂存文件等。

![view](./img/process.png)

## 添加文件到git仓库的暂存区

> git add 文件名
> git add .

- 将文件加入暂存区，等待提交。
- `.` 代表添加当前目录下所有改动文件。

## 提交文件到git仓库

> git commit -m "提交信息"

- 将暂存区内容提交到本地仓库，`-m` 后面填写本次修改说明。

## 查看提交历史

> git log

- 查看完整提交历史：提交ID、时间、作者、提交备注。

> git log --oneline

- 精简查看提交历史，只展示短ID和提交备注。

## git diff

> git diff

- 查看`工作区`与`暂存区`之间的代码差异。

# 回滚

### 1. 回滚工作区（文件还没 add）

> git restore 文件名
> git restore .

- 丢弃工作区改动，恢复到最近一次提交状态。

### 2. 撤销暂存（已经 add，还没 commit）

> git restore --staged 文件名
> git restore --staged .

- 将文件从暂存区撤回至工作区，改动保留，不再处于待提交状态。

### 硬回滚到上一次提交（⚠️危险，改动会丢失）

> git reset --hard HEAD~1

- 直接回退到上一个提交节点，工作区、暂存区全部同步回退。

## git reset 的三种回滚模式

![回滚三种模式](./img/comeback.png)

- `--soft`：仅移动HEAD指针，修改保留在暂存区
- `--mixed`（默认）：移动HEAD指针，修改放回工作区
- `--hard`：移动HEAD指针，清空暂存区与工作区改动

### 撤销已经提交的 commit（安全方式）

> git revert HEAD

- 不会删除原有提交记录，自动新建一条提交，抵消上一次提交的修改，适合多人协作公共分支。

# .gitignore

> 在项目根目录新建 `.gitignore` 文件

- 在文件内填写需要git忽略的文件/文件夹路径，一行一条，git不会追踪这些文件。
  示例：

```

node_modules/
dist/
*.log
.env

```

# 分支

> 开发规范：一个功能 / 一个bug修复，单独新建分支，开发完成再合并到主分支。

![分支](./img/part.png)
![分支1](./img/part1.png)

### 创建分支

> git branch 分支名

- 创建新分支，不会自动切换。

### 切换分支

> git switch 分支名

- 切换到指定分支。

### 查看所有分支

> git branch

- 列出本地全部分支，`*` 标记代表当前所在分支。

### 创建并切换分支

> git switch -c 分支名

- 创建新分支，并直接切换到该分支。

### 合并分支

> git merge 分支名

- 将目标分支合并到`当前所在分支`。
  > ✅ 提示：合并前先切换到要接收代码的分支（例如 master），再执行合并命令。

### 删除分支

> git branch -d 分支名

- 删除已经合并完成的分支；未合并分支需要强制删除：`git branch -D 分支名`

# 冲突解决

![冲突解决](./img/conflict.png)

```

冲突产生场景：
两个分支修改了同一个文件的同一处代码，合并时 git 无法自动判断保留哪一份代码，就会产生冲突。

解决思路：
手动打开冲突文件，梳理代码，保留需要的内容，删除冲突标记；
处理完成后重新 add、commit，生成一条新的合并提交。


```

> 手动解决步骤：
>
> 1. 打开文件，删除 `<<<<<<< HEAD`、`=======`、`>>>>>>> 分支名` 这类冲突标记
> 2. 保存文件
> 3. git add .
> 4. git commit -m "解决合并冲突"

```

冲突合并本身就是一次新 commit；
如果不需要这次合并，可以放弃合并，回到合并前状态。

```

## 分支变基（地基移动）｜适合本地整理提交记录

![地基移动](./img/base.png)

```

场景：功能分支开发过程中，主分支有新的提交。
使用 rebase，可以把当前分支的提交 “接到主分支最新提交后面”，提交记录更整洁。
⚠️ 重要：不要在多人共用的公共分支上使用 rebase！

```

> 变基操作流程

- git switch 功能分支
- git rebase master
- 出现冲突：修改冲突文件
- git add .
- git rebase --continue
  - 告诉 git：冲突处理完毕，继续完成变基

> 变基完成后合并到主分支

- git switch master
- git merge 功能分支

# stash 暂存现场（半成品临时存放）

> 作用：把当前工作区+暂存区的改动临时保存，清空工作区，方便临时切分支改bug，不用提交半成品。

```

使用场景：
功能分支开发一半，主分支出现紧急 bug 需要修复。
流程：

1. 在当前分支执行 git stash，保存半成品代码
2. git switch master，新建 bug 修复分支，修改 bug、add、commit、合并回 master
3. 切回原来的功能分支
4. git stash pop，取出之前暂存的代码继续开发

```

> 常用stash命令
> git stash # 保存当前改动
> git stash list # 查看所有暂存记录
> git stash pop # 取出最近一条暂存记录（取出后这条记录删除）

# worktree 多工作树

![worktree](./img/worktree.png)

```

场景：代码写到一半需要改 bug，不想 stash 存放代码。
worktree 可以让同一个仓库，在多个文件夹同时打开不同分支，互不干扰。
多个目录共用一套 git 提交记录，各自工作区、暂存区相互独立。

```

### 新建worktree

> git worktree add -b 分支名 存放目录 基于哪个分支创建

### 解决中文路径转译

> git config --global core.quotePath false

### 查看worktree列表

> git worktree list

- 查看当前仓库所有worktree。

```

worktree 修改流程：

1. 在新目录中修改代码
2. git add . && git commit -m "xxx"
3. 切回主分支，执行 merge 合并分支

```

### 删除worktree

> git worktree remove 目录名

- worktree删除的只是额外的工作目录，提交记录还在仓库里，不会丢失代码。
