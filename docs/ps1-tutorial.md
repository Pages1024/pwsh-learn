# PowerShell (`.ps1`) 全栈入门、深度语法与实战演练手册

这是一份面向动手写代码的 PowerShell (`.ps1`) 完整指南。重点在于把抽象的语法规则转化为可拼装、可修改的模块，帮助你从“看懂别人写的脚本”走到“独立挤出自己的代码”。

---

## 一、从零搭起你的 `.ps1` 工作流

### 1. 两个终端，怎么分清？

在 Windows 里，你经常会看到两种黑色窗口：

- **CMD（命令提示符）**：对应 `.bat` / `.cmd` 脚本。处理传统命令行工具很顺手，但在处理复杂字符串、数组、彩色输出和中文编码时容易踩坑。
- **PowerShell**：对应 `.ps1` 脚本。面向对象、支持变量类型、数组、哈希表、条件分支、函数和精确延迟，写交互脚本和动画效果比 `.bat` 稳得多。

### 2. 如何写、存、跑一个 `.ps1`？

1. **新建文件**：创建 `hello.ps1`。
2. **保存编码**：含中文或特殊符号时，优先保存为 **UTF-8（带 BOM）** 或 **UTF-8**。
3. **运行方式**：
   - 在 PowerShell 终端中切到对应目录，输入 `\.hello.ps1`（注意前面的 `\.\\`）。
   - 如果提示“无法加载文件……因为在此系统上禁止运行脚本”，可以用临时绕过策略运行，或者配一个同名的启动器 `.bat`：

```bat
@echo off
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "%~dp0hello.ps1"
```

---

## 二、核心语法逐层拆解

### 1. 变量、数据类型与自动变量

PowerShell 的变量以 `$` 开头，**变量名不区分大小写**（`$count` 和 `$Count` 指向同一个变量）。

```powershell
# 基础赋值（无需提前声明类型，但可以加类型约束）
$greeting = "Hello December"
[int]$delayMs = 350
[bool]$showBanner = $true

# 常用自动变量与环境变量
$scriptDir = $PSScriptRoot          # 当前 .ps1 脚本所在的文件夹路径
$currentDir = $PWD.Path             # 当前终端所在的工作目录
$userName = $env:USERNAME           # 读取环境变量（env: 前缀）

# 安全拼接路径（比手动拼反斜杠更稳妥）
$logPath = Join-Path -Path $scriptDir -ChildPath "output.log"
```

**动手思考**：

- 如果把脚本移动到别的文件夹，`$PSScriptRoot` 和 `$PWD.Path` 哪个更适合用来定位脚本旁边的配置文件？为什么？

---

### 2. 字符串规则：双引号、单引号与 Here-String

写脚本时，90% 的莫名报错或乱码都和引号、转义有关。记住这三条铁律：

1. **双引号 `"..."`**：会解析里面的 `$变量` 和反引号转义序列。
   - `` `n ``：换行
   - `` `r ``：回车（常用于同行刷新动画）
   - `` `t ``：制表符（Tab）
   - `` `" ``：在双引号内输出双引号
   - `` `` ``：输出一个字面反引号
2. **单引号 `'...'`**：纯字面量。里面的 `$变量` 和反引号都不会被替换或转义。若想在单引号里写单引号，用两个单引号 `''`。
3. **多行文本块（Here-String）**：
   - `@" ... "@`：多行文本，支持变量插值与转义。结束标记 `"@` 必须顶格写在行首。
   - `@' ... '@`：多行纯字面量，适合放整段带引号、符号、换行或正则的文本。结束标记 `'@` 同样必须顶格写在行首。

```powershell
$month = "December"
$year = 2026

# 1. 双引号：解析变量与换行
Write-Host "Welcome to $month $year!`nNext line here." -ForegroundColor Cyan

# 2. 单引号：原样保留，不解析 $month
Write-Host 'Literal text: $month $year and single quote: ''ok''' -ForegroundColor Gray

