# Pwsh（PowerShell 7+）、Git 与 Python 常用命令从入门到精通教程

> **适合人群**：零基础想学会现代终端操作、Git 版本控制、Python 命令行及三者高效联动的初学者。
> **学习目标**：熟练驾驭跨平台终端 `pwsh`（PowerShell 7+）的现代语法与效率插件；从原理到实战彻底掌握 Git 单人开发、分支协作、冲突解决与“后悔药”大全；熟记 Python 全套高频 CLI、`pip` 与虚拟环境命令。

---

## 目录概览

- 第 1 章：认识 Pwsh（PowerShell 7+）与现代化终端配置
- 第 2 章：Pwsh 高效日常命令、现代语法与环境变量管理
- 第 3 章：Git 核心原理（四区模型）与零基础首次配置
- 第 4 章：Git 单人开发全流程高频命令与 `.gitignore` 规范
- 第 5 章：Git 分支、Merge vs Rebase、团队协作与冲突解决
- 第 6 章：Git 后悔药大全（Restore / Reset / Revert / Reflog / Bisect）
- 第 7 章：Python 常用命令行（CLI）、`pip` 与虚拟环境大全
- 第 8 章：三剑客联动实战——在 Pwsh 中自动化管理 Git + Python 项目

---

## 第 1 章：认识 Pwsh（PowerShell 7+）与现代化终端配置

### 1.1 `pwsh` 与旧版 `powershell.exe` 全面对比

| 对比维度 | Windows PowerShell 5.1 (`powershell.exe`) | PowerShell 7+ (`pwsh`) |
| :--- | :--- | :--- |
| 跨平台支持 | 仅限 Windows | **Windows / macOS / Linux 全平台通用** |
| 默认文本编码 | GBK/ANSI（中文脚本极易乱码） | **全面默认 UTF-8**，天然支持中文 |
| 性能与底层 | 基于老旧 .NET Framework（已停止新特性） | 基于现代 .NET，启动更快、性能更强 |
| 现代操作符 | 不支持 `&&`、`||`、`?:`、`??` | **原生支持**，写命令行链式操作极爽 |
| 智能预测补全 | 较弱 | 内置 PSReadLine 历史预测（灰字提示，按 `→` 补全） |

### 1.2 安装 `pwsh` 与 Windows Terminal
- **Windows**：打开任意终端运行：`winget install --id Microsoft.PowerShell --source winget`
- **macOS**：`brew install powershell/tap/powershell`
- **Linux (Ubuntu)**：`sudo snap install powershell --classic`

**验证**：输入 `pwsh --version`，看到 `PowerShell 7.x.x` 即安装成功。
强烈建议配合微软商店免费的 **Windows Terminal**（将默认配置文件设为 PowerShell 7），支持多标签页、分屏与字体美化。

### 1.3 `$PROFILE` 配置文件与 PSReadLine 效率神器
每次启动 `pwsh` 时，都会自动执行 `$PROFILE` 脚本。你可以把常用缩写和智能补全放进去：

```powershell
# 1. 创建（如不存在）并用 VS Code 打开配置文件
if (-not (Test-Path $PROFILE)) { New-Item -Path $PROFILE -ItemType File -Force }
code $PROFILE
```

推荐写入 `$PROFILE` 的实用配置：

```powershell
# 开启历史命令预测（输入命令前几个字母，按右方向键 → 直接补全整条历史命令！）
Set-PSReadLineOption -PredictionSource History
# 按上下方向键时，只搜索以当前已输入字符开头的历史命令
Set-PSReadLineKeyHandler -Key UpArrow -Function HistorySearchBackward
Set-PSReadLineKeyHandler -Key DownArrow -Function HistorySearchForward

# 常用 Git / Python 快捷函数与别名
Set-Alias -Name py -Value python
function gs { git status }
function ga { git add . }
function gl { git log --oneline --graph -n 15 }
```

---

## 第 2 章：Pwsh 高效日常命令、现代语法与环境变量管理

### 2.1 跨平台日常文件与文本操作速查表

