Git 经常使用的一些命令

### 强制使用远程分支
```
git pull --force origin [branch_name]
```

### Git stash —— 不提交改动，将改动暂存本地改动

#### 1. 保存本地改动到暂存区

```
git stash push -k
```

git stash 常用的参数对比

git stash：
- 暂存所有未提交的改动，包括工作区和暂存区的改动。
- 恢复时，工作区和暂存区都会恢复到暂存时的状态。

git stash push -k（或 git stash push --keep-index）：
- 暂存工作区的未暂存改动，但保留暂存区的改动不变。
- 恢复时，只恢复工作区的改动，暂存区保持原样。
- 使用 -k 选项可以更灵活地处理本地改动，特别是当你想保留暂存区的一部分改动时。


#### 2. 切换分支

```
git checkout branch_name
```

#### 3. 应用暂存改动

```
git stash apply
```
