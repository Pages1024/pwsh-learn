# PowerShell 超详细命令手册

## Windows PowerShell 5.1 / PowerShell 7+ / 第三方开发工具

> 面向 Windows 10/11 和 Windows Terminal 用户。本文只以 PowerShell 为
> shell，不包含 CMD 命令表。内容分为 PowerShell 自身命令、Windows
> 管理模块，以及在 PowerShell 中调用的
> Git、Python、C/C++、CMake、Node.js、Java、SSH、curl、压缩工具等。
> 
> **关于"所有命令"**：PowerShell
> 命令会随版本、模块、系统组件和已安装软件变化；第三方工具也有版本差异。不存在一份固定且穷尽一切环境的清单。本文尽可能系统覆盖常见命令，并解释每个收录命令的用途和注意事项。

## 目录

1. PowerShell 概念与命令类型
2. 启动、退出与版本
3. 命令发现、帮助和别名
4. 目录、路径和文件系统
5. 文件读写、文本搜索和编码
6. 对象、属性、格式化和输出
7. 管道、筛选、排序和统计
8. 变量、数据类型和运算符
9. 条件、循环、函数和脚本结构
10. 进程、服务和计划任务
11. 系统、硬件和环境变量
12. 磁盘、分区和存储查询
13. 网络、DNS、端口和远程连接
14. 账户、权限和安全状态查询
15. 注册表、事件日志和故障排查
16. 软件包、模块和应用管理
17. 脚本运行、调试和自动化
18. Git 命令详解
19. Python 命令详解
20. C/C++ 编译工具命令
21. CMake、Ninja 和构建系统
22. Node.js、npm 和前端工具
23. Java、Maven 和 Gradle
24. SSH、SCP、curl 和网络开发工具
25. 压缩、校验和文件同步工具
26. 常见开发命令组合
27. 常见错误与排查
28. 安全使用规范
29. 附录：别名、特殊变量和学习顺序

------------------------------------------------------------------------

# 第 1 章：PowerShell 概念与命令类型

## 1.1 PowerShell 与 Windows Terminal 的区别

- **Windows Terminal**
  是终端窗口程序，负责标签页、分屏、外观和配置文件。
- **PowerShell** 是命令解释器和脚本语言，负责解析并执行 PowerShell
  命令。
- **Windows PowerShell 5.1** 是 Windows 自带的传统版本，程序通常叫
  `powershell.exe`。
- **PowerShell 7+** 是较新的跨平台版本，程序通常叫 `pwsh.exe`，可以与
  5.1 并存。
- **第三方命令**（如 `git`、`python`、`g++`）是独立程序。PowerShell
  可以启动它们，但它们不是 PowerShell Cmdlet。

## 1.2 PowerShell 命令类型

  ------------------------------------------------------------------------------------

  类型                    说明                                示例

  ----------------------- ----------------------------------- ------------------------

  Cmdlet                  PowerShell                          `Get-Process`
                          原生命令，通常采用"动词-名词"形式   

  函数                    用 PowerShell 代码封装的命令        自定义函数

  别名                    命令的短名称                        `ls`、`pwd`

  脚本                    `.ps1` 文件中的 PowerShell 代码     `.\backup.ps1`

  外部程序                独立的可执行程序                    `git`、`python`、`g++`

模块命令                由模块提供的 Cmdlet 或函数          `Get-NetAdapter`
------------------------------------------------------------------------------------

PowerShell 命令通常采用 `动词-名词` 格式：`Get-Process`
表示获取进程，`Set-Location` 表示设置当前位置，`New-Item`
表示新建项目，`Remove-Item` 表示移除项目，`Export-Csv` 表示导出 CSV。

# 第 2 章：启动、退出与版本

## 2.1 启动命令

  ---------------------------------------------------------------------------------------------------------------------

  命令                                         详细说明

  -------------------------------------------- ------------------------------------------------------------------------

  `pwsh`                                       启动 PowerShell 7+。前提是已安装并且 `pwsh.exe` 位于 PATH 中。

  `powershell`                                 启动 Windows PowerShell，Windows 10/11 通常自带 5.1。

  `pwsh -NoLogo`                               启动时不显示标志信息，让启动界面更简洁。

  `pwsh -NoProfile`                            启动时不加载用户配置文件。排查配置文件导致的启动异常时很有用。

  `pwsh -NoExit`                               执行启动参数后保持会话，不立即退出。

  `pwsh -Command "Get-Date"`                   启动 PowerShell 并执行指定命令。

  `pwsh -File ".\script.ps1"`                  启动 PowerShell 并执行指定脚本文件。

`powershell -ExecutionPolicy RemoteSigned`   为本次启动指定执行策略参数；不等于永久修改系统策略。仍应审查脚本来源。
---------------------------------------------------------------------------------------------------------------------

## 2.2 版本和运行环境

  --------------------------------------------------------------------------------

  命令                                      详细说明

  ----------------------------------------- --------------------------------------

  `$PSVersionTable`                         显示 PowerShell
                                            版本、编辑器协议版本、CLR
                                            版本和平台等信息。

  `$PSVersionTable.PSVersion`               只查看 PowerShell 版本号。

  `$PSVersionTable.PSEdition`               查看版本类型，常见为
                                            `Desktop`（Windows PowerShell）或
                                            `Core`（PowerShell 7+）。

  `$PSHOME`                                 当前 PowerShell 安装目录。

  `$Host`                                   当前宿主对象；Windows
                                            Terminal、传统控制台等宿主可能不同。

  `$Host.Name`                              查看当前宿主名称。

  `$Host.Version`                           查看宿主版本信息。

  `[Environment]::OSVersion`                通过 .NET 查看操作系统版本信息。

  `[Environment]::Is64BitOperatingSystem`   判断操作系统是否为 64 位。

`[Environment]::Is64BitProcess`           判断当前 PowerShell 进程是否为 64 位。
--------------------------------------------------------------------------------

## 2.3 退出、清屏和暂停

  命令                              详细说明

  --------------------------------- ------------------------------------------

  `exit`                            退出当前 PowerShell 会话。
  `exit 0`                          以退出码 0 退出，通常表示成功。
  `exit 1`                          以非零退出码退出，通常用于表示失败。
  `Clear-Host`                      清除当前终端显示内容，不会删除命令历史。
  `cls`                             `Clear-Host` 的常见别名。
  `Start-Sleep -Seconds 3`          暂停 3 秒。
  `Start-Sleep -Milliseconds 500`   暂停 500 毫秒。

# 第 3 章：命令发现、帮助和别名

## 3.1 查找命令

  --------------------------------------------------------------------------------------------------------

  命令                                                    详细说明

  ------------------------------------------------------- ------------------------------------------------

  `Get-Command`                                           列出当前会话可识别的命令，包括
                                                          Cmdlet、函数、别名和外部程序。

  `Get-Command Get-Process`                               查找指定命令，确认它是否存在以及属于什么类型。

  `Get-Command *Process*`                                 使用通配符查找名称中包含 Process 的命令。

  `Get-Command -CommandType Cmdlet`                       只列出 Cmdlet。

  `Get-Command -CommandType Function`                     只列出函数。

  `Get-Command -CommandType Alias`                        只列出别名。

  `Get-Command -CommandType Application`                  查找外部可执行程序。

  `Get-Command git`                                       查找 Git 命令实际指向的可执行程序。

  `Get-Command python -All`                               列出所有同名命令，适合排查多个 Python 安装路径。

`Get-Command -Module Microsoft.PowerShell.Management`   列出指定模块导出的命令。
--------------------------------------------------------------------------------------------------------

## 3.2 帮助命令

  命令                               详细说明

  ---------------------------------- --------------------------------

  `Get-Help`                         打开 PowerShell 帮助系统。
  `Get-Help Get-Process`             查看命令用途、语法和说明。
  `Get-Help Get-Process -Examples`   只显示示例，适合快速学习。
  `Get-Help Get-Process -Detailed`   查看较详细的帮助信息。
  `Get-Help Get-Process -Full`       查看完整帮助，包括参数细节。
  `Get-Help Get-Process -Online`     尝试打开该命令的在线帮助。
  `Get-Help about_*`                 查看 PowerShell 语言主题帮助。
  `Get-Help about_Pipelines`         学习管道机制。
  `Get-Help about_Operators`         学习运算符。
  `Get-Help about_Variables`         学习变量。
  `Get-Help about_Functions`         学习函数。
  `Get-Help about_Foreach`           学习 foreach 语句。

如果本机帮助内容不完整，说明本地帮助文件可能没有安装或较旧；这不影响命令本身运行。

## 3.3 模块命令

  ----------------------------------------------------------------------------------

  命令                                详细说明

  ----------------------------------- ----------------------------------------------

  `Get-Module`                        查看当前会话已经加载的模块。

  `Get-Module -ListAvailable`         查看系统中可用的模块，即使尚未加载也会列出。

  `Import-Module 模块名`              将指定模块导入当前会话，使其命令可用。

  `Remove-Module 模块名`              从当前会话卸载模块，不会删除模块文件。

  `Get-Module -Name NetTCPIP`         查询指定模块是否可用或已加载。

`Get-Command -Module NetTCPIP`      查看该模块提供的命令。
----------------------------------------------------------------------------------

## 3.4 别名管理

  ---------------------------------------------------------------------------

  命令                                    详细说明

  --------------------------------------- -----------------------------------

  `Get-Alias`                             列出当前会话的别名。

  `Get-Alias ls`                          查看 `ls` 实际映射到哪个命令。

  `Get-Alias -Definition Get-ChildItem`   查找指向 `Get-ChildItem`
                                          的所有别名。

  `New-Alias ll Get-ChildItem`            创建当前会话中的临时别名 `ll`。

  `Set-Alias ll Get-ChildItem`            新建或修改别名。

`Remove-Item Alias:ll`                  删除当前会话中的 `ll` 别名。
---------------------------------------------------------------------------

别名默认只在当前会话有效。若要长期保留，需要写入个人 PowerShell
配置文件。

# 第 4 章：目录、路径和文件系统

