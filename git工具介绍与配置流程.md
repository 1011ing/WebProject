# Git 工具介绍与完整配置指南

---

## 一、Git 是什么

Git 是一个**分布式版本控制系统**，用于追踪代码变更、协作开发、版本回退。

简单理解：它像一个带时间旅行功能的存档系统，每次提交（commit）就是一个存档节点，可以随时切换、对比、合并。

**核心概念：**

| 概念                            | 解释                                       |
| ------------------------------- | ------------------------------------------ |
| **仓库（Repository）**          | 一个项目文件夹，Git 管理的所有数据都在里面 |
| **工作区（Working Directory）** | 你正在编辑代码的地方                       |
| **暂存区（Staging Area）**      | 准备提交的文件列表                         |
| **提交（Commit）**              | 一个快照节点，类似存档                     |
| **分支（Branch）**              | 独立的开发线，互不影响                     |
| **合并（Merge）**               | 把不同分支的内容合并到一起                 |

---

## 二、完整 Git 配置（含 Gitee 仓库）

### 第一步：安装 Git

去 https://git-scm.com/download/win 下载，安装全程默认即可。

### 第二步：配置身份信息

```bash
# 你的名字（提交记录里显示）
git config --global user.name "你的名字"

# 你的邮箱
git config --global user.email "your@email.com"
```

### 第三步：生成 SSH 密钥（连接 Gitee/GitHub）

```bash
# 一路回车，不需要设置密码
ssh-keygen -t ed25519 -C "your@email.com"
```

密钥文件位于：
- 公钥：`~/.ssh/id_ed25519.pub`
- 私钥：`~/.ssh/id_ed25519`

### 第四步：查看公钥

```bash
cat ~/.ssh/id_ed25519.pub
```

复制输出的内容。

### 第五步：在 Gitee 添加公钥

1. 登录 https://gitee.com
2. 点击右上角头像 → **设置**
3. 左侧菜单找到 **SSH公钥**
4. 把刚才复制的公钥粘贴进去，标题随意，确认添加

### 第六步：测试连接

```bash
ssh -T git@gitee.com
```

看到 `Hi xxx! You've successfully authenticated` 即成功。

### 第七步：初始化项目并推送到 Gitee

```bash
# 进入你的项目目录
cd /path/to/your-project

# 初始化 Git 仓库
git init

# 添加所有文件到暂存区
git add .

# 第一次提交
git commit -m "first commit: 项目初始化"

# 添加 Gitee 远程仓库地址（替换为你的）
git remote add origin git@gitee.com:你的用户名/仓库名.git

# 推送到 Gitee
git push -u origin master
```

---

## 三、Git 常用命令速查

### 日常操作

```bash
git status              # 查看当前状态
git add 文件名           # 添加单个文件到暂存区
git add .               # 添加所有变更
git commit -m "描述"     # 提交
git push                # 推送到远程
git pull                # 拉取远程更新
git log                 # 查看提交历史
git log --oneline       # 简化的提交历史
```

### 分支操作

```bash
git branch              # 查看本地分支
git branch -a           # 查看所有分支（含远程）
git checkout 分支名      # 切换分支
git checkout -b 新分支名  # 创建并切换新分支
git merge 分支名         # 合并分支到当前分支
git branch -d 分支名     # 删除分支
```

### 撤销与回退

```bash
git checkout -- 文件名   # 丢弃工作区改动（未 add）
git reset HEAD 文件名    # 取消暂存（已 add 未 commit）
git reset --soft HEAD~1  # 撤回上次提交，保留改动
git reset --hard HEAD~1  # 彻底撤回上次提交
```

---

## 四、Gitee 快速创建仓库

1. 登录 https://gitee.com
2. 点击右上角 **+** → **新建仓库**
3. 填写仓库名称，选择开源/私有
4. **不要勾选** "使用 README 初始化仓库"（避免冲突）
5. 创建后会看到 SSH 地址，格式如下：

```
git@gitee.com:用户名/仓库名.git
```

---

## 五、中文乱码问题解决

如果项目里有中文文件名，可能出现乱码，在 Git Bash 执行：

```bash
git config --global core.quotepath false
git config --global gui.encoding utf-8
git config --global i18n.commit.encoding utf-8
git config --global i18n.logoutputencoding utf-8
```

---

## 六、Git 配置别名（可选，提升效率）

```bash
# 简化常用命令
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
```

---

## 七、完整 .gitignore 示例

在项目根目录创建 `.gitignore` 文件，避免提交不必要的文件：

```
# 操作系统
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
*.iml

# 依赖
node_modules/
__pycache__/
*.pyc

# 构建产物
dist/
build/
*.exe

# 日志
*.log

# 环境变量
.env
```

---