# 3. 多行纯文本块（适合大段文案或 ASCII 艺术字）
$banner = @'
==========================================
   ____  _____ ____ _____ __  __ ____
  |  _ \| ____/ ___| ____|  \/  | __ )
  | | | |  _|| |   |  _| | |\/| |  _ \
  | |_| | |__| |___| |___| |  | | |_) |
  |____/|_____|_____|_|  |_|____/
==========================================
'@

Write-Host $banner -ForegroundColor Yellow
```

---

### 3. 集合结构：数组 `@(...)` 与哈希表 `@{ ... }`

做逐行动画、配置菜单、多条祝福语轮播时，数组和哈希表是最顺手的容器。

```powershell
# 数组：有序列表，索引从 0 开始
$quotes = @(
    "十一月正式下线，十二月闪亮登场！",
    "愿冬日暖阳照进你的窗，也照亮你心里的光。",
    "愿所有烦心事年底清零，小确幸如期而至。"
)

Write-Host "第一条: $($quotes[0])"
Write-Host "最后一条: $($quotes[-1])"   # -1 表示最后一个元素

# 哈希表：键值对（Key = Value）
$timeline = @(
    @{ Text = "[BOOT] 正在初始化好运模块..."; Color = "DarkCyan"; Delay = 300 },
    @{ Text = "[OK]   好运模块加载完成！"; Color = "Green";    Delay = 400 },
    @{ Text = "[WISH] 祝你岁末平安、喜乐、顺遂！"; Color = "Magenta";  Delay = 450 }
)

foreach ($step in $timeline) {
    Write-Host ("  " + $step.Text) -ForegroundColor $step.Color
    Start-Sleep -Milliseconds $step.Delay
}
```

> **小提示**：在双引号字符串里访问数组元素或哈希表属性时，用 `$(...)` 包起来最安全，例如 `"内容: $($step.Text)"`。

---

### 4. 条件判断与比较运算符

PowerShell 的比较运算符**以短横线 `-` 开头**，不要写成 `==` 或 `=`。

| 类别 | 运算符 | 含义 | 示例 |
| --- | --- | --- | --- |
| 相等/不等 | `-eq` / `-ne` | 等于 / 不等于 | `$mode -eq "fast"` |
| 大小比较 | `-gt` / `-ge` | 大于 / 大于等于 | `$score -ge 60` |
| 大小比较 | `-lt` / `-le` | 小于 / 小于等于 | `$i -lt 5` |
| 通配符 | `-like` / `-notlike` | 支持 `*`、`?` 通配符 | `$file -like "*.ps1"` |
| 正则匹配 | `-match` / `-notmatch` | 正则表达式匹配 | `$inputText -match "^\d+$"` |
| 逻辑组合 | `-and` / `-or` / `-not` | 且 / 或 / 非 | `($x -gt 0) -and ($x -lt 10)` |

```powershell
$mood = "tired"
$energy = 35

if (($energy -lt 50) -and ($mood -eq "tired")) {
    Write-Host "检测到电量偏低，建议先喝杯热水再继续写代码！" -ForegroundColor Yellow
} elseif ($energy -ge 80) {
    Write-Host "状态拉满，适合一口气拿下新功能！" -ForegroundColor Green
} else {
    Write-Host "稳步推进，每次只改一小步。" -ForegroundColor Cyan
}
```

---

### 5. 循环结构：`foreach`、`for`、`while`

- **`foreach ($item in $collection)`**：遍历集合里的每一项，最常用。
- **`for ($i = 0; $i -lt $n; $i++)`**：按数字索引循环，适合进度条或倒计时。
- **`while ($condition)`**：条件满足时持续循环，适合轮询或交互菜单。

```powershell
# 用 for 做简单倒计时
for ($sec = 3; $sec -ge 1; $sec--) {
    Write-Host "即将开始... $sec" -ForegroundColor DarkYellow
    Start-Sleep -Seconds 1
}
```

---

### 6. 函数、参数与返回值

把重复的动画或打印逻辑封装成函数，后面写新脚本就能直接复用。

```powershell
function Write-TypeLine {
    param(
        [Parameter(Mandatory = $true)]
        [string]$Message,

        [string]$Color = "White",

        [int]$CharDelayMs = 35,

        [int]$AfterLineMs = 200
    )

    Write-Host -NoNewline "  > " -ForegroundColor DarkGray
    foreach ($ch in $Message.ToCharArray()) {
        Write-Host -NoNewline $ch -ForegroundColor $Color
        Start-Sleep -Milliseconds $CharDelayMs
    }
    Write-Host ""
    Start-Sleep -Milliseconds $AfterLineMs
}