## 4.1 当前目录和切换目录

  命令                        详细说明

  --------------------------- ------------------------------------

  `Get-Location`              显示当前工作目录。
  `pwd`                       `Get-Location` 的常用别名。
  `Set-Location C:\Windows`   将当前目录切换到指定路径。
  `cd C:\Windows`             `Set-Location` 的常用别名。
  `Set-Location ..`           返回上一级目录。
  `Set-Location ~`            切换到当前用户主目录。
  `Set-Location -`            返回上一次工作目录（支持时使用）。
  `Set-Location D:\`          切换到 D 盘根目录。
  `Push-Location D:\Tools`    切换目录并把原目录压入位置栈。
  `Pop-Location`              返回位置栈中保存的目录。
  `Get-Location -Stack`       查看位置栈中的路径。

## 4.2 路径处理

  ------------------------------------------------------------------------------------------

  命令                                                详细说明

  --------------------------------------------------- --------------------------------------

  `Resolve-Path .`                                    将相对路径解析为完整路径。

  `Resolve-Path .\file.txt`                           查看文件绝对路径；目标通常需要存在。

  `Join-Path C:\Users Public`                         按路径规则拼接路径片段。

  `Join-Path $HOME "Documents\Notes"`                 以用户目录为基础生成路径。

  `Split-Path C:\A\B.txt`                             获取路径的父目录部分。

  `Split-Path C:\A\B.txt -Leaf`                       只获取最后的文件名或目录名。

  `Split-Path C:\A\B.txt -Parent`                     只获取父目录。

  `Test-Path C:\Windows`                              判断文件系统路径是否存在。

  `Test-Path .\data.txt -PathType Leaf`               检查目标是否为文件。

  `Test-Path .\Folder -PathType Container`            检查目标是否为目录。

  `[IO.Path]::GetExtension("a.txt")`                  使用 .NET 获取扩展名。

  `[IO.Path]::GetFileName("C:\A\a.txt")`              获取文件名。

  `[IO.Path]::GetFileNameWithoutExtension("a.txt")`   获取不含扩展名的文件名。

`[IO.Path]::GetFullPath(".")`                       使用 .NET 将路径转换为绝对路径。
------------------------------------------------------------------------------------------

## 4.3 列出文件和目录

  --------------------------------------------------------------------------------------------

  命令                                      详细说明

  ----------------------------------------- --------------------------------------------------

  `Get-ChildItem`                           列出当前目录的子文件和子目录。

  `Get-ChildItem C:\Windows`                列出指定目录内容。

  `Get-ChildItem -Force`                    同时显示隐藏项目和系统项目。

  `Get-ChildItem -File`                     只列出文件。

  `Get-ChildItem -Directory`                只列出目录。

  `Get-ChildItem -Recurse`                  递归列出所有子目录内容；目录很大时可能耗时。

  `Get-ChildItem -Filter *.txt`             按文件名模式筛选，通常比先全部列出再筛选更高效。

  `Get-ChildItem -Include *.txt -Recurse`   递归查找符合包含模式的项目；常与明确路径和
                                            `-Recurse` 一起使用。

  `Get-ChildItem -Exclude *.tmp`            排除符合模式的项目。

  `Get-ChildItem -Depth 2`                  只递归指定层数，需版本支持。

  `Get-ChildItem Env:`                      查看环境变量驱动器内容。

`Get-ChildItem Cert:\CurrentUser\My`      查看当前用户个人证书存储，需证书提供程序可用。
--------------------------------------------------------------------------------------------

## 4.4 创建文件和目录

  ------------------------------------------------------------------------------------------------------------

  命令                                                详细说明

  --------------------------------------------------- --------------------------------------------------------

  `New-Item -ItemType Directory -Path .\Demo`         创建名为 Demo 的目录。

  `New-Item -ItemType File -Path .\note.txt`          创建空文件。

  `New-Item -ItemType File -Path .\note.txt -Force`   强制创建或处理目标；使用前确认不会覆盖需要保留的数据。

  `mkdir Demo`                                        常用目录创建写法。

`New-Item -ItemType Directory -Force .\A\B\C`       创建多级目录，已存在路径可通过 `-Force` 处理。
------------------------------------------------------------------------------------------------------------

## 4.5 复制、移动、重命名和删除

  ----------------------------------------------------------------------------------

  命令                                      详细说明

  ----------------------------------------- ----------------------------------------

  `Copy-Item a.txt b.txt`                   复制文件到新文件名或目标路径。

  `Copy-Item a.txt D:\Backup\`              将文件复制到目标目录。

  `Copy-Item .\Folder D:\Backup -Recurse`   递归复制整个目录树。

  `Copy-Item *.txt D:\Backup\`              复制匹配的多个文本文件。

  `Move-Item a.txt D:\Backup\`              移动文件；跨卷移动可能涉及复制后删除。

  `Move-Item .\old .\new`                   移动或重命名目录，具体取决于目标路径。

  `Rename-Item old.txt new.txt`             重命名文件。

  `Remove-Item a.txt`                       删除文件。删除前确认路径。

  `Remove-Item .\Temp -Recurse`             删除目录及其内容，风险较高。

  `Remove-Item .\Temp -Recurse -WhatIf`     预览将执行的删除操作，不实际执行。

  `Remove-Item .\Temp -Recurse -Confirm`    删除前逐项请求确认。

`Clear-Content a.txt`                     清空文件内容，但保留文件本身。
----------------------------------------------------------------------------------

**重要：** `Remove-Item -Recurse`
可能一次删除大量内容。不要对不确定的变量路径执行删除操作；尤其不要将空变量、根目录或系统目录传入删除命令。

## 4.6 文件大小和属性

  ---------------------------------------------------------------------------------------------

  命令                                     详细说明

  ---------------------------------------- ----------------------------------------------------

  `Get-Item a.txt`                         获取单个文件或目录对象。

  `Get-Item a.txt \| Format-List *`        查看对象的所有可显示属性。

  `(Get-Item a.txt).Length`                获取文件大小，单位为字节。

  `(Get-Item a.txt).CreationTime`          查看创建时间。

  `(Get-Item a.txt).LastWriteTime`         查看最后修改时间。

  `(Get-Item a.txt).LastAccessTime`        查看最后访问时间；访问时间更新策略可能影响准确性。

  `Get-FileHash a.txt`                     计算文件哈希，默认通常为 SHA256。

  `Get-FileHash a.txt -Algorithm SHA512`   使用 SHA512 算法计算哈希。

  `Get-Acl a.txt`                          查看文件或目录的访问控制列表。

  `Set-Acl`                                设置 ACL；权限修改可能影响访问，必须先理解 ACL
                                           结构。

  `Get-ItemProperty a.txt`                 获取文件系统项目的属性信息。

`Set-ItemProperty`                       修改项目属性；具体属性取决于提供程序。
---------------------------------------------------------------------------------------------

## 4.7 压缩与解压 ZIP

  -----------------------------------------------------------------------------------------------------------------------------

  命令                                                                     详细说明

  ------------------------------------------------------------------------ ----------------------------------------------------

  `Compress-Archive .\Folder .\Folder.zip`                                 将目录压缩成 ZIP 文件。

  `Compress-Archive .\Folder\* .\Folder.zip`                               压缩目录中的内容，而不是把目录本身作为唯一顶层项。

  `Compress-Archive -Path *.txt -DestinationPath text.zip`                 将匹配的文本文件压缩。

  `Compress-Archive -Path .\Folder -DestinationPath .\Folder.zip -Force`   目标 ZIP 已存在时强制覆盖。

  `Expand-Archive .\Folder.zip .\Extracted`                                将 ZIP 解压到目标目录。

`Expand-Archive .\Folder.zip .\Extracted -Force`                         允许覆盖目标目录中同名文件。
-----------------------------------------------------------------------------------------------------------------------------

# 第 5 章：文件读写、文本搜索和编码

## 5.1 读取文本

  -------------------------------------------------------------------------------------

  命令                                 详细说明

  ------------------------------------ ------------------------------------------------

  `Get-Content a.txt`                  按行读取文本文件，输出字符串集合。

  `Get-Content a.txt -TotalCount 10`   只读取文件前 10 行。

  `Get-Content a.txt -Tail 20`         读取文件末尾 20 行。

  `Get-Content a.txt -Wait`            持续等待文件追加内容，适合观察日志。

  `Get-Content a.txt -Raw`             将整个文件作为一个字符串读取，而不是按行拆分。

  `Get-Content a.txt -Encoding UTF8`   指定文本编码。

  `Get-Content a.csv`                  读取 CSV 原始文本；若要按列处理，应使用
                                       `Import-Csv`。

  -------------------------------------------------------------------------------------

## 5.2 写入文本

  ------------------------------------------------------------------------------

  命令                                    详细说明

  --------------------------------------- --------------------------------------

  `Set-Content a.txt "Hello"`             写入内容并替换文件原有内容。

  `Add-Content a.txt "New line"`          在文件末尾追加内容。

  `Clear-Content a.txt`                   清空文件内容。

  `"Hello" \| Set-Content a.txt`          通过管道写入文件。

  `"Another line" \| Add-Content a.txt`   通过管道追加一行。

  `Out-File a.txt`                        将管道输出写入文件，默认格式化行为与
                                          `Set-Content` 不同。

  `Out-File a.txt -Append`                追加格式化输出。

  `Out-File a.txt -Encoding utf8`         指定输出编码；不同 PowerShell 版本对
                                          UTF-8 默认行为存在差异。

  ------------------------------------------------------------------------------

## 5.3 搜索文本

  ---------------------------------------------------------------------------------------------

  命令                                             详细说明

  ------------------------------------------------ --------------------------------------------

  `Select-String "error" a.log`                    在文件中搜索包含 error 的行。

  `Select-String -Path *.log -Pattern "warning"`   在多个日志文件中搜索关键词。

  `Select-String -Pattern "error|warning" a.log`   使用正则表达式匹配 error 或 warning。

  `Select-String -SimpleMatch "a.b" a.txt`         将搜索内容当作普通文本，而不是正则表达式。

  `Select-String -CaseSensitive "ERROR" a.log`     区分大小写搜索。

  `Select-String -Context 2,3 "failed" a.log`      显示匹配行前 2 行、后 3 行上下文。

`Select-String -List "TODO" *.cs`                每个文件只返回第一个匹配结果。
---------------------------------------------------------------------------------------------

## 5.4 CSV、JSON 和 XML

  -------------------------------------------------------------------------------------------------------------

  命令                                                           详细说明

  -------------------------------------------------------------- ----------------------------------------------

  `Import-Csv data.csv`                                          将 CSV
                                                                 文件解析为对象集合，每列标题成为对象属性。

  `Export-Csv data.csv -NoTypeInformation`                       将对象集合导出为 CSV，不写入类型说明行。

  `Export-Csv data.csv -Append -NoTypeInformation`               将对象追加到已有 CSV
                                                                 文件；追加对象的列结构应保持一致。

  `ConvertTo-Csv`                                                将对象转换为 CSV 格式的字符串。

  `ConvertFrom-Csv`                                              将 CSV 文本解析为对象。

  `ConvertTo-Json`                                               将对象转换为 JSON 字符串。

  `ConvertTo-Json -Depth 10`                                     提高嵌套对象序列化深度，避免深层数据被截断。

  `ConvertFrom-Json`                                             将 JSON 字符串解析为 PowerShell 对象。

  `Get-Content data.json -Raw \| ConvertFrom-Json`               读取 JSON 文件并解析。

  `$data \| ConvertTo-Json -Depth 10 \| Set-Content data.json`   将对象转换成 JSON 并保存。

  `ConvertTo-Xml`                                                将对象转换成 XML 表示。

  `[xml](Get-Content data.xml -Raw)`                             将 XML 文本解析为 XML 文档对象。

`Select-Xml`                                                   使用 XPath 查询 XML 内容。
-------------------------------------------------------------------------------------------------------------

## 5.5 编码和字符串处理

  表达式/命令                          详细说明

  ------------------------------------ ----------------------------

  `$text.Length`                       获取字符串长度。
  `$text.ToUpper()`                    转为大写。
  `$text.ToLower()`                    转为小写。
  `$text.Trim()`                       去掉字符串首尾空白。
  `$text.Replace("old","new")`         替换指定文本。
  `$text.Contains("abc")`              判断字符串是否包含子串。
  `$text.StartsWith("A")`              判断是否以指定内容开头。
  `$text.EndsWith(".txt")`             判断是否以指定内容结尾。
  `$text.Split(",")`                   按分隔符拆分字符串。
  `-join`                              将数组元素连接成字符串。
  `-split`                             按正则表达式拆分字符串。
  `-replace`                           使用正则表达式替换文本。
  `[Text.Encoding]::UTF8`              获取 UTF-8 编码对象。
  `[Convert]::ToBase64String(...)`     将字节数组编码为 Base64。
  `[Convert]::FromBase64String(...)`   将 Base64 解码为字节数组。

# 第 6 章：对象、属性、格式化和输出

PowerShell 的核心特点之一是**对象管道**。例如 `Get-Process`
返回进程对象，后续命令可以直接读取对象的属性，而不必解析屏幕上的文字。

## 6.1 查看对象结构

  --------------------------------------------------------------------------------

  命令                                         详细说明

  -------------------------------------------- -----------------------------------

  `Get-Member`                                 查看对象的属性、方法和类型信息。

  `Get-Process \| Get-Member`                  查看进程对象有哪些成员。

  `(Get-Process)[0]`                           访问结果集合的第一个对象。

  `(Get-Process)[0].Name`                      读取第一个进程的 Name 属性。

  `Get-Process \| Select-Object Name,Id,CPU`   只选择指定属性。

  `Select-Object *`                            选择对象所有可显示属性。

  `Select-Object -ExpandProperty Name`         只输出 Name
                                               属性的值，而不是保留原对象包装。

  --------------------------------------------------------------------------------

## 6.2 格式化输出

  ------------------------------------------------------------------------------------

  命令                                详细说明

  ----------------------------------- ------------------------------------------------

  `Format-Table`                      以表格形式显示对象。

  `Format-Table -AutoSize`            根据内容自动调整列宽。

  `Format-List`                       每个对象按属性列表显示，适合详细查看。

  `Format-List *`                     显示所有可格式化属性。

  `Format-Wide`                       以多列方式显示单一属性。

  `Out-String`                        将格式化输出转换成字符串。

  `Out-Host`                          将输出发送到当前终端宿主。

  `Out-File`                          将输出保存到文本文件。

  `Out-Null`                          丢弃输出，常用于不需要显示返回值的操作。

  `Tee-Object`                        将管道对象同时传递给后续命令并写入变量或文件。

  `Out-GridView`                      以可交互网格窗口显示对象；是否可用取决于
                                      PowerShell 版本和组件。

  ------------------------------------------------------------------------------------

## 6.3 导出和剪贴板

  ----------------------------------------------------------------------------------

  命令                                           详细说明

  ---------------------------------------------- -----------------------------------

  `Export-Csv`                                   将对象属性导出成 CSV 表格。

  `ConvertTo-Html`                               将对象转换成 HTML 表格或页面片段。

  `Set-Clipboard`                                将文本或对象内容放入系统剪贴板。

  `Get-Clipboard`                                读取系统剪贴板内容。

`Get-Process \| Out-String \| Set-Clipboard`   将进程列表文本复制到剪贴板。
----------------------------------------------------------------------------------

# 第 7 章：管道、筛选、排序和统计

## 7.1 管道符

`|` 将左侧命令输出的对象交给右侧命令处理。

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
```

执行顺序：

1. `Get-Process` 获取进程对象。
2. `Sort-Object` 按 CPU 属性从高到低排序。
3. `Select-Object -First 10` 只保留前 10 个结果。

