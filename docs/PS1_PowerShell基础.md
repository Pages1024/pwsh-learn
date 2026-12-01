# PS1（PowerShell 脚本编程）从入门到精通完全教程（零基础小白超详细版）

> **适合人群**：零基础想用 `.ps1` 脚本实现 Windows 自动化运维、批量文件处理、系统监控和接口调用的学习者。
> **学习目标**：彻底突破执行策略限制，理解 PowerShell 独有的“对象管道”和“输出流”机制，掌握变量作用域、集合、强类型、流程控制、高级参数验证函数、文件/CSV/JSON/注册表/API 操作、异常处理及模块封装。

---

## 目录概览

- 第 1 章：认识 `.ps1` 脚本、编码坑与执行策略全解
- 第 2 章：核心哲学——对象管道、自查三件套与 6 大输出流
- 第 3 章：变量、作用域、数据结构与运算符全解
- 第 4 章：流程控制与管道数据处理神器
- 第 5 章：函数、返回值陷阱与专业级参数验证（CmdletBinding）
- 第 6 章：文件系统、CSV/JSON、注册表与网络 API 实战
- 第 7 章：错误处理、进度条调试、`.psm1` 模块与定时任务
- 第 8 章：三个开箱即用的综合实战 `.ps1` 脚本

---

## 第 1 章：认识 `.ps1` 脚本、编码坑与执行策略全解

### 1.1 什么是 `.ps1`？与 `.bat` 批处理有何区别？
- `.bat`（CMD 批处理）是上世纪 DOS 时代的产物，语法晦涩、字符串处理极弱、中文和特殊字符极易出错。
- `.ps1` 是 **PowerShell 脚本**的扩展名，背靠强大的 .NET 平台，既能敲系统命令，又能直接写面向对象编程逻辑、调 REST API、读写 JSON/CSV/XML，是 Windows 自动化的绝对王者。

### 1.2 执行策略（Execution Policy）全解
Windows 默认禁止双击或直接运行 `.ps1` 脚本，报错“在此系统上禁止运行脚本”。

| 策略名 | 含义说明 | 安全性与建议 |
| :--- | :--- | :--- |
| `Restricted` | 禁止运行任何 `.ps1` 脚本（Windows 客户端默认） | 最严格 |
| `AllSigned` | 所有脚本（含本地写的）必须有受信任数字签名 | 企业高安全环境 |
| `RemoteSigned` | **本地自己写的直接跑，网上下载的必须有签名** | **个人/开发者强烈推荐！** |
| `Bypass` | 不阻止、不警告，直接放行 | 适合在任务计划程序中传入参数使用 |

**一键解锁本地脚本（无需管理员权限）**：
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 1.3 运行 `.ps1` 的三种方式与编码大坑
> **编码大坑警告**：如果你使用 Windows 自带的旧版 **Windows PowerShell 5.1**（蓝色窗口），`.ps1` 文件如果包含中文，必须保存为 **`UTF-8 with BOM`**（带 BOM 的 UTF-8），否则中文会乱码甚至报语法错！如果使用新版 **PowerShell 7+ (`pwsh`)**，普通 `UTF-8` 即可。

```powershell
# 1. 运行当前目录下的脚本（必须加 .\）
.\my_script.ps1

# 2. 路径里带有空格时，必须用 &（调用运算符）+ 引号！
& "D:\My Scripts\backup.ps1"

# 3. 点源引入（Dot Sourcing）：加一个点和空格，把脚本里的函数/变量加载到当前终端会话中！
. .\my_tools.ps1
```

---

## 第 2 章：核心哲学——对象管道、自查三件套与输出流

### 2.1 一切皆对象（Object）
传统 Shell 传递的是“纯文本字符串”，而 PowerShell 管道 `|` 传递的是**活生生的 .NET 对象**。比如 `Get-Process` 传出的每一个进程对象都自带 `.Name`、`.Id`、`.CPU`、`.Kill()` 等属性和方法，不需要正则去“抠文字”。

### 2.2 自学三件套（忘记命令时的万能外挂）
PowerShell 命令（Cmdlet）严格采用 **`动词-名词`** 规范（可用 `Get-Verb` 查看所有官方动词，如 `Get`、`Set`、`New`、`Remove`、`Test`、`Invoke`）。