| 完整命令 | 常用别名 | 作用与实用参数 |
| :--- | :--- | :--- |
| `Get-Location` | `pwd` | 查看当前所在路径 |
| `Set-Location` | `cd` | 切换目录（`cd -` 返回上一次所在的目录！`cd ~` 回主目录） |
| `Get-ChildItem` | `ls` / `dir` | 列出文件（`-Force` 显示隐藏文件，`-Recurse` 递归子目录） |
| `New-Item -ItemType File` | `ni` | 快速创建空文件（如 `ni .gitignore`） |
| `New-Item -ItemType Directory` | `mkdir` | 创建文件夹 |
| `Copy-Item` | `cp` | 复制（复制整个文件夹加 `-Recurse`） |
| `Move-Item` | `mv` | 移动或重命名 |
| `Remove-Item` | `rm` | 删除（删非空文件夹加 `-Recurse -Force`） |
| `Get-Content` | `cat` | 查看文件（`-Tail 30 -Wait` 像 Linux `tail -f` 一样实时追踪日志！） |
| `Select-String` | `sls` | **PowerShell 版 `grep`**：在文件里搜索关键词，如 `sls -Path *.py -Pattern "TODO"` |

### 2.2 PowerShell 7+ 专属现代命令行语法
1. **命令链 `&&`（前成功才执行后）与 `||`（前失败才执行后）**：
   ```powershell
   # 激活虚拟环境并安装依赖，成功后再跑测试
   pip install -r requirements.txt && pytest
   # 拉取失败时给出提示
   git pull || Write-Warning "拉取代码失败，请检查网络或冲突！"
   ```
2. **三元运算符 `?:` 与空值合并 `??` / `??=`**：
   ```powershell
   $envName = $env:APP_ENV ?? "development"   # 若环境变量为空则使用默认值
   $msg = ($LASTEXITCODE -eq 0) ? "成功" : "失败"
   ```
3. **快速查看/管理环境变量 `$env:`**：
   ```powershell
   $env:PATH -split [IO.Path]::PathSeparator   # 按行清晰打印所有 PATH 路径（跨平台兼容写法！）
   $env:HTTPS_PROXY = "http://127.0.0.1:7890"   # 临时设置当前终端代理
   Remove-Item Env:HTTPS_PROXY                  # 清除该临时环境变量
   ```
4. **并行处理 `-Parallel`**：
   ```powershell
   @("repo1", "repo2", "repo3") | ForEach-Object -Parallel {
       Write-Host "正在处理 $_ ..."
   } -ThrottleLimit 3
   ```

---

## 第 3 章：Git 核心原理（四区模型）与零基础首次配置

### 3.1 为什么用 Git？彻底看懂“四个区域”
Git 是全球最主流的分布式版本控制系统，核心就是给代码拍“历史快照”：
1. **工作区（Working Directory）**：电脑上肉眼可见的项目文件夹，平时写代码的地方。
2. **暂存区（Staging Area / Index）**：准备提交的“待打包快递箱”。用 `git add` 把改好的文件放进来。
3. **本地仓库（Local Repository）**：用 `git commit` 把快递箱封存，生成永久不可篡改的历史版本号（一串 40 位哈希值，如 `a1b2c3d`）。
4. **远程仓库（Remote Repository）**：托管在 GitHub、Gitee 或 GitLab 上的云端仓库，用 `git push` 同步。

> **指针概念**：`HEAD` 是当前你正在查看的“游标指针”，通常指向你当前所在的分支名称，分支又指向最新一次 `commit`。

### 3.2 安装 Git 与首次全局配置
安装 Git 后，在 `pwsh` 中运行以下配置（**`user.name` 和 `user.email` 必须配置**）：

```bash
git --version
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"

# 推荐必配项：
git config --global init.defaultBranch main   # 默认主分支命名为 main
git config --global core.quotepath false      # 解决 git status 中文文件名显示成八进制乱码的问题
git config --global core.autocrlf input       # 跨平台换行符建议（Windows 协作常见坑，Mac/Linux 用 input，纯 Windows 可用 true）

# 查看当前所有配置
git config --list
```

### 3.3 配置 SSH 密钥（免输入账号密码推送 GitHub/Gitee）
1. 在 `pwsh` 生成现代高安全性 Ed25519 密钥（一路回车即可）：
   ```powershell
   ssh-keygen -t ed25519 -C "你的邮箱@example.com"
   ```
2. 查看并复制公钥内容：
   ```powershell
   cat ~/.ssh/id_ed25519.pub
   ```
3. 登录 GitHub/Gitee -> Settings -> SSH Keys -> 粘贴保存。
4. 测试连接：`ssh -T git@github.com`，看到 `successfully authenticated` 即配置成功！

---

## 第 4 章：Git 单人开发全流程高频命令与 `.gitignore`

### 4.1 初始化与克隆
```bash
git init                              # 在当前目录新建本地 Git 仓库
git clone <仓库URL>                   # 下载远程仓库到本地
git clone --depth 1 <仓库URL>         # 浅克隆：只下载最近 1 次提交，克隆超大仓库极快！
```