## 7.2 常用管道命令

  命令               详细说明

  ------------------ ----------------------------------------------

  `Where-Object`     按条件筛选对象。
  `ForEach-Object`   对管道中的每个对象执行脚本块。
  `Select-Object`    选择对象、属性或结果数量。
  `Sort-Object`      按一个或多个属性排序。
  `Group-Object`     按属性对对象分组。
  `Measure-Object`   统计数量、总和、平均值、最大值和最小值。
  `Compare-Object`   比较两组对象，显示差异。
  `Get-Unique`       去除相邻重复项，通常先排序。
  `Select-String`    搜索文本内容。
  `Tee-Object`       将管道数据分流保存。
  `Join-String`      将多个字符串连接，需较新版本。
  `Trace-Command`    跟踪 PowerShell 命令执行过程，适合高级诊断。

## 7.3 筛选运算符

  运算符           含义               示例

  ---------------- ------------------ ---------------------------

  `-eq`            等于               `$a -eq 5`
  `-ne`            不等于             `$a -ne 5`
  `-gt`            大于               `$a -gt 5`
  `-ge`            大于等于           `$a -ge 5`
  `-lt`            小于               `$a -lt 5`
  `-le`            小于等于           `$a -le 5`
  `-like`          通配符匹配         `$name -like "win*"`
  `-notlike`       不匹配通配符       `$name -notlike "*.tmp"`
  `-match`         正则匹配           `$text -match "\d+"`
  `-notmatch`      正则不匹配         `$text -notmatch "error"`
  `-contains`      集合是否包含值     `1,2,3 -contains 2`
  `-notcontains`   集合是否不包含值   `1,2,3 -notcontains 4`
  `-in`            值是否在集合中     `2 -in 1,2,3`
  `-notin`         值是否不在集合中   `4 -notin 1,2,3`
  `-and`           逻辑与             `$a -gt 1 -and $a -lt 10`
  `-or`            逻辑或             `$a -eq 1 -or $a -eq 2`
  `-not` / `!`     逻辑非             `-not $enabled`

## 7.4 排序、分组和统计示例

```powershell
# 按进程 CPU 用量降序排列
Get-Process | Sort-Object CPU -Descending

# 只显示 CPU 排名前 10 的进程
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10

# 筛选正在运行的服务
Get-Service | Where-Object Status -eq 'Running'

# 按文件扩展名分组
Get-ChildItem -File | Group-Object Extension

# 统计当前目录文件数量
Get-ChildItem -File | Measure-Object

# 统计文件总大小
Get-ChildItem -File | Measure-Object Length -Sum -Average -Maximum -Minimum
```

# 第 8 章：变量、数据类型和运算符

## 8.1 变量

  语法                           详细说明

  ------------------------------ ------------------------------------------

  `$name = "Alex"`               创建变量并赋值。
  `$number = 123`                创建整数变量。
  `$null`                        表示空值。
  `$true` / `$false`             布尔值。
  `$array = @(1,2,3)`            创建数组。
  `$hash = @{Name="A";Age=13}`   创建哈希表。
  `$env:PATH`                    读取环境变量。
  `${my-name}`                   当变量名含特殊字符时使用大括号明确边界。
  `Get-Variable`                 查看变量。
  `New-Variable`                 创建变量。
  `Set-Variable`                 设置变量。
  `Remove-Variable`              删除变量。
  `Clear-Variable`               清空变量值但保留变量。
  `Get-Variable name`            查看指定变量。

## 8.2 常见数据类型

  类型       示例               说明

  ---------- ------------------ -----------------

  字符串     `"Hello"`          文本数据。
  整数       `123`              整数值。
  浮点数     `3.14`             带小数的数值。
  布尔值     `$true`            真或假。
  数组       `@(1,2,3)`         有序集合。
  哈希表     `@{A=1;B=2}`       键值对集合。
  日期       `Get-Date`         DateTime 对象。
  文件对象   `Get-Item a.txt`   文件系统对象。
  进程对象   `Get-Process`      进程对象。

## 8.3 类型转换

  表达式           详细说明

  ---------------- --------------------------------------------------

  `[string]$x`     将值转换为字符串。
  `[int]$x`        尝试转换为整数。
  `[long]$x`       转换为长整数。
  `[double]$x`     转换为双精度浮点数。
  `[decimal]$x`    转换为十进制数值，适合需要十进制精度的计算场景。
  `[bool]$x`       转换为布尔值。
  `[datetime]$x`   尝试转换为日期时间。
  `[array]$x`      将值包装为数组。
  `$x.GetType()`   查看变量实际运行时类型。

## 8.4 数学运算符

  运算符   含义               示例

  -------- ------------------ -----------

  `+`      加法或字符串拼接   `2 + 3`
  `-`      减法               `5 - 2`
  `*`      乘法               `4 * 3`
  `/`      除法               `10 / 2`
  `%`      取余               `10 % 3`
  `++`     自增               `$i++`
  `--`     自减               `$i--`
  `+=`     加后赋值           `$n += 2`
  `-=`     减后赋值           `$n -= 2`
  `*=`     乘后赋值           `$n *= 2`
  `/=`     除后赋值           `$n /= 2`

## 8.5 字符串和数组运算符

  运算符       详细说明

  ------------ ------------------------------------------------

  `-join`      把数组元素连接为字符串。
  `-split`     根据分隔规则拆分字符串。
  `-replace`   使用正则表达式替换内容。
  `-f`         使用 .NET 格式化字符串。
  `..`         生成数字或字符范围。
  `,`          创建数组元素或嵌套数组结构。
  `@()`        将表达式结果明确收集为数组。
  `@{}`        创建哈希表。
  `$()`        子表达式，先计算内部内容再嵌入字符串或表达式。

## 8.6 其他比较和位运算符

- `-is`：判断对象是否属于某种类型。
- `-isnot`：判断对象是否不属于某种类型。
- `-as`：尝试进行类型转换，失败时返回空值。
- `-band`、`-bor`、`-bxor`：按位与、或、异或。
- `-bnot`：按位取反。
- `-shl`、`-shr`：按位左移、右移。
- `-ceq`、`-cne`：区分大小写的相等、不等比较。
- `-ieq`、`-ine`：不区分大小写的相等、不等比较。

# 第 9 章：条件、循环、函数和脚本结构

## 9.1 条件判断

```powershell
$score = 85

if ($score -ge 90) {
    "优秀"
}
elseif ($score -ge 60) {
    "及格"
}
else {
    "未及格"
}
```

  语法                          详细说明

  ----------------------------- ------------------------------

  `if (...) {}`                 条件成立时执行代码块。
  `elseif (...) {}`             前面条件不成立时继续判断。
  `else {}`                     所有前置条件均不成立时执行。
  `switch (...) {}`             根据值或模式选择不同分支。
  `switch -Regex (...) {}`      使用正则表达式匹配分支。
  `switch -Wildcard (...) {}`   使用通配符匹配分支。

## 9.2 循环

  ------------------------------------------------------------------------

  语法                                详细说明

  ----------------------------------- ------------------------------------

  `foreach ($x in $items) {}`         遍历集合中的每个元素。

  `ForEach-Object {}`                 对管道传来的每个对象执行代码块。

  `for ($i=0; $i -lt 10; $i++) {}`    按初始化、条件和步进规则执行循环。

  `while ($condition) {}`             条件为真时重复执行。

  `do {} while ($condition)`          先执行一次，再判断是否继续。

  `do {} until ($condition)`          先执行一次，直到条件为真时停止。

  `break`                             立即跳出当前循环或 switch。

  `continue`                          跳过本轮剩余语句，进入下一轮循环。

`return`                            从函数或脚本范围返回。
------------------------------------------------------------------------

## 9.3 函数和参数

```powershell
function Get-Greeting {
    param(
        [string]$Name = "World"
    )

    return "Hello, $Name"
}

Get-Greeting -Name "PowerShell"
```

  语法/命令                  详细说明

  -------------------------- ------------------------------------

  `function Name {}`         定义函数。
  `param(...)`               声明函数或脚本参数。
  `[string]$Name`            声明字符串参数。
  `[int]$Count`              声明整数参数。
  `[Parameter(Mandatory)]`   将参数设为必填。
  `[ValidateSet("A","B")]`   限制参数只能取指定值。
  `[ValidateRange(1,100)]`   限制数值参数范围。
  `return`                   返回结果并结束当前函数执行。
  `throw`                    抛出错误。
  `Write-Output`             将对象写入成功输出流。
  `Write-Verbose`            输出详细诊断信息，需启用 Verbose。
  `Write-Warning`            输出警告信息。
  `Write-Error`              输出错误记录。
  `Write-Debug`              输出调试信息。
  `Write-Information`        输出信息流消息。

## 9.4 错误处理

```powershell
try {
    Get-Item "C:\NotExists\File.txt" -ErrorAction Stop
}
catch {
    Write-Host "发生错误：$($_.Exception.Message)"
}
finally {
    Write-Host "执行结束"
}
```

  ------------------------------------------------------------------------------

  命令/参数                           详细说明

  ----------------------------------- ------------------------------------------

  `try {}`                            包含可能发生错误的代码。

  `catch {}`                          捕获可终止错误并处理。

  `finally {}`                        无论是否发生错误，通常都会执行清理代码。

  `throw`                             主动产生终止错误。

  `-ErrorAction Stop`                 将非终止错误提升为终止错误，使其可被
                                      try/catch 捕获。

  `-ErrorAction SilentlyContinue`     不显示非终止错误，但不代表错误没有发生。

  `-ErrorAction Continue`             显示错误并继续执行，通常是默认行为。

  `-ErrorAction Ignore`               忽略错误且不写入错误流，适用范围需注意。

  `$Error`                            保存会话中近期错误记录的自动变量。

  `$Error[0]`                         最近一条错误记录。

  `$_`                                在 catch 中代表当前错误记录对象。

  `$LASTEXITCODE`                     上一个原生外部程序的退出码。

`$?`                                上一条命令是否成功的布尔状态。
------------------------------------------------------------------------------

# 第 10 章：进程、服务和计划任务

## 10.1 进程命令

  ------------------------------------------------------------------------------------------------------------

  命令                                                      详细说明

  --------------------------------------------------------- --------------------------------------------------

  `Get-Process`                                             列出当前可见进程，返回进程对象。

  `Get-Process notepad`                                     按进程名称查询记事本进程。

  `Get-Process -Id 1234`                                    按进程 ID 查询指定进程。

  `Get-Process \| Sort-Object CPU -Descending`              按累计 CPU 时间排序。

  `Get-Process \| Sort-Object WorkingSet64 -Descending`     按工作集内存占用排序。

  `Get-Process \| Select-Object Name,Id,CPU,WorkingSet64`   只显示名称、PID、CPU 和工作集。

  `Start-Process notepad`                                   启动记事本。

  `Start-Process notepad -ArgumentList "a.txt"`             启动记事本并打开指定文件。

  `Start-Process 程序路径 -WorkingDirectory 目录`           指定程序启动时的工作目录。

  `Start-Process 程序路径 -Verb RunAs`                      请求以管理员身份启动程序；应只用于可信程序。

  `Stop-Process -Id 1234`                                   结束指定 PID 的进程。

  `Stop-Process -Name notepad`                              结束指定名称的进程；同名多个实例可能同时受影响。

  `Stop-Process -Id 1234 -WhatIf`                           预览将要执行的停止操作。

  `Wait-Process -Id 1234`                                   等待指定进程结束。

`Debug-Process -Id 1234`                                  附加调试器到进程，通常需要调试环境和权限。
------------------------------------------------------------------------------------------------------------

## 10.2 CIM 进程信息

  ---------------------------------------------------------------------------------------------------------

  命令                                                           详细说明

  -------------------------------------------------------------- ------------------------------------------

  `Get-CimInstance Win32_Process`                                查询系统进程的 CIM 信息。

  `Get-CimInstance Win32_Process -Filter "Name='notepad.exe'"`   通过 WQL 条件查询指定进程。

  `Invoke-CimMethod`                                             调用 CIM
                                                                 类或实例的方法；执行前应确认方法副作用。

  ---------------------------------------------------------------------------------------------------------

## 10.3 服务命令

  ------------------------------------------------------------------------------------------------

  命令                                                详细说明

  --------------------------------------------------- --------------------------------------------

  `Get-Service`                                       列出系统服务。

  `Get-Service -Name wuauserv`                        查看 Windows Update 服务状态。

  `Get-Service -DisplayName "*Update*"`               按显示名称模式搜索服务。

  `Get-Service \| Where-Object Status -eq Running`    筛选正在运行的服务。

  `Start-Service 服务名`                              启动服务。

  `Stop-Service 服务名`                               停止服务。

  `Restart-Service 服务名`                            重启服务。

  `Set-Service -Name 服务名 -StartupType Manual`      设置服务为手动启动。

  `Set-Service -Name 服务名 -StartupType Automatic`   设置服务为自动启动。

  `Set-Service -Name 服务名 -StartupType Disabled`    禁用服务；可能影响 Windows
                                                      功能，不应随意使用。

`Get-CimInstance Win32_Service`                     查询服务的启动类型、路径、状态等详细信息。
------------------------------------------------------------------------------------------------