```powershell
# 1. 搜索命令
Get-Command *Service*
Get-Command -Verb Test

# 2. 查看详细帮助、参数说明与官方示例（-Examples 最实用！）
Get-Help Get-ChildItem -Examples
Get-Help Get-ChildItem -Full

# 3. 照妖镜：查看某条命令输出的对象到底有哪些属性（Property）和方法（Method）
Get-Date | Get-Member
```

### 2.3 小白最大盲区：PowerShell 的输出流（`Write-Output` vs `Write-Host`）
- **`Write-Output "内容"`**（或直接写 `"内容"`）：写入**标准成功输出流**，**会被管道 `|` 传给下一个命令，也会成为函数的返回值！**
- **`Write-Host "内容" -ForegroundColor Green`**：只往屏幕画彩色文字，**不进入管道，也不会被函数返回**！适合做界面提示信息。
- **`Write-Warning "警告"`**：黄色警告流。
- **`Write-Verbose "调试细节"`**：默认隐藏，只有运行脚本时加 `-Verbose` 才显示。
- **`Write-Error "非终止错误"`**：红色错误流。

---

## 第 3 章：变量、作用域、数据结构与运算符全解

### 3.1 变量、自动变量与作用域
所有变量以 `$` 开头，不区分大小写，可用 `[类型]` 强制约束类型（如 `[int]$port = 8080`）：

**必背内置自动变量**：

| 自动变量 | 含义 | 常见用途 |
| :--- | :--- | :--- |
| `$_` 或 `$PSItem` | 管道中当前正在流过的那一个对象 | `Where-Object { $_.Length -gt 1MB }` |
| `$PSScriptRoot` | **当前 `.ps1` 脚本所在的文件夹路径** | 拼装同目录下的配置文件路径（比写相对路径 `.` 更稳！） |
| `$PWD` / `$HOME` | 当前工作目录 / 用户主目录 | 路径定位 |
| `$?` | 上一条命令是否执行成功（`$true`/`$false`） | 快速判断成功与否 |
| `$LASTEXITCODE` | 上一个外部程序（如 `git`/`python`）的退出码 | `0` 通常表示成功 |
| `$Error` | 错误历史数组，`$Error[0]` 是最近一次报错 | 排查异常 |

**作用域修饰符**：默认变量只在当前脚本或函数内有效；若要在函数内修改外部变量，可用 `$script:变量名`（当前脚本级）或 `$global:变量名`（全局会话级）。

### 3.2 字符串与 Here-String 多行文本
- **单引号 `'...'`**：原样输出，不解析 `$变量`。
- **双引号 `"..."`**：解析 `$变量` 和反引号转义（`` `n `` 换行、`` `t `` 制表符、`` `$ `` 转义 `$` 本身）。
- **格式化运算符 `-f`**：`"{0} 今年 {1:D3} 岁" -f "小明", 8` -> `"小明 今年 008 岁"`。
- **多行文本（Here-String）**（注意 `@"` 和 `"@` 必须各自独占一行且顶格写）：
  ```powershell
  $jsonTemplate = @"
  {
      "user": "$env:USERNAME",
      "date": "$(Get-Date -Format 'yyyy-MM-dd')"
  }
  "@
  ```

### 3.3 数组、高性能集合、哈希表与自定义对象
> **数组 `+=` 性能陷阱**：PowerShell 的普通数组 `@()` 长度是固定的！在循环里写 `$arr += $item` 每次都会重建整个数组，数据上万条时会慢到怀疑人生！
> **正确高性能写法**：使用 .NET 的泛型列表 `[System.Collections.Generic.List[object]]::new()`，或者直接把 `foreach` 的输出赋值给变量！

```powershell
# 1. 高性能收集循环结果（最推荐！）
$results = foreach ($i in 1..1000) {
    [PSCustomObject]@{
        ID     = $i
        Square = $i * $i
    }
}

