## 配置

* 查看配置：`git config --list`
* 用户名：`git config --global user.name "Song Kun"`
* 邮箱：`git config --global user.email songkun.fp@gmail.com`

## 代理

```
// 配置代理
git config --global https.proxy http://127.0.0.1:1080
git config --global https.proxy https://127.0.0.1:1080

// 取消代理
git config --global --unset http.proxy
git config --global --unset https.proxy
```

## 撤销修改

若存在 a b 两个文件，都已经被修改，现在要撤销对 a 的修改。

### 未 `add`

若 a 还没有被 `add` 到索引区，则使用 `git checkout a` 即可撤销对 a 的修改。

### 已 `add`，未 `commit`

若 a 已经被 `add` 到索引区，但未使用 `commit` 提交，则需要两步处理：

#### git reset

`git reset HEAD a` 会将 a 从索引区移除，但修改会保留在工作区，即回到未 `add` 的状态。

#### git checkout

`git checkout a` 撤销工作区中对 a 的修改。

### 已经 `commit`

若已经 `commit`，则撤销也需要两步处理：

#### git reset

先回退 *当前提交* 到工作区：`git reset HEAD^`。

#### git checkout

撤销工作区中对 a 的修改：`git checkout a`。

## git reset

若本地修改还未 `push` 到远端仓库，则可以使用 `git reset`。

```
git reset git reset [--soft | --mixed | --hard]
```

* `--hard` 恢复到最近一次提交

## git commit --amend

`git commit --amend` 使用当前暂存区快照进行提交，有两个使用场景：

### 修改上次 commit 的说明

要求暂存区为空，此时运行 `git commit --amend` 可以重新编辑上次的提交说明。

### 上次 commit 时忘记添加部分文件

此时先将忘记添加的文件 `add` 进暂存区，然后使用 `git commit --amend` 提交，例如：

```
$ git commit -m 'initial commit'
$ git add forgotten_file
$ git commit --amend
```

在 `initial commit` 后，发现有 forgotten_file 文件忘记提交，此时先执行 `add`，然后执行 `git commit --amend`，这三条命令最终仅产生一次提交，第二次提交修正了第一次提交的内容。

## git stash

有时需在在多个分支间切换，但不需要提交当前的变更时使用。

### 储藏当前工作区

```
git stash
```

将当前工作区的中间状态，储存到“未完结变更”堆栈中，可以随时重新应用。

### 查看储藏

```
git stash list
```

结果如下：

```
stash@{0}: WIP on master: 049d078 added the index file
stash@{1}: WIP on master: c264051 Revert "added file_size"
stash@{2}: WIP on master: 21d80a5 added number to log
```

### 应用最近一次储藏

```
git stash pop
```

栈中可以存放多次储藏，`pop` 将弹出最近的一个。

`pop` 功能与 `apply` 类似，但是 `apply` 应用储藏后不会弹出储藏，而 `pop` 则会应用 + 弹出。

### 应用指定储藏

首先用 `git stash list` 查看堆栈中的内容：

```
stash@{0}: WIP on master: 049d078 added the index file
stash@{1}: WIP on master: c264051 Revert "added file_size"
stash@{2}: WIP on master: 21d80a5 added number to log
```

如果要应用最近一次储藏，则执行：

```
git stash apply
```

若要应用指定储藏，则执行：

```
git stash apply stash@{2}
```

注意：`apply` 仅应用储藏，应用之后储藏的内容依然在堆栈上，要移除它，使用 `git stash drop stash@{2}`。

### 清空

```
git stash clear
```

储藏的内容将被全部弹出、应用，不会丢失。

## git commit --amend

修改最近一次提交记录。

## git fetch

#### 拉取数据

`git fetch [remote-name]` 会将远程仓库有，但本地没有的所有数据拉取到本地，包含所有远程仓库的分支。注意 `fetch` 不会自动合并，需要手动合并。

#### 拉取远端分支

```
git checkout [remote-name]/[branch-name] -b [new_branch_name]
```
可以指定远端仓库、远端仓库的特定分支。

## git pull

>不要用git pull，用git fetch和git merge代替它。

#### 推送数据

```
git push [remote-name] [branch-name]
```

例如，将本地的 master 分支推动到 origin 远程库中，可以使用 `git push origin master`。


若在推送之前，有人已经向远程仓库推送了数据，则需要先拉取远程库的新增数据到本地，完成合并，之后才能推送成功。

若本地代码比个人远程仓库更新，则使用 `git status` 会有如下提示：

```
On branch master
Your branch is ahead of 'origin/master' by 123 commits.
  (use "git push" to publish your local commits)
```

此时，执行 `git push origin master` 即可。

## git checkout

## git branch

Git 中分支创建、切换非常轻量级，几乎可以瞬间完成，Git 鼓励频繁使用、合并分支。

#### 查看本地分支

```
git branch
```

#### 查看远程分支

```
git branch -r
```

## git remote

```
git fetch [remote-name]
```

拉取远程仓库有，而本地仓库没有的所有数据，`fetch` 只是将数据拉取到本地，并不会自动合并。

#### 查看

`git remote` 可以查看已存在的远程仓库，加参数 `-v` （`-v` 是 `--verbose` 的缩写）可以看到每个仓库的地址。

其中 `origin` 远程仓库比较特殊，Git 默认使用该名字标识所克隆的原始仓库。

#### 重命名

```
git remote rename oldName newName
```

#### 添加

添加远程仓库时，需要指定一个短名字，用于引用该仓库：`git remote add [shortname] [url]`。

#### 删除

```
git remote rm [remote-name]
```

#### 查看远程库的详细信息

```
git remote show [remote-name]
```

## 标签

可以对某一时间点的版本打标签。

#### 查看所有标签

```
git tag
```

* 标签按字母顺序排序
* 搜索模式：`git tag -l 'v1.4.2.*'` 只列出 `v1.4.2` 开头的标签
  