## 10.4 计划任务

  ---------------------------------------------------------------------------------------

  命令                                     详细说明

  ---------------------------------------- ----------------------------------------------

  `Get-ScheduledTask`                      列出计划任务。

  `Get-ScheduledTask -TaskName 名称`       查询指定任务。

  `Get-ScheduledTaskInfo -TaskName 名称`   查询任务最近运行结果和下次运行时间等信息。

  `Start-ScheduledTask -TaskName 名称`     手动启动计划任务。

  `Stop-ScheduledTask -TaskName 名称`      停止正在运行的任务。

  `Enable-ScheduledTask -TaskName 名称`    启用计划任务。

  `Disable-ScheduledTask -TaskName 名称`   禁用计划任务。

  `Export-ScheduledTask -TaskName 名称`    导出任务定义 XML。

  `Register-ScheduledTask`                 注册新计划任务，参数较多，应先查看帮助。

`Unregister-ScheduledTask`               删除计划任务定义；执行前核对任务名称和路径。
---------------------------------------------------------------------------------------

# 第 11 章：系统、硬件和环境变量

## 11.1 系统信息

  ------------------------------------------------------------------------------------

  命令                                            详细说明

  ----------------------------------------------- ------------------------------------

  `Get-ComputerInfo`                              汇总显示系统、BIOS、处理器、内存和
                                                  Windows 信息。

  `Get-CimInstance Win32_OperatingSystem`         查看 Windows
                                                  名称、版本、安装日期、启动时间等。

  `Get-CimInstance Win32_ComputerSystem`          查看制造商、型号、总物理内存等。

  `Get-CimInstance Win32_Processor`               查看 CPU
                                                  名称、核心数、逻辑处理器数等。

  `Get-CimInstance Win32_PhysicalMemory`          查看内存条容量、速度和制造商信息。

  `Get-CimInstance Win32_BIOS`                    查看 BIOS 版本和发布日期。

  `Get-CimInstance Win32_BaseBoard`               查看主板制造商和型号。

  `Get-CimInstance Win32_VideoController`         查看显卡设备信息。

  `Get-CimInstance Win32_LogicalDisk`             查看逻辑磁盘容量和文件系统。

  `Get-CimInstance Win32_StartupCommand`          查看部分启动命令信息。

  `Get-CimInstance Win32_ComputerSystemProduct`   查看系统产品信息。

`Get-CimInstance Win32_QuickFixEngineering`     查看部分已安装系统更新记录。
------------------------------------------------------------------------------------

## 11.2 打开 Windows 工具

  命令                                        详细说明

  ------------------------------------------- -------------------------

  `Start-Process taskmgr`                     打开任务管理器。
  `Start-Process resmon`                      打开资源监视器。
  `Start-Process perfmon`                     打开性能监视器。
  `Start-Process msinfo32`                    打开系统信息。
  `Start-Process dxdiag`                      打开 DirectX 诊断工具。
  `Start-Process devmgmt.msc`                 打开设备管理器。
  `Start-Process diskmgmt.msc`                打开磁盘管理。
  `Start-Process services.msc`                打开服务管理器。
  `Start-Process eventvwr.msc`                打开事件查看器。
  `Start-Process control`                     打开控制面板。
  `Start-Process explorer`                    打开文件资源管理器。
  `Start-Process ms-settings:`                打开 Windows 设置主页。
  `Start-Process ms-settings:display`         打开显示设置页面。
  `Start-Process ms-settings:network`         打开网络相关设置页面。
  `Start-Process ms-settings:windowsupdate`   打开 Windows 更新页面。
  `Start-Process ms-settings:storage`         打开存储设置页面。
  `Start-Process ms-settings:about`           打开系统"关于"页面。

## 11.3 环境变量

  -----------------------------------------------------------------------------------------------------------

  表达式/命令                                                      详细说明

  ---------------------------------------------------------------- ------------------------------------------

  `$env:PATH`                                                      查看当前进程的 PATH 环境变量。

  `$env:USERNAME`                                                  当前用户名。

  `$env:USERPROFILE`                                               当前用户配置目录。

  `$env:HOME`                                                      PowerShell
                                                                   常用主目录变量；不同环境中来源可能不同。

  `$env:TEMP`                                                      当前用户临时目录。

  `$env:TMP`                                                       临时目录变量。

  `$env:COMPUTERNAME`                                              电脑名称。

  `$env:PROCESSOR_ARCHITECTURE`                                    当前进程架构标识。

  `Get-ChildItem Env:`                                             列出当前进程可见的环境变量。

  `$env:MYVAR = "abc"`                                             设置当前 PowerShell
                                                                   进程的环境变量；关闭会话后通常不保留。

  `Remove-Item Env:MYVAR`                                          删除当前会话环境变量。

  `[Environment]::GetEnvironmentVariable("PATH","User")`           读取用户级 PATH。

  `[Environment]::GetEnvironmentVariable("PATH","Machine")`        读取系统级 PATH。

  `[Environment]::SetEnvironmentVariable("变量","值","User")`      修改用户级环境变量；修改 PATH
                                                                   前应备份并避免覆盖原值。

`[Environment]::SetEnvironmentVariable("变量","值","Machine")`   修改系统级环境变量，通常需要管理员权限。
-----------------------------------------------------------------------------------------------------------

**提示：** 修改当前进程的 `$env:PATH` 不等于永久修改系统
PATH。永久修改时应保留原有内容，避免误删编译器、Python 或系统程序路径。

# 第 12 章：磁盘、分区和存储查询

## 12.1 查看磁盘

  ---------------------------------------------------------------------------------------------------------------------------------

  命令                                                                           详细说明

  ------------------------------------------------------------------------------ --------------------------------------------------

  `Get-PSDrive`                                                                  查看 PowerShell
                                                                                 驱动器，包括文件系统驱动器和其他提供程序驱动器。

  `Get-Volume`                                                                   查看卷标、盘符、文件系统和容量信息。

  `Get-Disk`                                                                     查看物理磁盘编号、型号、状态和容量。

  `Get-Partition`                                                                查看磁盘分区。

  `Get-PhysicalDisk`                                                             查看物理存储设备信息。

  `Get-VirtualDisk`                                                              查看存储空间虚拟磁盘（适用时）。

  `Get-StoragePool`                                                              查看存储池（适用时）。

  `Get-Volume \| Select-Object DriveLetter,FileSystemLabel,Size,SizeRemaining`   以简洁表格显示盘符、卷标、总容量和剩余容量。

`Get-CimInstance Win32_LogicalDisk`                                            通过 CIM 查看逻辑磁盘。
---------------------------------------------------------------------------------------------------------------------------------

## 12.2 文件系统分析

  -------------------------------------------------------------------------------------------------------------------

  命令                                                           详细说明

  -------------------------------------------------------------- ----------------------------------------------------

  `Get-ChildItem -File -Recurse`                                 递归列出文件。

  `Get-ChildItem -File -Recurse \| Measure-Object Length -Sum`   统计遍历结果的文件总字节数。

  `Get-FileHash 文件路径`                                        计算文件哈希，用于完整性校验。

  `Get-Acl 路径`                                                 查看文件或目录访问权限。

`Optimize-Volume -DriveLetter C -Analyze -Verbose`             分析卷是否需要优化；具体支持和行为取决于介质类型。
-------------------------------------------------------------------------------------------------------------------

## 12.3 高风险存储命令：只认识，不要随意执行

  命令                 用途和风险

  -------------------- --------------------------------------------------

  `Clear-Disk`         清除磁盘分区信息，可能导致磁盘数据无法正常访问。
  `Initialize-Disk`    初始化磁盘，可能改变磁盘分区结构。
  `New-Partition`      创建分区，错误磁盘编号可能造成数据风险。
  `Remove-Partition`   删除分区，会导致分区数据不可用。
  `Format-Volume`      格式化卷，会清除文件系统中的数据。
  `Set-Disk`           修改磁盘属性，必须明确目标磁盘。
  `Repair-Volume`      尝试修复卷，执行前应备份重要数据。

本手册不提供对真实磁盘进行清空、格式化或分区删除的一键脚本。学习这些命令时，先在虚拟机或无重要数据的测试磁盘中理解参数。

# 第 13 章：网络、DNS、端口和远程连接

## 13.1 IP 和网卡

  命令                           详细说明

  ------------------------------ ----------------------------------------

  `Get-NetAdapter`               查看网络适配器名称、状态、速率等信息。
  `Get-NetAdapter -Physical`     只查看物理网卡，需系统支持。
  `Get-NetAdapterStatistics`     查看网卡收发统计。
  `Get-NetIPConfiguration`       查看网卡 IP、网关和 DNS 配置摘要。
  `Get-NetIPAddress`             查看 IPv4 和 IPv6 地址。
  `Get-NetIPInterface`           查看 IP 接口配置。
  `Get-NetRoute`                 查看 IPv4/IPv6 路由。
  `Get-NetNeighbor`              查看邻居缓存信息，类似 ARP/ND 表。
  `Get-DnsClientServerAddress`   查看各网卡配置的 DNS 服务器。
  `Get-DnsClientCache`           查看 DNS 客户端缓存，系统支持时可用。

## 13.2 连通性和 DNS 测试

  -------------------------------------------------------------------------------------------------

  命令                                                          详细说明

  ------------------------------------------------------------- -----------------------------------

  `Test-Connection example.com`                                 向目标发送连通性探测，类似 Ping。

  `Test-Connection 1.1.1.1 -Count 4`                            发送指定次数的探测。

  `Resolve-DnsName example.com`                                 查询域名解析记录。

  `Resolve-DnsName example.com -Type A`                         查询 IPv4 A 记录。

  `Resolve-DnsName example.com -Type AAAA`                      查询 IPv6 AAAA 记录。

  `Resolve-DnsName example.com -Type MX`                        查询邮件交换记录。

  `Test-NetConnection example.com -Port 443`                    测试到目标 TCP 端口的连通性。

`Test-NetConnection example.com -InformationLevel Detailed`   显示更详细的网络测试结果。
-------------------------------------------------------------------------------------------------

## 13.3 连接和端口

  ----------------------------------------------------------------------------

  命令                                     详细说明

  ---------------------------------------- -----------------------------------

  `Get-NetTCPConnection`                   查看当前 TCP 连接和监听状态。

  `Get-NetTCPConnection -State Listen`     只查看正在监听的 TCP 端点。

  `Get-NetTCPConnection -LocalPort 8080`   查询本地端口 8080 相关 TCP 连接。

  `Get-NetUDPEndpoint`                     查看 UDP 本地端点。

  `Get-NetFirewallProfile`                 查看 Windows 防火墙各配置文件状态。

  `Get-NetFirewallRule`                    查看防火墙规则。

`Get-NetFirewallRule -Enabled True`      查看启用的防火墙规则。
----------------------------------------------------------------------------

## 13.4 HTTP、下载和远程访问

  ------------------------------------------------------------------------------------

  命令                                详细说明

  ----------------------------------- ------------------------------------------------

  `Invoke-WebRequest`                 发起 HTTP
                                      请求，返回响应信息；可用于获取网页或下载文件。

  `Invoke-RestMethod`                 发起 HTTP 请求并尝试将 JSON/XML
                                      响应解析成对象，适合 API。

  `curl.exe`                          调用 Windows 上的 curl 外部程序。显式写 `.exe`
                                      可避免与 PowerShell 命令解析差异。

  `ssh user@host`                     使用 OpenSSH 客户端连接远程主机。

  `scp file user@host:path`           通过 SSH 复制文件。

`sftp user@host`                    启动交互式 SFTP 文件传输会话。
------------------------------------------------------------------------------------

只连接自己拥有或获准管理的设备。远程登录时不要把密码、私钥或访问令牌写进公开脚本或命令历史。

# 第 14 章：账户、权限和安全状态查询

## 14.1 当前身份和组

  ---------------------------------------------------------------------------

  命令                                    详细说明

  --------------------------------------- -----------------------------------

  `whoami`                                显示当前登录账户。

  `whoami /all`                           显示当前账户的 SID、组和权限信息。

  `Get-LocalUser`                         查看本地用户账户，需要
                                          LocalAccounts 模块。

  `Get-LocalGroup`                        查看本地组。

  `Get-LocalGroupMember Administrators`   查看本地 Administrators 组成员。

  `Get-LocalGroupMember Users`            查看本地 Users 组成员。

  `Get-Acl 路径`                          查看对象的访问控制列表。

  `Get-ExecutionPolicy -List`             查看各作用范围的 PowerShell
                                          执行策略。

  ---------------------------------------------------------------------------

## 14.2 Windows 安全状态查询

  --------------------------------------------------------------------------

  命令                                   详细说明

  -------------------------------------- -----------------------------------

  `Get-MpComputerStatus`                 查看 Microsoft Defender
                                         状态，命令是否可用取决于 Defender
                                         模块。

  `Get-MpPreference`                     查看 Defender 配置偏好。

  `Get-MpThreat`                         查看检测到的威胁信息。

  `Get-MpThreatDetection`                查看威胁检测记录。

  `Get-BitLockerVolume`                  查看 BitLocker
                                         卷状态，需要相关模块和系统支持。

  `Get-NetFirewallProfile`               查看防火墙配置文件状态。

  `Get-AuthenticodeSignature 文件.ps1`   查看脚本或程序的 Authenticode
                                         签名状态。

  --------------------------------------------------------------------------