# 2. 有序哈希表（保持键的插入顺序）
$config = [ordered]@{
    Host = "127.0.0.1"
    Port = 8080
}
$config["Timeout"] = 30
```

### 3.4 运算符全表
| 运算符 | 含义 | 示例 |
| :--- | :--- | :--- |
| `-eq` / `-ne` | 等于 / 不等于（字符串默认**不区分大小写**） | `"abc" -eq "ABC"` -> `$true` |
| `-ceq` / `-cne` | 区分大小写的等于 / 不等于（加 `c` 前缀） | `"abc" -ceq "ABC"` -> `$false` |
| `-gt` / `-ge` / `-lt` / `-le` | 大于 / 大于等于 / 小于 / 小于等于 | `10MB -gt 500KB` |
| `-like` / `-notlike` | 通配符匹配（`*`、`?`） | `"test.ps1" -like "*.ps1"` |
| `-match` / `-notmatch` | 正则表达式匹配（匹配结果自动存入 `$Matches`） | `"ID:42" -match "(\d+)"` |
| `-in` / `-notin` | 左边元素是否在右边数组里 | `"a" -in @("a", "b")` |
| `-contains` | 左边数组是否包含右边元素 | `@("a", "b") -contains "a"` |
| `-and` / `-or` / `-not` (或 `!`) | 逻辑与 / 或 / 非 | `($a -gt 0) -and ($b -lt 10)` |

---

## 第 4 章：流程控制与管道数据处理神器

### 4.1 强大的 `switch` 语句
PowerShell 的 `switch` 不仅支持数字，还能用 `-Wildcard`（通配符）和 `-Regex`（正则）：

```powershell
$file = "report_2026.pdf"
switch -Wildcard ($file) {
    "*.pdf"  { Write-Host "这是 PDF 文档"; break }
    "*.xlsx" { Write-Host "这是 Excel 表格"; break }
    default  { Write-Host "其他类型文件" }
}
```

### 4.2 `foreach` 语句 vs `ForEach-Object` 管道命令
- **`foreach ($item in $list) { ... }`**：先把 `$list` 全部放进内存再遍历，**速度极快**，且支持 `break` 和 `continue`。
- **`$list | ForEach-Object { ... }`**：流式处理，来一个处理一个，省内存，**注意：在 `ForEach-Object` 脚本块里写 `continue` 会直接跳出整个脚本，跳过单次要用 `return`！**

### 4.3 管道统计与筛选五剑客
```powershell
# 1. Where-Object (简写 ?)：条件筛选
Get-Service | Where-Object { $_.Status -eq "Running" -and $_.StartType -eq "Automatic" }

# 2. Select-Object (简写 select)：选列、去重、取前 N 条、计算新列
Get-ChildItem -File | Select-Object -First 5 Name, @{Name="KB"; Expression={[math]::Round($_.Length/1KB, 1)}}

# 3. Sort-Object (简写 sort)：排序
Get-Process | Sort-Object WorkingSet64 -Descending

# 4. Group-Object (简写 group)：按扩展名分组统计文件数量！
Get-ChildItem -File | Group-Object Extension -NoElement | Sort-Object Count -Descending

# 5. Measure-Object (简写 measure)：求和、求平均值、最大值
Get-ChildItem -File | Measure-Object -Property Length -Sum -Average -Maximum
```

> **常见大坑**：`Format-Table` (`ft`) 和 `Format-List` (`fl`) 只是用来“美化屏幕显示”的！一旦用了 `Format-*`，对象就变成了排版文本，**绝对不能再往后接 `Export-Csv` 或 `Where-Object`**！

---

## 第 5 章：函数、返回值陷阱与专业级参数验证

### 5.1 震惊小白的“返回值陷阱”！
在 Python/C++/Java 里，只有 `return` 后面的值才叫返回值。
**但在 PowerShell 函数里，函数内部任何没有被接收的标准输出（比如不小心写了一句 `New-Item ...` 或 `"调试信息"`），都会被一起打包当成返回值吐出来！**

```powershell
function Get-BadSum($a, $b) {
    "正在计算..."       # 惨了！这行字符串也会混进返回值里！
    New-Item ".\tmp" -ItemType Directory -Force # 这个目录对象也会混进返回值！
    return ($a + $b)
}