Write-TypeLine -Message "逐字打印效果开始测试！" -Color "Cyan" -CharDelayMs 30 -AfterLineMs 300
Write-TypeLine -Message "每一行都可以指定不同颜色和速度。" -Color "Green" -CharDelayMs 25 -AfterLineMs 300
```

---

### 7. 文件读写、错误处理与交互等待

写实用脚本时，加上 `try / catch` 可以避免报错时一闪而过；结束前加上按键等待，双击运行时能看清最后一行输出。

```powershell
$saveFile = Join-Path $PSScriptRoot "wish_log.txt"

try {
    $record = "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] 祝福脚本已运行。"
    Add-Content -Path $saveFile -Value $record -Encoding UTF8
} catch {
    Write-Host "写入日志失败: $($_.Exception.Message)" -ForegroundColor Red
}

Write-Host "`n  按任意键退出..." -ForegroundColor DarkGray
$null = $Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")
```

---

## 三、完整实战案例：可复用的“节日问候脚本骨架”

你可以把下面这段当作自己的模板，改改数组内容、颜色和延迟，就能做出各种节日或日常终端问候脚本：

```powershell
param(
    [string]$Title = "December 2026 Greeting",
    [int]$LineDelayMs = 380
)

$Host.UI.RawUI.WindowTitle = $Title
Clear-Host

$header = @(
    "",
    "  ================================================",
    "       ★   $Title   ★",
    "  ================================================",
    ""
)

$body = @(
    @{ Text = "十二月的第一天，好运正在排队签收。"; Color = "Cyan" },
    @{ Text = "愿冬日暖阳照进你的窗，也照亮你心里的光。"; Color = "Green" },
    @{ Text = "愿所有烦心事年底清零，小确幸如期而至。"; Color = "Yellow" },
    @{ Text = "天冷记得添衣，愿你岁末平安、喜乐、顺遂！"; Color = "Magenta" }
)

$tags = "  [水逆退散]    [锦鲤附体]    [好运 MAX]"

foreach ($h in $header) {
    Write-Host $h -ForegroundColor DarkCyan
    Start-Sleep -Milliseconds 120
}

foreach ($item in $body) {
    Write-Host ("   > " + $item.Text) -ForegroundColor $item.Color
    Start-Sleep -Milliseconds $LineDelayMs
}

Write-Host ""
Start-Sleep -Milliseconds 250
Write-Host $tags -ForegroundColor Green

Write-Host "`n  按任意键退出..." -ForegroundColor DarkGray
$null = $Host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")
```

---

## 四、自主编码练习（从模仿到自己挤出代码）

试着不看参考答案，按下面 4 个阶梯自己写一遍 `.ps1`：

1. **第 1 步（变量与输出）**：写一个脚本，定义 `$city`、`$weather` 和 `$temp` 三个变量，用双引号拼出一句完整的问候并输出。
2. **第 2 步（数组 + `foreach` + 延迟）**：准备 4 条你自己的晚安或早安句子放进数组，用 `foreach` 逐行打印，每行间隔 `400` 毫秒。
3. **第 3 步（哈希表 + 条件分支）**：给每条句子加上 `Color` 和 `MinScore`，根据 `$myScore` 筛选出符合条件的句子再输出。
4. **第 4 步（封装函数 + 打包启动器）**：把逐行输出抽成一个 `Show-Lines` 函数，再写一个配套的 `start.bat` 双击启动它。

---

**下一步怎么练？** 你可以先挑第 1 步或第 2 步，把你敲出来的 `.ps1` 代码贴过来，我帮你检查语法、优化细节，并继续推进后面的练习。