安全工具的查询结果不等于完整安全审计。不要为了排除弹窗或运行脚本而关闭安全防护。

# 第 15 章：注册表、事件日志和故障排查

## 15.1 注册表提供程序

PowerShell 可以像浏览文件夹一样浏览注册表，但注册表不是普通文件夹。

  --------------------------------------------------------------------------------------------------------------------------

  命令                                                                          详细说明

  ----------------------------------------------------------------------------- --------------------------------------------

  `Get-PSDrive`                                                                 查看注册表驱动器是否可用。

  `Get-ChildItem HKCU:\Software`                                                查看当前用户软件注册表项。

  `Get-ChildItem HKLM:\Software`                                                查看本机软件注册表项。

  `Get-Item HKCU:\Software`                                                     获取指定注册表项对象。

  `Get-ItemProperty HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer`   读取指定注册表项的值。

  `Test-Path HKLM:\Software`                                                    检查注册表路径是否存在。

  `New-Item`                                                                    创建注册表项；会修改系统配置。

  `New-ItemProperty`                                                            新建注册表值；执行前应确认数据类型和位置。

  `Set-ItemProperty`                                                            修改注册表值；错误修改可能影响系统或软件。

`Remove-ItemProperty`                                                         删除注册表值；不可随意使用。
--------------------------------------------------------------------------------------------------------------------------

## 15.2 事件日志

  -------------------------------------------------------------------------------------------------------------------------------

  命令                                                                                   详细说明

  -------------------------------------------------------------------------------------- ----------------------------------------

  `Get-WinEvent -ListLog *`                                                              列出系统可访问的事件日志。

  `Get-WinEvent -LogName System -MaxEvents 50`                                           查看 System 日志最近 50 条事件。

  `Get-WinEvent -LogName Application -MaxEvents 50`                                      查看 Application 日志最近 50 条事件。

  `Get-WinEvent -FilterHashtable @{LogName='System';Level=2}`                            筛选 System 日志中的错误级别事件。

  `Get-WinEvent -FilterHashtable @{LogName='System';StartTime=(Get-Date).AddDays(-1)}`   查看最近一天的 System 日志。

  `Get-WinEvent -ProviderName Microsoft-Windows-Kernel-Power -MaxEvents 20`              按事件提供程序查询日志。

`Get-EventLog -LogName System -Newest 20`                                              使用旧式事件日志接口读取部分传统日志。
-------------------------------------------------------------------------------------------------------------------------------

## 15.3 故障排查常用流程

```powershell
# 查看 Windows 版本和启动时间
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption,Version,BuildNumber,LastBootUpTime

# 查看高 CPU 进程
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Name,Id,CPU

# 查看内存信息
Get-CimInstance Win32_PhysicalMemory |
    Select-Object Manufacturer,Capacity,Speed

# 查看磁盘剩余空间
Get-Volume |
    Select-Object DriveLetter,FileSystemLabel,Size,SizeRemaining

# 查看网络配置
Get-NetIPConfiguration

# 查看最近系统错误
Get-WinEvent -FilterHashtable @{LogName='System';Level=2} -MaxEvents 30
```

# 第 16 章：软件包、模块和应用管理

## 16.1 WinGet（Windows 包管理器）

WinGet 是独立的 Windows 软件包管理工具，不是 PowerShell 内置
Cmdlet，但经常在 PowerShell 中使用。

  ------------------------------------------------------------------------------------------

  命令                                          详细说明

  --------------------------------------------- --------------------------------------------

  `winget --version`                            查看 WinGet 版本。

  `winget search vscode`                        按关键词搜索软件。

  `winget search --name "Visual Studio Code"`   按软件名称搜索。

  `winget show 软件ID`                          查看指定软件包的版本、发布者、安装信息等。

  `winget list`                                 列出已识别的已安装应用。

  `winget list --name Python`                   搜索已安装的 Python 应用。

  `winget install 软件ID`                       安装指定软件包。

  `winget install 软件ID --exact`               要求精确匹配软件
                                                ID，降低装错同名软件的风险。

  `winget install 软件ID --version 版本号`      安装指定版本，需软件源支持。

  `winget upgrade`                              查看可更新软件。

  `winget upgrade --all`                        尝试更新所有可更新软件；执行前应检查列表。

  `winget upgrade 软件ID`                       更新指定软件。

  `winget uninstall 软件ID`                     卸载指定软件。

  `winget source list`                          查看软件源。

  `winget source update`                        更新软件源元数据。

  `winget export -o packages.json`              导出软件清单，便于迁移或重装。

  `winget import -i packages.json`              根据软件清单尝试安装应用。

`winget hash 文件路径`                        计算安装包哈希，用于校验。
------------------------------------------------------------------------------------------

## 16.2 PowerShell 模块管理

  -----------------------------------------------------------------------------------------

  命令                                         详细说明

  -------------------------------------------- --------------------------------------------

  `Get-Module -ListAvailable`                  查看本机可用模块。

  `Find-Module 模块名`                         在已配置的 PowerShell 仓库中搜索模块。

  `Install-Module 模块名 -Scope CurrentUser`   为当前用户安装模块，通常不需要管理员权限。

  `Update-Module 模块名`                       更新通过 PowerShellGet 安装的模块。

  `Uninstall-Module 模块名`                    卸载模块。

  `Save-Module 模块名 -Path 目录`              下载并保存模块文件，不直接导入当前会话。

  `Import-Module 模块名`                       导入模块。

  `Get-InstalledModule`                        查看通过 PowerShellGet 管理的已安装模块。

`Get-PSRepository`                           查看 PowerShell 模块仓库配置。
-----------------------------------------------------------------------------------------

模块可能包含可执行代码。安装前应确认模块名称、发布者和来源，不要安装拼写相似的陌生模块。

# 第 17 章：PowerShell 脚本运行、调试和自动化

## 17.1 执行脚本

  命令/写法                                详细说明

  ---------------------------------------- --------------------------------------------------

  `.\script.ps1`                           执行当前目录中的脚本。前面的 `.\` 表示当前目录。
  `& "C:\Scripts\script.ps1"`              使用调用运算符执行指定路径的脚本。
  `& $scriptPath`                          执行变量中保存的脚本路径。
  `pwsh -File script.ps1`                  从外部启动 PowerShell 并执行脚本。
  `pwsh -Command "Get-Date"`               从外部执行一条 PowerShell 命令。
  `Get-ExecutionPolicy`                    查看当前生效的执行策略。
  `Get-ExecutionPolicy -List`              查看不同作用范围的执行策略。
  `Get-AuthenticodeSignature script.ps1`   查看脚本签名。

执行策略是防止意外执行脚本的一层管理机制，不是完整安全边界。不要把陌生脚本设置成可无条件执行。

## 17.2 参数和脚本路径

  语法                   详细说明

  ---------------------- ------------------------------------

  `param(...)`           放在脚本或函数开头，用于声明参数。
  `$args`                获取未绑定到正式参数的参数。
  `$PSScriptRoot`        当前脚本所在目录。
  `$PSCommandPath`       当前脚本文件完整路径。
  `$MyInvocation`        当前命令调用上下文信息。
  `$PSBoundParameters`   当前函数或脚本实际绑定的参数集合。

## 17.3 调试和记录

  命令                     详细说明

  ------------------------ ----------------------------------

  `Set-PSDebug -Trace 1`   开启脚本执行跟踪，显示执行过程。
  `Set-PSDebug -Off`       关闭跟踪。
  `Set-PSBreakpoint`       设置断点。
  `Get-PSBreakpoint`       查看断点。
  `Remove-PSBreakpoint`    删除断点。
  `Disable-PSBreakpoint`   暂时禁用断点。
  `Enable-PSBreakpoint`    启用断点。
  `Start-Transcript`       开始记录终端会话的输入输出。
  `Stop-Transcript`        停止会话记录。
  `Measure-Command {}`     测量代码块执行时间。
  `Trace-Command`          跟踪指定命令的内部处理过程。

## 17.4 常见自动化小脚本

### 批量创建分类文件夹

```powershell
$root = Join-Path $HOME "Desktop\MyTools"
$names = @("System", "Network", "Coding", "Study", "Portable")

New-Item -ItemType Directory -Path $root -Force | Out-Null

foreach ($name in $names) {
    New-Item -ItemType Directory -Path (Join-Path $root $name) -Force |
        Out-Null
}

Write-Output "目录创建完成：$root"
```

### 统计目录文件数量和总大小

```powershell
$files = Get-ChildItem -File -Recurse
$count = ($files | Measure-Object).Count
$bytes = ($files | Measure-Object Length -Sum).Sum

[PSCustomObject]@{
    FileCount = $count
    TotalBytes = $bytes
    TotalMB = [math]::Round($bytes / 1MB, 2)
}
```

### 生成进程 CSV 报告

```powershell
Get-Process |
    Select-Object Name, Id, CPU, WorkingSet64 |
    Sort-Object CPU -Descending |
    Export-Csv "$HOME\Desktop\process-report.csv" -NoTypeInformation -Encoding UTF8