# 正确做法：界面提示用 Write-Host，不需要输出的对象末尾加 | Out-Null 或 [void](...)
function Get-GoodSum($a, $b) {
    Write-Host "正在计算..." -ForegroundColor DarkGray
    $null = New-Item ".\tmp" -ItemType Directory -Force
    return ($a + $b)
}
```

### 5.2 专业高级函数模板（`[CmdletBinding()]` + 参数验证 + 管道支持）
```powershell
function Backup-UserFile {
    <#
    .SYNOPSIS
        将指定文件备份到备份目录。
    .EXAMPLE
        Backup-UserFile -Path ".\data.txt" -BackupDir ".\bak" -Verbose
    #>
    [CmdletBinding(SupportsShouldProcess = $true)]
    param (
        [Parameter(Mandatory = $true, ValueFromPipeline = $true, ValueFromPipelineByPropertyName = $true)]
        [Alias("FullName")]
        [ValidateScript({ Test-Path $_ })]
        [string]$Path,

        [Parameter()]
        [ValidateNotNullOrEmpty()]
        [string]$BackupDir = "$PSScriptRoot\backup"
    )

    begin {
        # 管道开始前只执行一次（适合做初始化）
        if (-not (Test-Path $BackupDir)) {
            $null = New-Item -Path $BackupDir -ItemType Directory
        }
    }
    process {
        # 管道每流过来一个对象就执行一次
        $item = Get-Item $Path
        $dest = Join-Path $BackupDir "$($item.BaseName)_$(Get-Date -Format 'yyyyMMdd')$($item.Extension)"
        if ($PSCmdlet.ShouldProcess($item.FullName, "复制到 $dest")) {
            Copy-Item -Path $item.FullName -Destination $dest -Force
            Write-Verbose "已备份：$dest"
        }
    }
    end {
        Write-Host "所有备份任务处理完毕！" -ForegroundColor Green
    }
}
```

---

## 第 6 章：文件系统、CSV/JSON、注册表与网络 API 实战

### 6.1 路径与文件操作
```powershell
# 安全拼接路径（自动处理斜杠）
$cfgPath = Join-Path $PSScriptRoot "config\app.json"

# 一次性读取整个文件为单个字符串（比逐行数组更快）
$rawText = Get-Content -Path $cfgPath -Raw -Encoding UTF8
```

### 6.2 JSON 与 CSV 的坑与最佳实践
```powershell
# 1. JSON 序列化深度大坑！
# ConvertTo-Json 默认只转换 2 层嵌套！超过 2 层的对象会被转成字符串！务必手动加 -Depth 10！
$obj = @{ user = @{ profile = @{ tags = @("ps1", "pwsh") } } }
$json = $obj | ConvertTo-Json -Depth 10
$parsed = $json | ConvertFrom-Json

# 2. CSV 导出（务必加 -NoTypeInformation 去掉第一行多余的类型头，PowerShell 7 已默认去掉）
Get-Process | Select-Object -First 5 Name, Id | Export-Csv "proc.csv" -NoTypeInformation -Encoding UTF8
```

### 6.3 操作注册表（PowerShell 把注册表当成磁盘驱动器！）
```powershell
# 查看当前用户环境变量注册表项
Get-ItemProperty -Path "HKCU:\Environment"
```

### 6.4 调用 HTTP REST API
```powershell
$headers = @{ "User-Agent" = "PowerShell-Client" }
$body = @{ title = "测试标题"; count = 1 } | ConvertTo-Json

# GET 请求（自动解析返回的 JSON 为对象）
$repo = Invoke-RestMethod -Uri "https://api.github.com/repos/PowerShell/PowerShell" -Headers $headers
Write-Host "Star 数：$($repo.stargazers_count)"