### 4.2 日常提交与查看差异
```bash
git status                            # 查看详细状态
git status -s                         # 极简状态（M=修改，A=新增，??=未追踪）

git diff                              # 对比【工作区】和【暂存区】的差异
git diff --staged                     # 对比【暂存区】和【本地仓库最新提交】的差异

git add 文件名                        # 添加单个文件到暂存区
git add .                             # 添加当前目录及子目录所有改动
git add -p                            # 交互式逐块添加（只提交你想提交的那几行，高手最爱！）

git commit -m "feat: 新增登录模块"     # 提交暂存区到本地仓库
git commit -am "fix: 修复拼写错误"     # 跳过 add 直接提交【已被追踪过】的修改（对新文件无效！）
```

**推荐的 Commit 规范（Conventional Commits）**：
- `feat:` 新功能 | `fix:` 修 Bug | `docs:` 文档 | `refactor:` 重构 | `chore:` 杂项/配置更新。

### 4.3 查看历史与 `.gitignore` 排错
```bash
git log --oneline --graph --all       # 一行一条、带分支图查看所有历史
git show <版本号>                     # 查看某一次提交具体改了哪些代码
```

**常见大坑：把文件写进 `.gitignore` 了，为什么 `git status` 里还能看到它？**
因为 `.gitignore` **只对“从未被 Git 追踪过的新文件”生效**！如果以前不小心 `commit` 过它（如 `.env` 或 `.venv`），必须先从暂存区移除追踪（不删本地文件）：

```bash
git rm --cached 文件名                # 如果是文件夹则加 -r：git rm -r --cached .venv
git commit -m "chore: 停止追踪忽略文件"
```

---

## 第 5 章：Git 分支、Merge vs Rebase、团队协作与冲突解决

### 5.1 分支管理命令
```bash
git branch                            # 列出本地分支（-a 查看含远程的所有分支）
git switch -c feat-pay                # 创建并切换到新分支（Git 2.23+ 现代推荐命令，替代 checkout -b）
git switch main                       # 切回 main 分支
git branch -d feat-pay                # 删除已合并的分支（强制删除未合并分支用 -D）
```

### 5.2 `git merge` vs `git rebase`（核心区别）
- **`git merge feat-pay`**：在 `main` 上把 `feat-pay` 合并进来。如果 `main` 没新提交，会触发快进（Fast-forward）；否则生成一个新合并节点。**优点**：真实保留历史时间线；加 `--no-ff` 可强制保留分支合并记录。
- **`git rebase main`**：在 `feat-pay` 分支上执行，把你的提交“摘下来”，放到最新 `main` 的顶端重新接上去，使提交历史变成一条干净的直线！
  > **黄金铁律**：**永远不要对已经 `push` 到公共分支（如 `main`）的提交执行 `rebase`**，否则会改写历史导致同事代码全部冲突！

### 5.3 远程协作与 `git fetch` vs `git pull`
- `git fetch`：只把远程仓库的最新状态下载到本地的远程跟踪分支（如 `origin/main`），**不改动你的工作区**，最安全，适合先 `git diff main origin/main` 看完再决定怎么合并。
- `git pull`：等价于 `git fetch` + `git merge`（加上 `--rebase` 参数则变成 fetch + rebase，保持历史整洁）。
- `git push -u origin 分支名`：首次推送新分支并建立追踪关系。
- **打版本标签**：`git tag -a v1.0.0 -m "正式发布1.0"`，推送标签：`git push origin --tags`。

### 5.4 解决合并冲突与 `git stash`
**冲突解决**：当合并提示 `CONFLICT`，打开文件找到 `<<<<<<< HEAD`、`=======`、`>>>>>>> 分支名`，保留需要的代码并删掉这三行标记，然后 `git add .` -> `git commit`。
**临时暂存工作现场**：
```bash
git stash push -m "登录页面写到一半"   # 暂存当前未提交改动并附带备注
git stash list                        # 查看暂存列表
git stash pop                         # 恢复最近一次暂存并从列表删除（apply 则保留记录）
```

---

## 第 6 章：Git 后悔药大全（撤销、回退与救命神器）

### 6.1 `git reset` 三种模式深度对比（面试与实战必懂）
执行 `git reset <目标版本号>` 时，有三个参数决定影响范围：

| 模式 | 移动 `HEAD` 指针 | 重置暂存区 | 清空工作区代码 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| `--soft` | ✓ | ✗ | ✗ | 想合并最近几次零碎 commit，保留所有改动重新提交 |
| `--mixed`（默认） | ✓ | ✓ | ✗ | 撤销 commit 并退回未 `git add` 状态，代码都在 |
| `--hard` | ✓ | ✓ | ✓（**危险！**） | 彻底放弃本地所有改动，强行回到某历史状态 |