```

# 第 18 章：Git 命令详解

> Git 是独立的版本控制工具。以下命令在 PowerShell 中调用；必须先安装
> Git，并确保 `git` 可被找到。

## 18.1 检查和配置

  --------------------------------------------------------------------------------------------

  命令                                            详细说明

  ----------------------------------------------- --------------------------------------------

  `git --version`                                 显示 Git 版本，确认安装成功。

  `git --help`                                    显示 Git 帮助入口。

  `git config --list`                             查看当前生效的 Git 配置。

  `git config --global user.name "姓名"`          设置全局提交作者名称。

  `git config --global user.email "邮箱"`         设置全局提交邮箱。

  `git config --global core.editor "编辑器"`      设置 Git 默认文本编辑器。

  `git config --global init.defaultBranch main`   设置新仓库默认分支名为 main。

`git config --show-origin --list`               查看配置值及其来源文件，适合排查配置覆盖。
--------------------------------------------------------------------------------------------

## 18.2 创建和获取仓库

  ---------------------------------------------------------------------------------

  命令                                 详细说明

  ------------------------------------ --------------------------------------------

  `git init`                           将当前目录初始化为 Git 仓库，生成 `.git`
                                       目录。

  `git init 项目目录`                  在指定目录创建仓库。

  `git clone 仓库地址`                 将远程仓库复制到本地，包含历史记录。

  `git clone 仓库地址 文件夹名`        克隆到指定目录名称。

  `git clone --depth 1 仓库地址`       浅克隆，只获取较浅的提交历史，节省下载量。

  `git remote -v`                      查看远程仓库名称和地址。

  `git remote add origin 仓库地址`     添加名为 origin 的远程仓库。

  `git remote set-url origin 新地址`   修改远程仓库地址。

`git remote remove origin`           删除远程仓库配置，不会删除本地文件。
---------------------------------------------------------------------------------

## 18.3 查看状态和历史

  -----------------------------------------------------------------------------------

  命令                                           详细说明

  ---------------------------------------------- ------------------------------------

  `git status`                                   查看工作区和暂存区状态。

  `git status -sb`                               以简洁形式显示分支和文件状态。

  `git log`                                      查看提交历史。

  `git log --oneline`                            每个提交用一行显示。

  `git log --graph --oneline --decorate --all`   以图形方式查看分支和提交关系。

  `git show`                                     查看某个提交的详细信息和差异。

  `git show 提交ID`                              查看指定提交。

  `git diff`                                     查看工作区与暂存区之间的差异。

  `git diff --staged`                            查看已暂存但尚未提交的差异。

  `git diff 分支A..分支B`                        比较两个分支的差异。

`git blame 文件名`                             查看文件每一行最后由哪个提交修改。
-----------------------------------------------------------------------------------

## 18.4 暂存和提交

  ----------------------------------------------------------------------------------------------

  命令                                详细说明

  ----------------------------------- ----------------------------------------------------------

  `git add 文件名`                    将指定文件的当前修改放入暂存区。

  `git add .`                         将当前目录下符合规则的修改加入暂存区。执行前先看
                                      `git status`。

  `git add -A`                        将所有路径的新增、修改和删除加入暂存区。

  `git restore --staged 文件名`       将文件从暂存区移出，但保留工作区修改。

  `git commit -m "说明"`              将暂存区内容保存为一次提交。

  `git commit -am "说明"`             对已跟踪文件直接暂存并提交；不会自动包含全新未跟踪文件。

  `git commit --amend`                修改最近一次提交；可能改变提交
                                      ID，已共享的提交要谨慎处理。

  ----------------------------------------------------------------------------------------------

## 18.5 分支

  命令                     详细说明

  ------------------------ ------------------------------------------

  `git branch`             列出本地分支。
  `git branch -a`          列出本地和远程跟踪分支。
  `git branch 新分支`      创建新分支，但不自动切换。
  `git switch 分支名`      切换到已有分支。
  `git switch -c 新分支`   创建并切换到新分支。
  `git merge 分支名`       将指定分支合并到当前分支。
  `git branch -d 分支名`   删除已合并的本地分支。
  `git branch -D 分支名`   强制删除分支；可能丢失未合并工作，慎用。
  `git switch -`           切换回上一个分支。

## 18.6 同步远程仓库

  命令                        详细说明

  --------------------------- --------------------------------------------------------

  `git fetch`                 获取远程更新，但不自动合并到当前分支。
  `git fetch --all`           获取所有远程仓库的更新。
  `git pull`                  获取远程更新并整合到当前分支，默认整合策略取决于配置。
  `git pull --rebase`         获取更新后以变基方式整合本地提交。
  `git push`                  推送当前分支到已配置的远程跟踪分支。
  `git push -u origin main`   首次推送 main，并设置上游分支。
  `git push origin 分支名`    推送指定分支。
  `git push --tags`           推送标签。

## 18.7 撤销和恢复：务必理解差异

  -----------------------------------------------------------------------------------------------------------

  命令                                 详细说明

  ------------------------------------ ----------------------------------------------------------------------

  `git restore 文件名`                 用暂存区或指定来源恢复工作区文件；未保存修改可能丢失。

  `git restore --source=HEAD 文件名`   用 HEAD 提交中的版本恢复文件。

  `git reset 文件名`                   将文件从暂存区移出，保留工作区内容。

  `git reset --soft HEAD~1`            移动当前分支指针到上一个提交，保留暂存区和工作区修改。

  `git reset --mixed HEAD~1`           移动分支指针并重置暂存区，保留工作区修改；通常是默认模式。

  `git reset --hard HEAD~1`            同时重置分支、暂存区和工作区，可能永久丢失未保存修改。不要随意执行。

  `git revert 提交ID`                  创建一个新提交，用反向修改撤销指定提交，适合共享历史。

  `git clean -n`                       预览将被清理的未跟踪文件。

  `git clean -f`                       删除未跟踪文件；不可轻率使用。

`git clean -fd`                      删除未跟踪文件和目录；风险更高。
-----------------------------------------------------------------------------------------------------------

## 18.8 标签和其他维护

  命令                              详细说明

  --------------------------------- ------------------------------------------------------

  `git tag`                         列出标签。
  `git tag v1.0`                    创建轻量标签。
  `git tag -a v1.0 -m "版本 1.0"`   创建附注标签。
  `git show v1.0`                   查看标签指向的对象。
  `git stash`                       暂存当前未提交修改，清理工作区以便切换任务。
  `git stash list`                  查看 stash 列表。
  `git stash pop`                   应用最近 stash 并从列表移除。
  `git stash apply`                 应用 stash，但保留 stash 记录。
  `git stash drop`                  删除指定 stash 记录。
  `git cherry-pick 提交ID`          将某个提交的修改应用到当前分支。
  `git reflog`                      查看 HEAD 和分支引用移动记录，可帮助找回部分误操作。
  `git gc`                          执行仓库对象清理和优化。
  `git fsck`                        检查仓库对象数据库完整性。

# 第 19 章：Python 命令详解

> Python 命令由 Python 解释器和相关工具提供。Windows 上可能同时存在
> `python`、`python3` 和 `py` 启动器，具体取决于安装方式。

## 19.1 检查 Python

  -----------------------------------------------------------------------

  命令                                详细说明

  ----------------------------------- -----------------------------------

  `python --version`                  显示当前 `python`
                                      命令指向的解释器版本。

  `python -V`                         版本查询短写。

  `python`                            进入交互式 Python 解释器。

  `python -c "print('Hello')"`        执行一段短 Python 代码后退出。

  `python -m 模块名`                  以模块方式运行模块。

  `python -m site`                    显示 Python
                                      的站点包目录和路径配置。

  `python -m sysconfig`               查看 Python 构建和安装配置。

  `python -m pip --version`           查看与当前 Python 解释器关联的 pip
                                      版本。

  `py --list`                         查看 Python Launcher 识别到的
                                      Python 安装项，启动器可用时使用。

  `py -3.12`                          请求启动 Python
                                      3.12，前提是已安装该版本。

  `where.exe python`                  查看 PATH 中可找到的 python.exe。

  `Get-Command python -All`           从 PowerShell
                                      角度查看所有同名命令解析结果。

  -----------------------------------------------------------------------

## 19.2 运行脚本

  --------------------------------------------------------------------------------------------

  命令                                详细说明

  ----------------------------------- --------------------------------------------------------

  `python main.py`                    使用默认 Python 解释器运行脚本。

  `py main.py`                        通过 Windows Python Launcher 运行脚本。

  `python -u main.py`                 使用无缓冲输出，适合观察实时日志。

  `python -B main.py`                 不写入 `.pyc` 字节码缓存文件。

  `python -O main.py`                 以优化模式运行，会移除断言语句等调试内容；不应用于依赖
                                      assert 的程序逻辑。

  `python -m http.server 8000`        在当前目录启动简单 HTTP
                                      文件服务器；只用于可信环境，注意暴露范围。

  `python -m json.tool file.json`     格式化并校验 JSON 文件。

  `python -m unittest`                运行 unittest 测试发现流程。

`python -m compileall .`            编译目录中的 Python 源文件为字节码缓存。
--------------------------------------------------------------------------------------------

## 19.3 pip 包管理

建议使用 `python -m pip`，这样可以明确使用当前解释器对应的 pip。

  ----------------------------------------------------------------------------------------

  命令                                          详细说明

  --------------------------------------------- ------------------------------------------

  `python -m pip --version`                     查看 pip 版本和对应安装位置。

  `python -m pip list`                          列出当前环境已安装的 Python 包。

  `python -m pip show 包名`                     查看包版本、安装位置和依赖信息。

  `python -m pip install 包名`                  安装指定包。

  `python -m pip install 包名==版本`            安装指定版本。

  `python -m pip install -U 包名`               更新指定包。

  `python -m pip uninstall 包名`                卸载指定包，会请求确认。

  `python -m pip freeze`                        输出当前环境的精确包版本清单。

  `python -m pip freeze > requirements.txt`     保存依赖清单。

  `python -m pip install -r requirements.txt`   根据依赖清单安装包。

  `python -m pip check`                         检查已安装包之间的依赖冲突。

  `python -m pip cache info`                    查看 pip 缓存信息。

  `python -m pip cache purge`                   清除 pip
                                                缓存；通常不会卸载包，但会删除缓存文件。

  `python -m pip download 包名 -d 目录`         下载包及相关分发文件到指定目录。

`python -m pip wheel 包名 -w 目录`            构建或下载 wheel 文件。
----------------------------------------------------------------------------------------

## 19.4 虚拟环境 venv

  ---------------------------------------------------------------------------------------------

  命令                                       详细说明

  ------------------------------------------ --------------------------------------------------

  `python -m venv .venv`                     在当前项目创建名为 `.venv` 的虚拟环境。

  `.\.venv\Scripts\Activate.ps1`             在 PowerShell 中激活该虚拟环境。

  `deactivate`                               退出当前虚拟环境。

  `.\.venv\Scripts\python.exe --version`     不激活环境，直接调用虚拟环境中的解释器。

  `.\.venv\Scripts\python.exe -m pip list`   查看虚拟环境内安装的包。

`Remove-Item .venv -Recurse`               删除虚拟环境目录；先确认目录确实是可重建的环境。
---------------------------------------------------------------------------------------------

## 19.5 Python 开发工具

  命令                             详细说明

  -------------------------------- ----------------------------------------------------

  `python -m pdb main.py`          使用 Python 内置调试器运行脚本。
  `python -m doctest 文件.py`      执行文档字符串中的 doctest 测试。
  `python -m unittest discover`    自动发现并运行 unittest 测试。
  `python -m pip install pytest`   安装 pytest 测试框架。
  `pytest`                         发现并运行测试。
  `pytest -q`                      安静模式运行测试，减少输出。
  `pytest -k 关键词`               只运行名称匹配关键词的测试。
  `ruff check .`                   使用 Ruff 检查 Python 代码风格和常见问题，需安装。
  `ruff format .`                  使用 Ruff 格式化 Python 代码，需安装。
  `black .`                        使用 Black 格式化 Python 代码，需安装。
  `mypy 文件.py`                   使用 mypy 做静态类型检查，需安装。

# 第 20 章：C 与 C++ 编译工具命令

> C/C++ 没有一个统一的命令。实际使用的命令取决于工具链，例如
> GCC/MinGW-w64、Clang/LLVM、MSVC。以下分开介绍。

## 20.1 GCC / G++（MinGW-w64 等）

  -------------------------------------------------------------------------------------------------

  命令                                       详细说明

  ------------------------------------------ ------------------------------------------------------

  `g++ --version`                            查看 G++ 编译器版本。

  `gcc --version`                            查看 GCC C 编译器版本。

  `g++ -v`                                   显示更详细的编译器配置和搜索路径信息。

  `g++ main.cpp -o main.exe`                 编译 C++ 源文件并生成可执行文件。

  `g++ -std=c++17 main.cpp -o main.exe`      使用 C++17 标准编译。

  `g++ -std=c++20 main.cpp -o main.exe`      使用 C++20 标准编译，需工具链支持。

  `g++ -Wall -Wextra main.cpp -o main.exe`   开启常见警告，帮助发现潜在问题。

  `g++ -Werror main.cpp -o main.exe`         将警告视为错误；适合严格项目，不建议初学时盲目启用。

  `g++ -O0 -g main.cpp -o main.exe`          关闭常规优化并生成调试信息，便于调试。

  `g++ -O2 main.cpp -o main.exe`             开启常用优化级别，适合发布或性能测试。

  `g++ -c main.cpp -o main.o`                只编译为目标文件，不进行最终链接。

  `g++ main.o other.o -o app.exe`            将多个目标文件链接成程序。

  `g++ main.cpp -I include -o app.exe`       添加头文件搜索目录。

  `g++ main.cpp -L lib -lmylib -o app.exe`   添加库搜索目录并链接指定库；库名称和平台规则需匹配。

  `g++ -E main.cpp`                          只执行预处理阶段。

  `g++ -S main.cpp`                          编译为汇编文本。

  `g++ -fsyntax-only main.cpp`               只检查语法和语义，不生成可执行文件。

  `g++ -DDEBUG main.cpp`                     定义预处理宏 DEBUG。

`g++ -pthread main.cpp -o app.exe`         在支持该参数的平台/工具链中启用线程编译与链接选项。
-------------------------------------------------------------------------------------------------

### 常见 GCC/G++ 选项

  选项           作用

  -------------- ------------------------------------

  `-std=c++17`   选择 C++17 语言标准。
  `-std=c++20`   选择 C++20 语言标准。
  `-Wall`        启用一组常见警告。
  `-Wextra`      启用额外警告。
  `-Wpedantic`   对不符合标准的扩展行为给出警告。
  `-O0`          不做常规优化。
  `-O1`          较低级别优化。
  `-O2`          常用优化级别。
  `-O3`          更积极的优化，未必总能让程序更快。
  `-g`           生成调试信息。
  `-c`           编译但不链接。
  `-I目录`       添加头文件搜索目录。
  `-L目录`       添加库文件搜索目录。
  `-l库名`       链接指定库。
  `-o 文件`      指定输出文件名。
  `-D宏名`       定义预处理宏。
  `-U宏名`       取消预处理宏定义。
  `-E`           只运行预处理器。
  `-S`           输出汇编文件。

## 20.2 Clang / LLVM

  --------------------------------------------------------------------------------------------------

  命令                                          详细说明

  --------------------------------------------- ----------------------------------------------------

  `clang --version`                             查看 Clang C 编译器版本。

  `clang++ --version`                           查看 Clang C++ 编译器版本。

  `clang++ main.cpp -o app.exe`                 使用 Clang 编译 C++ 程序。

  `clang++ -std=c++20 main.cpp -o app.exe`      指定 C++20 标准。

  `clang++ -Wall -Wextra main.cpp -o app.exe`   开启常见警告。

  `clang++ -g main.cpp -o app.exe`              生成调试信息。

  `clang-format --version`                      查看代码格式化工具版本。

  `clang-format -i main.cpp`                    按配置格式化源文件并原地修改文件。

  `clang-tidy --version`                        查看 C/C++ 静态分析工具版本。

`clang-tidy main.cpp --`                      对源文件执行静态分析；复杂项目通常需要编译数据库。
--------------------------------------------------------------------------------------------------

## 20.3 MSVC（Visual C++）

MSVC 命令通常在"Developer PowerShell for Visual Studio"或已加载 Visual
Studio 编译环境的终端中使用。

  ----------------------------------------------------------------------------

  命令                                详细说明

  ----------------------------------- ----------------------------------------

  `cl`                                启动 MSVC C/C++
                                      编译器；不带参数时通常显示版本和用法。

  `cl /?`                             查看 MSVC 编译器帮助。

  `cl /EHsc main.cpp`                 编译并链接简单 C++ 程序，启用标准 C++
                                      异常处理模型。

  `cl /std:c++17 main.cpp`            使用 C++17 标准。

  `cl /std:c++20 main.cpp`            使用 C++20 标准，需对应工具集支持。

  `cl /W4 main.cpp`                   启用较高等级警告。

  `cl /WX main.cpp`                   将警告视为错误。

  `cl /Zi main.cpp`                   生成调试信息。

  `cl /O2 main.cpp`                   开启常见优化。

  `cl /c main.cpp`                    只编译，不链接。

  `link`                              调用 MSVC 链接器；一般由 `cl` 自动调用。

  `dumpbin /headers app.exe`          查看 PE 文件头信息。

`dumpbin /dependents app.exe`       查看程序依赖的 DLL。
----------------------------------------------------------------------------

## 20.4 在 PowerShell 中编译和运行 C++

```powershell
# 查看编译器
g++ --version