# POST 请求示例
# $res = Invoke-RestMethod -Uri "https://httpbin.org/post" -Method Post -Body $body -ContentType "application/json"
```

---

## 第 7 章：错误处理、进度条、模块与定时任务

### 7.1 彻底搞懂 `try / catch` 与 `-ErrorAction Stop`
PowerShell 默认很多报错（如找不到文件）属于**非终止性错误**，直接跳过而不进 `catch`！**想让 `try/catch` 稳定捕获，必须在命令后加 `-ErrorAction Stop`**（或在脚本开头设置 `$ErrorActionPreference = "Stop"`）。

```powershell
try {
    $content = Get-Content -Path "C:\不存在的文件.txt" -ErrorAction Stop
}
catch [System.IO.FileNotFoundException] {
    Write-Warning "精确捕获：文件不存在！"
}
catch {
    Write-Warning "捕获其他错误：$($_.Exception.Message)"
}
finally {
    Write-Host "无论成功失败都会执行的收尾逻辑。"
}
```

### 7.2 进度条 `Write-Progress`
处理几千个文件时给用户一个专业进度条：

```powershell
$total = 50
for ($i = 1; $i -le $total; $i++) {
    Write-Progress -Activity "正在批量处理" -Status "进度 $i / $total" -PercentComplete (($i / $total) * 100)
    Start-Sleep -Milliseconds 30
}
Write-Progress -Activity "正在批量处理" -Completed
```

### 7.3 创建模块（`.psm1`）与定时任务
把一组通用函数保存为 `MyUtils.psm1`（注意：末尾可用 `Export-ModuleMember -Function Get-*, Set-*` 控制暴露哪些函数），使用时 `Import-Module "$PSScriptRoot\MyUtils.psm1" -Force`。

**Windows 任务计划程序静默运行 `.ps1` 配置参数**：
- 程序：`powershell.exe`（或 `pwsh.exe`）
- 参数：`-NoProfile -NonInteractive -WindowStyle Hidden -ExecutionPolicy Bypass -File "D:\Scripts\daily_job.ps1"`

---

## 第 8 章：三个开箱即用的综合实战 `.ps1` 脚本

### 实战 1：支持演习模式（`-WhatIf`）的自动清理与归档脚本
```powershell
[CmdletBinding(SupportsShouldProcess = $true)]
param (
    [string]$LogDir = ".\logs",
    [int]$Days = 7
)

if (-not (Test-Path $LogDir)) { Write-Warning "目录不存在：$LogDir"; exit 1 }

$cutoff = (Get-Date).AddDays(-$Days)
$oldLogs = Get-ChildItem -Path $LogDir -Filter "*.log" -File | Where-Object { $_.LastWriteTime -lt $cutoff }

if ($oldLogs.Count -eq 0) {
    Write-Host "没有超过 $Days 天的旧日志。" -ForegroundColor Yellow
    exit 0
}

$zipPath = Join-Path $LogDir ("Logs_" + (Get-Date -Format "yyyyMMdd_HHmmss") + ".zip")
if ($PSCmdlet.ShouldProcess("$($oldLogs.Count) 个旧日志", "压缩归档到 $zipPath 并删除原文件")) {
    $oldLogs | Compress-Archive -DestinationPath $zipPath -Force
    $oldLogs | Remove-Item -Force
    Write-Host "归档完成：$zipPath" -ForegroundColor Green
}
```

### 实战 2：系统健康检查与大文件扫描报告
```powershell
Write-Host "=== 系统健康检查报告 ($(Get-Date -Format 'yyyy-MM-dd HH:mm')) ===" -ForegroundColor Cyan

# 1. 磁盘空间检查（低于 15% 标红报警）
Get-PSDrive -PSProvider FileSystem | Where-Object { $_.Used -ne $null } | ForEach-Object {
    $total = $_.Used + $_.Free
    if ($total -gt 0) {
        $freePct = [math]::Round(($_.Free / $total) * 100, 1)
        $color = if ($freePct -lt 15) { "Red" } else { "Green" }
        Write-Host ("盘符 {0}: 剩余 {1} GB ({2}%)" -f $_.Name, [math]::Round($_.Free/1GB, 2), $freePct) -ForegroundColor $color
    }
}

# 2. 内存占用 Top 5 进程
Write-Host "`n--- 内存占用 Top 5 进程 ---" -ForegroundColor Cyan
Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 5 `
    Name, Id, @{Name="MemoryMB"; Expression={[math]::Round($_.WorkingSet64/1MB, 1)}} | Format-Table -AutoSize
```