### 6.2 全场景后悔药速查表
```bash
# 1. 改乱了本地文件，还没 git add，想放弃修改：
git restore app.py

# 2. 已经 git add 了，想撤出暂存区（保留代码改动）：
git restore --staged app.py

# 3. 刚 commit 完，发现漏了一个文件或提交信息写错了：
git add 漏掉的文件
git commit --amend -m "正确的提交信息"

# 4. 代码已经 push 到团队远程仓库了，想安全撤销某次提交（不改写历史）：
git revert <要撤销的版本号>

# 5. 精准把另一个分支的某一次提交“摘抄”到当前分支：
git cherry-pick <版本号>

# 6. 终极救命稻草：误删分支或 --hard 丢了代码，查看所有操作历史找回版本号！
git reflog
git reset --hard <误操作前的版本号>
```

---

## 第 7 章：Python 常用命令行（CLI）、`pip` 与虚拟环境大全

### 7.1 `python` 常用运行与内置工具命令
```powershell
python --version                        # 查看版本（Windows 多版本可用 py -3.12 / py -0 查看所有版本）
python app.py                           # 运行脚本
python -i app.py                        # 运行后进入交互环境，直接检查全局变量状态
python -c "import sys; print(sys.path)" # 直接执行单行 Python 代码
python -u app.py                        # 关闭输出缓冲（实时打印日志，写后台服务/Docker必加）

# 内置百宝箱模块（python -m）：
python -m http.server 8000              # 当前目录秒变网页/文件下载服务器
python -m json.tool ugly.json           # 格式化美化 JSON 文件
python -m unittest discover             # 自动运行所有单元测试
python -m pdb app.py                    # 启动内置命令行断点调试器
python -m timeit "'-'.join(str(n) for n in range(100))" # 测试一小段代码的精确耗时
```

### 7.2 `pip` 全套命令与镜像源配置
```powershell
python -m pip list                      # 列出已安装的库
python -m pip list --outdated           # 查看哪些库有更新
python -m pip show pandas               # 查看库的安装路径、版本、依赖
python -m pip install -U pip            # 升级 pip 自身
python -m pip install requests==2.32.3  # 安装指定版本
python -m pip freeze > requirements.txt # 导出精确依赖列表
python -m pip install -r requirements.txt # 根据清单安装所有依赖
python -m pip cache purge               # 清理 pip 下载缓存释放磁盘空间

# 永久设置清华大学国内镜像源（下载速度起飞）：
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

### 7.3 虚拟环境与现代 Python 工具链对比
- **`venv`（官方内置）**：
  ```powershell
  python -m venv .venv
  .\.venv\Scripts\Activate.ps1          # Pwsh 激活（macOS/Linux: source .venv/bin/activate）
  deactivate                            # 退出
  ```
- **`uv`（新一代 Rust 编写的极速工具，比 pip 快几十倍）**：`uv venv`、`uv pip install requests`。
- **`pytest`（主流测试框架）**：`pytest -v`（运行测试并打印详细结果）。

---

## 第 8 章：三剑客联动实战——在 Pwsh 中自动化管理项目

### 实战 1：一键初始化“Git + Python 虚拟环境”项目脚本
把下面这段函数放进你的 Pwsh `$PROFILE` 里，以后只需敲一句 `New-PyProject my-bot` 就能自动建好规范项目！

```powershell
function New-PyProject {
    param (
        [Parameter(Mandatory = $true)]
        [string]$ProjectName
    )

    mkdir $ProjectName && cd $ProjectName
    git init

    # 生成标准 Python .gitignore
    @"
.venv/
__pycache__/
*.py[cod]
.env
.pytest_cache/
"@ | Out-File -FilePath .gitignore -Encoding UTF8

    # 创建虚拟环境并生成初始入口文件
    python -m venv .venv
    @"
def main():
    print("Hello from $ProjectName!")

if __name__ == "__main__":
    main()
"@ | Out-File -FilePath main.py -Encoding UTF8

    # 激活虚拟环境并完成首次 Git 提交
    .\.venv\Scripts\Activate.ps1
    git add .
    git commit -m "chore: 初始化项目 $ProjectName"
    Write-Host "`n项目 $ProjectName 初始化完成，虚拟环境已激活！" -ForegroundColor Green
}
```

### 实战 2：日常拉取团队最新代码并自动同步依赖
```powershell
git pull && (Test-Path requirements.txt) && pip install -r requirements.txt && python main.py
```
这一行 `&&` 链式命令会在拉取代码成功后，自动同步新依赖并启动程序，真正做到高效、零失误！