# 编译 C++17 程序
g++ -std=c++17 -O2 -Wall -Wextra main.cpp -o main.exe

# 运行当前目录中的程序
.\main.exe

# 查看退出码
$LASTEXITCODE
```

PowerShell 不会默认从当前目录直接解析程序名，因此通常要写 `.\main.exe`。

## 20.5 C++ 调试和代码检查

  --------------------------------------------------------------------------------

  工具命令                                     详细说明

  -------------------------------------------- -----------------------------------

  `gdb --version`                              查看 GNU 调试器版本。

  `gdb .\main.exe`                             在 GDB 中调试程序。

  `gdb --args .\main.exe 参数`                 带命令行参数启动调试器。

  `gdb -q .\main.exe`                          安静模式启动 GDB。

  `valgrind --version`                         查看 Valgrind 版本；Windows
                                               原生环境支持有限，常在 Linux/WSL
                                               使用。

  `cppcheck --version`                         查看 C/C++ 静态分析工具版本。

`cppcheck --enable=warning,style main.cpp`   对源文件进行指定类别的静态检查。
--------------------------------------------------------------------------------

# 第 21 章：CMake、Ninja 和构建系统

## 21.1 CMake

  ---------------------------------------------------------------------------------------

  命令                                               详细说明

  -------------------------------------------------- ------------------------------------

  `cmake --version`                                  查看 CMake 版本。

  `cmake -S . -B build`                              指定源码目录为当前目录、构建目录为
                                                     build，生成构建系统文件。

  `cmake --build build`                              使用生成的构建系统编译项目。

  `cmake --build build --config Release`             构建 Release 配置，常用于 Visual
                                                     Studio 等多配置生成器。

  `cmake --build build --config Debug`               构建 Debug 配置。

  `cmake -S . -B build -G Ninja`                     使用 Ninja 作为构建生成器。

  `cmake -S . -B build -DCMAKE_BUILD_TYPE=Release`   为单配置生成器设置 Release
                                                     构建类型。

  `cmake --install build`                            安装构建产物到配置的安装位置。

  `cmake --build build --target clean`               清理指定构建系统中的目标文件。

  `cmake --list-presets`                             列出项目定义的 CMake
                                                     Presets，需版本支持。

  ---------------------------------------------------------------------------------------

## 21.2 Ninja

  命令                          详细说明

  ----------------------------- ---------------------------------------------

  `ninja --version`             查看 Ninja 版本。
  `ninja`                       在当前目录读取 build.ninja 并构建默认目标。
  `ninja -C build`              切换到 build 目录执行构建。
  `ninja -C build -v`           显示详细编译命令。
  `ninja -C build -t targets`   列出构建目标。
  `ninja -C build -t clean`     清理构建产物。

## 21.3 Make

  命令               详细说明

  ------------------ ---------------------------------------

  `make --version`   查看 GNU Make 版本。
  `make`             根据当前目录 Makefile 构建默认目标。
  `make all`         构建 all 目标，前提是项目定义该目标。
  `make clean`       执行项目定义的 clean 目标。
  `make -j4`         使用最多 4 个并行任务。
  `make -n`          只打印将执行的命令，不实际运行。
  `make 目标名`      构建指定目标。

# 第 22 章：Node.js、npm 和前端工具

## 22.1 Node.js

  ------------------------------------------------------------------------------------------

  命令                                详细说明

  ----------------------------------- ------------------------------------------------------

  `node --version`                    查看 Node.js 版本。

  `node -v`                           版本查询短写。

  `node`                              进入 Node.js 交互式 REPL。

  `node app.js`                       使用 Node.js 运行 JavaScript 文件。

  `node -e "console.log('Hello')"`    执行一段命令行 JavaScript。

  `node --check app.js`               检查 JavaScript 语法，不执行程序。

`node --inspect app.js`             启动调试接口；仅在可信本机环境中使用并注意端口暴露。
------------------------------------------------------------------------------------------

## 22.2 npm

  ------------------------------------------------------------------------------

  命令                                详细说明

  ----------------------------------- ------------------------------------------

  `npm --version`                     查看 npm 版本。

  `npm init`                          交互式创建 package.json。

  `npm init -y`                       使用默认值快速创建 package.json。

  `npm install`                       根据 package.json 安装项目依赖。

  `npm install 包名`                  安装包并记录为项目依赖，具体保存行为受 npm
                                      版本和参数影响。

  `npm install -D 包名`               安装开发依赖。

  `npm install -g 包名`               全局安装包，可能需要权限并影响全局环境。

  `npm uninstall 包名`                卸载项目依赖。

  `npm update`                        更新符合版本范围的依赖。

  `npm list`                          查看项目依赖树。

  `npm list -g --depth=0`             查看全局安装的顶层包。

  `npm run`                           列出 package.json 中可运行的脚本。

  `npm run dev`                       运行项目定义的 dev 脚本。

  `npm run build`                     运行项目定义的 build 脚本。

  `npm test`                          运行项目定义的测试脚本。

  `npm audit`                         检查依赖中已知安全公告。

  `npm outdated`                      查看过期依赖。

`npm cache verify`                  校验 npm 缓存。
------------------------------------------------------------------------------

## 22.3 常见前端工具

  ------------------------------------------------------------------------------------------------

  命令                                详细说明

  ----------------------------------- ------------------------------------------------------------

  `npx 工具名`                        从本地依赖或 npm 包执行工具；运行前确认包名和来源。

  `vite`                              启动 Vite 命令行工具，需项目安装。

  `npx vite`                          通过 npx 运行 Vite。

  `npx eslint .`                      使用 ESLint 检查项目 JavaScript/TypeScript 代码。

  `npx prettier --write .`            使用 Prettier
                                      格式化项目文件；应先配置忽略文件，避免修改不应处理的内容。

  `tsc --version`                     查看 TypeScript 编译器版本。

  `tsc --noEmit`                      进行 TypeScript 类型检查但不生成输出文件。

`tsc`                               按 tsconfig.json 编译 TypeScript 项目。
------------------------------------------------------------------------------------------------

# 第 23 章：Java、JDK、Maven 和 Gradle

## 23.1 Java 基础

  ----------------------------------------------------------------------------

  命令                                     详细说明

  ---------------------------------------- -----------------------------------

  `java -version`                          查看 Java 运行时版本。

  `javac -version`                         查看 Java 编译器版本。

  `java Main`                              运行类路径中可找到的 Main
                                           类，需满足类路径和类名要求。

  `java -jar app.jar`                      运行可执行 JAR 文件。

  `javac Main.java`                        编译 Java 源文件。

  `javac -d out Main.java`                 将编译后的 class 文件输出到 out
                                           目录。

  `jshell`                                 启动 Java 交互式 shell，需 JDK
                                           版本支持。

  `javadoc`                                根据 Java 源代码注释生成 API 文档。

  `jar --version`                          查看 JAR 工具版本。

`jar --create --file app.jar -C out .`   从 out 目录内容创建 JAR 文件。
----------------------------------------------------------------------------

## 23.2 Maven

  命令                        详细说明

  --------------------------- --------------------------------------

  `mvn -version`              查看 Maven 和 Java 环境信息。
  `mvn archetype:generate`    使用项目原型生成项目，通常为交互式。
  `mvn compile`               编译项目主代码。
  `mvn test`                  编译并运行测试。
  `mvn package`               打包项目产物。
  `mvn clean`                 删除项目构建输出目录。
  `mvn clean package`         先清理，再打包。
  `mvn install`               将构建产物安装到本机 Maven 仓库。
  `mvn dependency:tree`       显示依赖树。
  `mvn -DskipTests package`   打包但跳过测试执行；不代表测试通过。

## 23.3 Gradle

  命令                              详细说明

  --------------------------------- ------------------------------------------------

  `gradle --version`                查看 Gradle 版本。
  `gradle tasks`                    列出项目任务。
  `gradle build`                    执行项目构建任务。
  `gradle test`                     执行测试任务。
  `gradle clean`                    执行清理任务。
  `gradle run`                      执行应用运行任务，项目需配置。
  `gradle --refresh-dependencies`   重新检查并刷新依赖缓存。
  `.\gradlew build`                 使用项目自带 Gradle Wrapper 构建，通常更推荐。
  `.\gradlew test`                  使用 Wrapper 执行测试。
  `.\gradlew tasks`                 使用 Wrapper 查看任务列表。

# 第 24 章：SSH、SCP、curl 和网络开发工具

## 24.1 SSH

  ------------------------------------------------------------------------------------------

  命令                                详细说明

  ----------------------------------- ------------------------------------------------------

  `ssh -V`                            查看 OpenSSH 客户端版本。

  `ssh 用户名@主机`                   连接远程 SSH 服务器。

  `ssh -p 2222 用户名@主机`           指定远程 SSH 端口。

  `ssh -i 私钥文件 用户名@主机`       指定身份私钥文件。

  `ssh -v 用户名@主机`                显示连接调试信息。

  `ssh-keygen`                        生成 SSH 密钥对。

  `ssh-add -l`                        查看 ssh-agent 当前加载的密钥。

  `ssh-add 私钥文件`                  将密钥添加到 ssh-agent；应保护私钥文件。

`ssh-keyscan 主机`                  获取远程主机公钥信息；获取结果仍需通过可信渠道核验。
------------------------------------------------------------------------------------------

## 24.2 SCP / SFTP

  命令                                  详细说明

  ------------------------------------- --------------------------------

  `scp file.txt user@host:/path/`       将本地文件复制到远程主机。
  `scp user@host:/path/file.txt .`      从远程主机下载文件到当前目录。
  `scp -r Folder user@host:/path/`      递归复制目录。
  `scp -P 2222 file user@host:/path/`   使用指定 SSH 端口传输。
  `sftp user@host`                      启动交互式 SFTP 客户端。
  `sftp -P 2222 user@host`              使用指定端口连接 SFTP。

## 24.3 curl

  -------------------------------------------------------------------------------------------------------------------------------------------

  命令                                                                 详细说明

  -------------------------------------------------------------------- ----------------------------------------------------------------------

  `curl.exe --version`                                                 查看 curl 版本和支持协议。

  `curl.exe URL`                                                       发起 GET 请求并输出响应正文。

  `curl.exe -I URL`                                                    只请求响应头，常用于查看 HTTP 状态和服务器头信息。

  `curl.exe -L URL`                                                    自动跟随 HTTP 重定向。

  `curl.exe -o file.zip URL`                                           将响应内容保存到指定文件。

  `curl.exe -O URL`                                                    按 URL 中的文件名保存下载内容。

  `curl.exe -f URL`                                                    HTTP 错误状态时返回失败状态，便于脚本判断。

  `curl.exe -sS URL`                                                   静默减少进度信息，但仍显示错误。

  `curl.exe -v URL`                                                    显示详细连接和请求过程；日志可能包含敏感请求信息，不要公开完整日志。

  `curl.exe -H "Accept: application/json" URL`                         添加 HTTP 请求头。

  `curl.exe -X POST URL`                                               指定 HTTP 方法；POST 数据通常还需 `-d`。

  `curl.exe -d "a=1" URL`                                              发送请求数据；具体 Content-Type 需按服务端要求设置。

`curl.exe -d "@data.json" -H "Content-Type: application/json" URL`   从文件发送 JSON 请求体。
-------------------------------------------------------------------------------------------------------------------------------------------

## 24.4 PowerShell HTTP 命令

  -------------------------------------------------------------------------------------------

  命令                                                    详细说明

  ------------------------------------------------------- -----------------------------------

  `Invoke-WebRequest -Uri URL`                            发送 HTTP 请求并返回响应对象。

  `Invoke-WebRequest -Uri URL -OutFile file.zip`          将响应内容保存到文件。

  `Invoke-RestMethod -Uri URL`                            请求 API 并自动解析常见结构化响应。

  `Invoke-RestMethod -Method Get -Uri URL`                显式指定 GET 方法。

  `Invoke-RestMethod -Method Post -Uri URL -Body $body`   发送 POST
                                                          请求；请求头和数据格式要符合 API
                                                          要求。

`ConvertTo-Json -InputObject $data -Depth 10`           将请求对象转换成 JSON 字符串。
-------------------------------------------------------------------------------------------

# 第 25 章：压缩、校验和文件同步工具

## 25.1 7-Zip（安装后提供 7z.exe）

  命令                         详细说明

  ---------------------------- -------------------------------------------------

  `7z`                         显示 7-Zip 命令行帮助，需可执行文件在 PATH 中。
  `7z a archive.7z Folder`     将文件或目录添加到压缩包。
  `7z a archive.zip *.txt`     将匹配的文本文件添加到 ZIP 压缩包。
  `7z x archive.7z`            解压并保留压缩包内部目录结构。
  `7z e archive.7z`            解压文件，但不保留内部目录结构。
  `7z l archive.7z`            列出压缩包内容，不实际解压。
  `7z t archive.7z`            测试压缩包完整性。
  `7z d archive.7z file.txt`   从压缩包中删除指定条目。
  `7z rn archive.7z old new`   在压缩包中重命名条目，具体语法依版本。

## 25.2 哈希和文件完整性

  --------------------------------------------------------------------------------

  命令                                        详细说明

  ------------------------------------------- ------------------------------------

  `Get-FileHash file.zip`                     计算文件 SHA256 哈希。

  `Get-FileHash file.zip -Algorithm SHA256`   显式指定 SHA256。

  `Get-FileHash file.zip -Algorithm SHA512`   使用 SHA512。

  `certutil -hashfile file.zip SHA256`        使用 Windows 证书工具计算 SHA256。

`7z t file.7z`                              测试压缩包内部数据是否可正常读取。
--------------------------------------------------------------------------------

哈希值只能用于与可信来源提供的校验值比较；"算出了哈希"本身不代表文件安全。

## 25.3 Robocopy（Windows 文件复制工具）

Robocopy 是 Windows 提供的外部文件复制工具，PowerShell 可以调用它。

  ------------------------------------------------------------------------------------------------

  命令                                详细说明

  ----------------------------------- ------------------------------------------------------------

  `robocopy 源目录 目标目录`          复制目录内容，默认包含常见文件属性。

  `robocopy 源 目标 /E`               复制所有子目录，包括空目录。

  `robocopy 源 目标 /Z`               使用可重启模式复制，适合不稳定连接。

  `robocopy 源 目标 /MT:8`            使用多线程复制，线程数可调整。

  `robocopy 源 目标 /L`               只列出将执行的操作，不实际复制或删除。

  `robocopy 源 目标 /R:2 /W:2`        失败时最多重试 2 次，每次等待 2 秒。

  `robocopy 源 目标 /LOG:copy.log`    将运行日志写入文件。

`robocopy 源 目标 /MIR`             镜像源目录到目标目录，目标中多余文件可能被删除，风险很高。
------------------------------------------------------------------------------------------------

**特别提醒：** 第一次使用 Robocopy，先使用 `/L`
预览；不要在不了解差异时使用 `/MIR`。

# 第 26 章：常见开发命令组合

## 26.1 C++ 项目：编译、运行、检查

```powershell
# 查看编译器
g++ --version

# 编译 C++17 程序
g++ -std=c++17 -O2 -Wall -Wextra main.cpp -o main.exe

# 运行
.\main.exe

# 查看退出码
$LASTEXITCODE
```

## 26.2 Python 项目：创建隔离环境

```powershell
# 创建项目目录
New-Item -ItemType Directory -Force .\PythonDemo | Out-Null
Set-Location .\PythonDemo

# 创建虚拟环境
python -m venv .venv

# 激活
.\.venv\Scripts\Activate.ps1

# 更新 pip
python -m pip install --upgrade pip

# 安装依赖
python -m pip install requests

# 导出依赖
python -m pip freeze | Set-Content requirements.txt
```

## 26.3 Git 项目：初始化并提交

```powershell
git init
git status
git add .
git status
git commit -m "Initial commit"
```

提交前务必检查 `git status` 和差异，避免把密码、API
Key、个人文件或大型临时文件提交进仓库。

## 26.4 Node.js 项目

```powershell
node --version
npm --version
npm init -y
npm install
npm run
```

`npm run` 会显示项目实际定义了哪些脚本；不要假定每个项目都有 `dev` 或
`build` 脚本。

## 26.5 项目目录快速检查

```powershell
Get-ChildItem -Force
Get-ChildItem -Directory
Get-ChildItem -File
Get-ChildItem -File -Recurse |
    Sort-Object Length -Descending |
    Select-Object -First 20 FullName, Length
```

# 第 27 章：常见错误与排查

## 27.1 "无法将某某项识别为 cmdlet、函数、脚本文件或可运行程序"

常见原因：

1. 软件没有安装。
2. 软件安装了，但其目录没有加入 PATH。
3. 当前终端是在修改 PATH 之前打开的。
4. 命令名称拼写错误。
5. 当前命令其实是某个模块提供的，但模块未安装或未导入。

排查步骤：

```powershell
Get-Command git -All
where.exe git
$env:PATH -split ';'
```

## 27.2 "脚本无法运行 / 执行策略阻止"

先查询：

```powershell
Get-ExecutionPolicy -List
Get-AuthenticodeSignature .\script.ps1
```

确认脚本来源、内容和签名。不要直接把执行策略改为无限制，也不要对未知脚本使用绕过策略的启动参数。

## 27.3 找不到 Python 或使用了错误版本

```powershell
Get-Command python -All
where.exe python
python --version
py --list
python -m pip --version
```

优先使用 `python -m pip`，避免 pip 与 Python 解释器不匹配。

## 27.4 找不到 g++

```powershell
Get-Command g++ -All
where.exe g++
g++ --version
$env:PATH -split ';'
```

确认 MinGW-w64、MSYS2 或其他 GCC 工具链已安装，并且正确的 `bin` 目录位于
PATH 中。

## 27.5 进程无法结束

```powershell
Get-Process -Name 程序名
Get-Process -Id 进程ID
```

先确认 PID
和程序名称。系统关键进程、服务宿主进程或其他用户的进程可能受到权限保护。不要为了结束一个不明进程而盲目使用管理员权限。

## 27.6 管道结果和预期不一致

```powershell
命令 | Get-Member
命令 | Format-List *
```

先确认输出对象的类型和属性，再编写 `Where-Object` 或 `Sort-Object`
条件。

# 第 28 章：安全使用规范

1. **不要盲目复制命令。** 先理解命令作用、参数、当前目录和目标路径。
2. **管理员权限要克制。** 只有确实需要系统级操作时才提升权限。
3. **删除前先预览。** PowerShell 支持 `-WhatIf` 的命令可先使用
   `-WhatIf` 检查影响。
4. **磁盘操作先备份。**
   分区、格式化、清理卷和修改存储布局都可能造成数据损失。
5. **不要随意关闭安全功能。**
   Defender、防火墙、系统服务和更新组件都可能影响系统安全与稳定。
6. **不要运行来历不明的脚本。** `.ps1`、`.bat`、`.cmd`、`.exe`
   都可能执行高影响操作。
7. **保护密钥。** Git 凭据、SSH 私钥、API Key
   和访问令牌不要写入公开仓库或截图。
8. **注意外部程序参数。**
   `git reset --hard`、`git clean -f`、`robocopy /MIR`
   等命令有数据丢失风险。
9. **先查询后修改。**
   服务、注册表、账户、权限和防火墙操作都应先读取当前状态。
10. **区分 PowerShell 和第三方命令。** `Get-Process` 是 PowerShell
    Cmdlet；`git`、`python`、`g++` 是外部工具。
11. **注意版本差异。** Windows PowerShell 5.1 与 PowerShell 7+
    的模块、默认编码、参数和兼容性可能不同。
12. **对陌生命令先查帮助。** PowerShell 使用
    `Get-Help 命令名 -Full`；外部程序通常使用 `--help`、`-h` 或
    `/?`，具体取决于工具。

# 附录 A：PowerShell 常见别名

别名是缩写，不是另一套独立命令。为方便阅读，正式脚本建议优先使用完整命令名。

  别名        对应命令           作用

  ----------- ------------------ --------------------

  `ls`        `Get-ChildItem`    列出目录
  `dir`       `Get-ChildItem`    列出目录
  `gci`       `Get-ChildItem`    列出目录
  `cd`        `Set-Location`     切换目录
  `sl`        `Set-Location`     切换目录
  `pwd`       `Get-Location`     查看当前目录
  `gl`        `Get-Location`     查看当前目录
  `cat`       `Get-Content`      读取文件
  `gc`        `Get-Content`      读取文件
  `type`      `Get-Content`      读取文件
  `cp`        `Copy-Item`        复制项目
  `copy`      `Copy-Item`        复制项目
  `cpi`       `Copy-Item`        复制项目
  `mv`        `Move-Item`        移动项目
  `move`      `Move-Item`        移动项目
  `mi`        `Move-Item`        移动项目
  `rm`        `Remove-Item`      删除项目
  `del`       `Remove-Item`      删除项目
  `erase`     `Remove-Item`      删除项目
  `ri`        `Remove-Item`      删除项目
  `ni`        `New-Item`         新建项目
  `ps`        `Get-Process`      查看进程
  `gps`       `Get-Process`      查看进程
  `kill`      `Stop-Process`     结束进程
  `spps`      `Stop-Process`     结束进程
  `gsv`       `Get-Service`      查看服务
  `sls`       `Select-String`    搜索文本
  `sort`      `Sort-Object`      排序
  `select`    `Select-Object`    选择对象
  `where`     `Where-Object`     筛选对象
  `%`         `ForEach-Object`   对管道对象逐个处理
  `?`         `Where-Object`     筛选对象
  `measure`   `Measure-Object`   统计对象
  `gm`        `Get-Member`       查看对象成员
  `man`       `help`             查看帮助入口
  `h`         `Get-History`      查看历史
  `history`   `Get-History`      查看历史
  `sleep`     `Start-Sleep`      暂停
  `cls`       `Clear-Host`       清屏
  `echo`      `Write-Output`     输出对象

注意：PowerShell 别名可能与其他 shell 或外部程序同名。特别是
`where`：PowerShell 中通常是 `Where-Object` 的别名；Windows
的可执行查找程序应明确调用 `where.exe`。

# 附录 B：常见特殊变量

  变量                  详细说明

  --------------------- ------------------------------------------------

  `$PSVersionTable`     当前 PowerShell 版本和运行环境信息。
  `$PSHOME`             PowerShell 安装目录。
  `$HOME`               当前用户主目录。
  `$PWD`                当前工作目录对象。
  `$Host`               当前宿主对象。
  `$PROFILE`            当前用户和宿主对应的 PowerShell 配置文件路径。
  `$PSScriptRoot`       当前脚本所在目录。
  `$PSCommandPath`      当前脚本路径。
  `$args`               未绑定到正式参数的参数集合。
  `$_`                  管道当前对象；也称 `$PSItem`。
  `$?`                  上一条命令是否成功。
  `$LASTEXITCODE`       最近一次外部程序的退出码。
  `$Error`              当前会话的错误记录集合。
  `$null`               空值。
  `$true`               布尔真。
  `$false`              布尔假。
  `$env:PATH`           当前进程的 PATH 环境变量。
  `$env:TEMP`           当前进程可见的临时目录环境变量。
  `$env:USERPROFILE`    用户配置目录。
  `$env:COMPUTERNAME`   计算机名称。

# 附录 C：学习顺序建议

## 初级：先熟悉日常操作

1. `Get-Location`
2. `Set-Location`
3. `Get-ChildItem`
4. `New-Item`
5. `Copy-Item`
6. `Move-Item`
7. `Rename-Item`
8. `Get-Content`
9. `Set-Content`
10. `Get-Help`

## 中级：掌握对象和系统查询

1. `Get-Command`
2. `Get-Member`
3. `Where-Object`
4. `Select-Object`
5. `Sort-Object`
6. `Group-Object`
7. `Measure-Object`
8. `Get-Process`
9. `Get-Service`
10. `Get-CimInstance`

## 高级：脚本与自动化

1. 变量、数组和哈希表
2. 条件判断和循环
3. 函数与参数
4. 管道对象处理
5. 错误处理
6. 模块管理
7. 计划任务
8. 文件批量处理
9. 网络状态采集
10. 脚本日志和调试

## 开发工具学习

1. Git：仓库、提交、分支、远程同步。
2. Python：解释器、虚拟环境、pip、测试。
3. C++：编译器、标准版本、警告、调试。
4. CMake/Ninja：项目构建和多目标管理。
5. Node.js/npm：前端项目依赖和脚本。
6. Java/Maven/Gradle：JDK、编译、测试和打包。
7. SSH/curl：远程开发和 HTTP/API 调试。

------------------------------------------------------------------------

**文档结束**

这份手册按"PowerShell 本体 + Windows 管理模块 +
第三方主流开发工具"组织。遇到未收录的命令，先用 `Get-Command 关键词`
搜索；查某个 PowerShell 命令时，使用
`Get-Help 命令名 -Full`；查外部程序时，使用该工具自己的帮助参数。
