# Python 从入门到精通完全教程（零基础小白超详细版）

> **适合人群**：完全没有编程经验的零基础新手、希望系统夯实基础的初学者、想用 Python 做自动化或数据分析的职场人。
> **学习目标**：从“计算机如何看懂代码”讲起，手把手带你完成环境搭建、命令行与虚拟环境管理、核心语法、四大内置容器、函数与作用域、面向对象编程、文件与异常处理、常用标准库、进阶特性，最终独立完成综合实战项目。

---

## 目录概览

- 第 1 章：零基础认识 Python 与环境搭建
- 第 2 章：Python 命令行、`pip` 与 `venv` 虚拟环境全攻略
- 第 3 章：变量、核心数据类型与字符串全解
- 第 4 章：运算符与流程控制（判断、循环与推导式）
- 第 5 章：四大内置数据结构与深浅拷贝
- 第 6 章：函数、作用域（LEGB）与模块化编程
- 第 7 章：面向对象编程（OOP）从概念到精通
- 第 8 章：文件读写、异常处理与高频标准库
- 第 9 章：进阶精通特性、十大避坑指南与综合实战项目

---

## 第 1 章：零基础认识 Python 与环境搭建

### 1.1 编程是什么？为什么首选 Python？
计算机本质上是一个只认识 `0` 和 `1` 的机器，而**编程语言**就是人类和计算机沟通的“翻译桥梁”。
- **编译型语言（如 C++）**：写完一整本书的代码后，必须先用编译器全部翻译成机器码，再运行。速度极快，但学习门槛较高。
- **解释型语言（如 Python）**：像“同声传译”，解释器读一行代码就立刻执行一行。写起来极其直观，开发效率极高。

Python 的核心优势：
1. **语法极简**：没有繁琐的大括号 `{}` 和分号 `;`，读起来像英语句子。
2. **电池自带（Batteries Included）**：自带海量官方标准库，读写文件、处理时间、发网络请求开箱即用。
3. **应用无所不能**：AI 人工智能、数据分析、爬虫、自动化办公、网站后端（Django/FastAPI）、运维脚本全都能做。

### 1.2 安装 Python（推荐 Python 3.11 / 3.12+）

> **注意**：Python 2 已于 2020 年彻底停止维护，新手**只学 Python 3** 即可。

1. **Windows 用户安装步骤**：
   - 访问 [Python 官网下载页](https://www.python.org/downloads/)，点击黄色大按钮下载最新稳定版安装包。
   - 双击运行安装包，**最最关键的一步**：在安装界面底部务必勾选 **`Add python.exe to PATH`**（把 Python 加入系统环境变量），然后再点击 **Install Now**。
   - **为什么必须勾选？** 如果不勾选，你在终端里输入 `python` 时，系统会提示“'python' 不是内部或外部命令”。
   - **Windows 多版本神器 `py` 启动器**：Windows 安装 Python 时会自动附带一个 `py.exe`。如果你电脑同时装了 Python 3.10 和 3.12，可以用 `py -3.10` 或 `py -3.12` 精准切换版本。

2. **macOS 用户安装步骤**：
   - 方式一：官网下载 `.pkg` 安装包双击安装。
   - 方式二（推荐）：如果安装了 Homebrew，在终端运行 `brew install python`。
   - 注意：macOS 上通常使用 `python3` 和 `pip3` 命令。

3. **Linux（Ubuntu / Debian）用户**：
   ```bash
   sudo apt update
   sudo apt install -y python3 python3-pip python3-venv
   ```

**验证安装是否成功**：
打开终端（Windows 按 `Win + R` 输入 `cmd` 或打开 PowerShell；macOS 打开“终端”），输入：

```bash
python --version
# macOS / Linux 若提示找不到 python，则输入：
python3 --version
```

看到输出类似 `Python 3.12.x`，说明安装成功！

### 1.3 选择代码编辑器与运行第一个程序
不要用 Windows 自带的记事本写代码（会遇到编码和缩进灾难）！推荐：
- **VS Code**（免费、轻量、全能，安装官方 `Python` 扩展即可）。
- **PyCharm Community Edition**（免费社区版，专为 Python 打造，开箱即用）。

**运行 Python 的三种方式**：
1. **交互式模式（REPL）**：在终端直接输入 `python` 回车，看到 `>>>` 提示符后输入 `print(1 + 2)` 回车立刻出结果。适合临时算个账或测试一两行代码，输入 `exit()` 退出。
2. **脚本文件模式（最常用）**：新建文件 `hello.py`，写入：
   ```python
   print("你好，Python！这是我的第一行代码。")
   ```
   在终端进入该文件所在目录，运行：`python hello.py`。
3. **IDE 一键运行**：在 VS Code 或 PyCharm 右上角点击三角形运行按钮。

---

## 第 2 章：Python 命令行、`pip` 与 `venv` 虚拟环境全攻略

学会这些终端命令，你就能独立解决 90% 的“找不到模块”、“版本冲突”和“装包失败”问题。

### 2.1 `python` 常用命令行参数速查

| 命令 | 作用说明 | 典型使用场景 |
| :--- | :--- | :--- |
| `python` | 进入交互式命令行（REPL） | 临时测试语法、做计算器 |
| `python app.py` | 运行指定的 `.py` 脚本文件 | 日常执行程序 |
| `python app.py arg1 arg2` | 运行脚本并传入命令行参数 | 在脚本内通过 `sys.argv` 读取参数 |
| `python -V` 或 `--version` | 查看当前 Python 版本号 | 排查版本是否符合项目要求 |
| `python -c "代码"` | 直接在命令行执行一段单行代码 | 快速查看路径：`python -c "import sys; print(sys.executable)"` |
| `python -i app.py` | 运行完脚本后**不退出**，直接进入交互模式 | 调试程序！运行完可以直接在 `>>>` 里查看变量的值 |
| `python -m 模块名` | 把标准库或第三方库当作脚本运行 | `python -m pip install ...`、`python -m venv .venv` |
| `python -m http.server 8000` | 在当前文件夹一键开启本地网页服务器 | 局域网传文件、预览本地网页（浏览器访问 `http://localhost:8000`） |
| `python -m json.tool a.json` | 格式化并校验 JSON 文件 | 把挤成一行的 JSON 漂亮地排版打印 |

### 2.2 `pip` 包管理工具全套命令
`pip` 是 Python 的官方“应用商店”，用来安装别人写好的第三方库（如爬虫用 `requests`、数据分析用 `pandas`、画图用 `matplotlib`）。

```bash
# 1. 查看 pip 版本与当前已安装的所有库
pip --version
pip list

# 2. 查看某个已安装库的详细信息（版本、安装位置、依赖谁）
pip show requests

# 3. 安装库
pip install requests              # 安装最新版
pip install pandas==2.2.0         # 安装指定版本
pip install "requests>=2.28,<3.0" # 安装版本区间

# 4. 升级与卸载库
pip install --upgrade requests    # 升级库（可简写为 -U）
pip install -U pip                # 升级 pip 自身
pip uninstall requests            # 卸载库（加 -y 可跳过确认）

# 5. 导出与批量还原项目依赖（团队协作核心！）
pip freeze > requirements.txt     # 把当前环境的所有库及精确版本导出到清单文件
pip install -r requirements.txt   # 拿到别人的项目后，一条命令装齐所有依赖

# 6. 国内下载慢/超时？使用国内镜像源极速安装
pip install requests -i https://pypi.tuna.tsinghua.edu.cn/simple

# 7. 永久配置清华镜像源（配置一次，以后直接 pip install 就飞快）
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

> **黄金避坑习惯**：如果你电脑里装了不止一个 Python，千万别直接敲 `pip install`，请永远使用 **`python -m pip install 库名`**，这样能 100% 保证库被装进你当前正在使用的那个 Python 里！

### 2.3 `venv` 虚拟环境（防环境污染神器）
**为什么必须用虚拟环境？**
假设老项目 A 依赖 `django 3.2`，新项目 B 依赖 `django 5.0`，如果全装在电脑全局环境里，两个版本会互相覆盖导致老项目崩溃。虚拟环境相当于给每个项目单独建一个“独立房间”。

```bash
# 1. 进入你的项目文件夹，创建一个名为 .venv 的虚拟环境
python -m venv .venv

# 2. 激活虚拟环境（不同终端命令不同）
# Windows PowerShell (pwsh / powershell):
.\.venv\Scripts\Activate.ps1
# Windows CMD:
.\.venv\Scripts\activate.bat
# macOS / Linux (bash / zsh):
source .venv/bin/activate

# 【成功标志】终端最左边会出现 (.venv) 字样！
# 此时运行 pip list，你会发现里面是干干净净的，装的库只属于当前项目。

# 3. 退出虚拟环境（回到全局）
deactivate
```

---

## 第 3 章：变量、核心数据类型与字符串全解

### 3.1 变量与内存引用机制
变量就像贴在数据上的“标签”。在 Python 中不需要提前声明变量类型，直接赋值即可：

```python
name = "小明"        # 字符串 (str)
age = 18             # 整数 (int)
height = 1.75        # 浮点数 / 小数 (float)
is_student = True    # 布尔值 (bool)：首字母必须大写 True / False
nothing = None       # 空值 (NoneType)：表示“没有值”，不等于 0 也不等于 ""
```

**常用自省函数**（不确定变量是什么类型时用）：
- `type(x)`：查看 `x` 的数据类型。
- `isinstance(x, int)`：判断 `x` 是否为整数（推荐用它做类型判断）。
- `id(x)`：查看 `x` 在内存中的唯一编号（地址）。

**变量命名规范（PEP 8）**：
1. 只能包含字母、数字、下划线 `_`，且**不能以数字开头**。
2. 严格区分大小写（`age` 和 `Age` 不同）。
3. 普通变量和函数用**蛇形命名法**（全小写+下划线）：`student_score`。
4. 常量习惯用**全大写**：`MAX_RETRY = 3`（Python 没有真正的常量，全大写是程序员之间的约定）。
5. 避开关键字（如 `if`, `for`, `class`, `def`, `list`, `str` 等不要拿来当变量名）。

### 3.2 数字与类型转换陷阱
```python
# 1. 类型转换
a = int("123")      # 字符串转整数 -> 123
b = float("3.14")   # 字符串转小数 -> 3.14
c = str(100)        # 数字转字符串 -> "100"

# 2. 布尔值转换规则 bool(x) —— 极其重要！
# 以下“空/零”值转为 bool 都是 False，其余几乎全为 True：
# False, 0, 0.0, "", [], (), {}, set(), None
print(bool(""))     # False
print(bool("0"))    # True！（注意：非空字符串哪怕里面是 "0" 也是 True！）

# 3. 浮点数精度陷阱
print(0.1 + 0.2)    # 0.30000000000000004（计算机二进制存储小数导致的通病）
# 涉及金钱计算请使用 decimal 模块：
from decimal import Decimal
print(Decimal("0.1") + Decimal("0.2"))  # 精确输出 0.3
```

### 3.3 输入输出与格式化
```python
# input() 永远返回字符串！要做数学计算必须包一层 int() 或 float()
name = input("请输入姓名：")
score = float(input("请输入分数："))

# f-string 格式化（Python 3.6+ 最强最推荐写法）
pi = 3.1415926
num = 7
print(f"你好 {name}，分数为 {score:.1f}")  # 保留 1 位小数
print(f"圆周率：{pi:.2f}")                # 3.14
print(f"编号：{num:04d}")                 # 0007（不足4位前面补0）
print(f"进度：{0.856:.1%}")               # 85.6%
```

### 3.4 字符串（`str`）切片与高频方法全表
字符串是**不可变序列**，一旦创建就不能直接修改某个字符，所有字符串方法都会返回一个**新字符串**。

**索引与切片语法**：`s[开始:结束:步长]`（含头不含尾）：
```python
s = "Python"
print(s[0])      # 'P'  （正数从 0 开始）
print(s[-1])     # 'n'  （负数从 -1 倒数）
print(s[1:4])    # 'yth'（索引 1 到 3，不含 4）
print(s[:3])     # 'Pyt'（从头到 2）
print(s[3:])     # 'hon'（从 3 到尾）
print(s[::-1])   # 'nohtyP'（步长为 -1，一键反转字符串！）
```

**原始字符串与转义符**：
- `\n` 换行、`\t` 制表符、`\\` 反斜杠本身。
- Windows 路径里有很多 `\`，容易被误认为转义符，在字符串前加 `r` 表示**原始字符串**：`path = r"C:\new_folder\test.txt"`。

**字符串高频方法速查**：

| 方法 | 作用 | 示例与结果 |
| :--- | :--- | :--- |
| `.strip()` | 去除首尾空白符（空格/换行/制表符） | `"  hi \n".strip()` -> `"hi"` |
| `.split(sep)` | 按分隔符切割成列表 | `"a,b,c".split(",")` -> `['a', 'b', 'c']` |
| `sep.join(list)` | 用指定字符把字符串列表拼起来 | `"-".join(["a", "b"])` -> `"a-b"` |
| `.replace(old, new)` | 替换内容 | `"hello".replace("l", "x")` -> `"hexxo"` |
| `.find(sub)` | 查找子串位置，找不到返回 `-1` | `"hello".find("e")` -> `1` |
| `.upper()` / `.lower()` | 全转大写 / 全转小写 | `"Py".lower()` -> `"py"` |
| `.startswith()` / `.endswith()` | 判断是否以某前缀/后缀开头结尾 | `"a.py".endswith(".py")` -> `True` |
| `.isdigit()` | 判断是否全为数字字符 | `"123".isdigit()` -> `True` |

---

## 第 4 章：运算符与流程控制

### 4.1 运算符全解（含极易混淆点）

1. **算术运算符**：`+`、`-`、`*`、`/`（结果永远是小数）、`//`（整除向下取整，如 `7 // 2 == 3`）、`%`（取余数）、`**`（幂次方，`2 ** 3 == 8`）。
2. **比较运算符**：`==`、`!=`、`>`、`<`、`>=`、`<=`。Python 支持数学里的**链式比较**：`if 60 <= score <= 100:`。
3. **逻辑运算符（支持短路求值）**：`and`（全真才真）、`or`（一真就真）、`not`（取反）。
4. **成员运算符**：`in`、`not in`，判断是否包含在容器里，如 `"a" in "apple"`。
5. **身份运算符 `is` vs `==`（面试必考！）**：
   - `==` 比较**两个变量的值是否相等**。
   - `is` 比较**两个变量是不是内存里的同一个对象**（`id()` 是否相同）。
   - **铁律**：判断是否为 `None` 时用 `if x is None:`，其余比较值一律用 `==`！

### 4.2 条件分支与三元表达式
Python 依靠**4 个空格的缩进**来划分代码块，切勿混用 Tab 和空格。

```python
age = 20
if age < 12:
    print("儿童")
elif age < 18:
    print("青少年")
else:
    print("成年人")

# 单行三元表达式（简化简单的二选一赋值）
status = "成年" if age >= 18 else "未成年"
```

### 4.3 `for` 循环与实用内置搭档

```python
# 1. range(start, stop, step)
for i in range(1, 10, 2):   # 1, 3, 5, 7, 9
    print(i, end=" ")

# 2. enumerate()：遍历时同时拿到【索引】和【元素】（告别手写 i += 1！）
fruits = ["苹果", "香蕉", "橙子"]
for idx, item in enumerate(fruits, start=1):
    print(f"第 {idx} 个水果是 {item}")

# 3. zip()：同时并行遍历多个列表
names = ["小明", "小红"]
scores = [90, 95]
for name, score in zip(names, scores):
    print(f"{name}: {score}")
```

### 4.4 `while` 循环、`break`、`continue` 与 `else`

```python
count = 0
while count < 5:
    count += 1
    if count == 2:
        continue    # 跳过本次循环剩下的语句，进入下一次
    if count == 4:
        break       # 立刻彻底跳出整个循环
    print(count)
else:
    # 只有当循环“正常自然结束”（没有被 break 打断）时才会执行这里！
    print("循环正常结束")
```

### 4.5 推导式大全（列表 / 字典 / 集合）
```python
# 列表推导式：1~10 中偶数的平方
evens = [x ** 2 for x in range(1, 11) if x % 2 == 0]

# 字典推导式：快速把两个列表拼成字典，或键值互换
d = {k: v for k, v in zip(["a", "b"], [1, 2])}

# 集合推导式：提取首字母并自动去重
first_chars = {w[0] for w in ["apple", "ant", "banana"]}  # {'a', 'b'}
```

---

## 第 5 章：四大内置数据结构与深浅拷贝

| 容器类型 | 符号 | 有序性 | 可变性 | 元素限制 | 典型场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 列表 `list` | `[1, 2]` | 有序 | 可变 | 可重复、任意类型 | 待办清单、有序数据集合 |
| 元组 `tuple` | `(1, 2)` | 有序 | **不可变** | 可重复、只读保护 | 坐标、配置常量、多返回值 |
| 字典 `dict` | `{"k": 1}` | 有序(3.7+) | 可变 | **键(Key)必须唯一且不可变** | 映射关系、JSON 数据、缓存 |
| 集合 `set` | `{1, 2}` | 无序 | 可变 | **自动去重**、元素不可变 | 去重、交集并集差集运算 |

### 5.1 列表（`list`）全操作与深浅拷贝

```python
nums = [3, 1, 4, 1, 5]
nums.append(9)          # 末尾加一个元素 -> [3, 1, 4, 1, 5, 9]
nums.extend([2, 6])     # 把另一个列表的所有元素拆开追加进来
nums.insert(0, 99)      # 在索引 0 处插入 99
nums.remove(1)          # 删除第一个值为 1 的元素（不存在会报错）
val = nums.pop()        # 弹出末尾元素（可传入索引 pop(0)）

# 排序对比：
nums.sort(reverse=True) # 原地修改原列表，返回 None（别写 nums = nums.sort()！）
new_nums = sorted(nums) # 不改原列表，返回一个排好序的新列表
```

**深拷贝 vs 浅拷贝（嵌套列表大坑！）**：
- `b = a`：只是多贴了一个标签，改 `b` 等于改 `a`！
- `b = a.copy()`（浅拷贝）：只复制最外层；如果里面嵌套了子列表 `[[1, 2]]`，改子列表依然会互相影响。
- **彻底独立复制**：`import copy; b = copy.deepcopy(a)`。

### 5.2 元组（`tuple`）与拆包
```python
single = (42,)  # 坑：只有一个元素的元组末尾必须加逗号！否则 (42) 只是整数 42

# 序列拆包（极其优雅）
a, b, *rest = [1, 2, 3, 4, 5]
print(a, b, rest)  # 1, 2, [3, 4, 5]

# 一行交换两个变量的值（Python 专属）
x, y = 10, 20
x, y = y, x
```

### 5.3 字典（`dict`）全操作
```python
user = {"name": "李雷", "age": 20}

# 安全取值（强烈推荐 get，找不到不崩溃）
city = user.get("city", "未知")

# setdefault：如果键不存在就写入默认值并返回；存在则直接返回原值
user.setdefault("tags", []).append("Python")

# 合并两个字典（Python 3.9+）
d1 = {"a": 1, "b": 2}
d2 = {"b": 99, "c": 3}
merged = d1 | d2  # {'a': 1, 'b': 99, 'c': 3}（后面的覆盖前面的）
```

### 5.4 集合（`set`）全操作
```python
s = set()           # 注意：创建空集合必须用 set()！{} 是空字典！
s.add(10)
s.discard(999)      # 删除元素，不存在也不会报错（比 remove 安全）

a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
print(a & b)        # {3, 4} 交集
print(a | b)        # {1, 2, 3, 4, 5, 6} 并集
print(a - b)        # {1, 2} 差集（a 有 b 没有）
print(a ^ b)        # {1, 2, 5, 6} 对称差集（去掉共有部分）
```

---

## 第 6 章：函数、作用域（LEGB）与模块化编程

### 6.1 参数传递的 5 种形态
在定义函数时，参数顺序必须遵守：**位置参数 -> 默认参数 -> `*args` -> 关键字参数 -> `**kwargs`**。

```python
def order_food(user, item="米饭", *extras, **options):
    print(f"顾客: {user}, 主食: {item}")
    print(f"加菜: {extras}")     # 元组
    print(f"备注: {options}")    # 字典

order_food("王五", "面条", "煎蛋", "火腿", spicy="微辣", takeaway=True)
```

### 6.2 作用域（LEGB 规则）
当你在代码里使用一个变量时，Python 按以下顺序从内到外寻找它：
1. **L (Local)**：当前函数内部。
2. **E (Enclosing)**：外层嵌套函数内部。
3. **G (Global)**：整个 `.py` 文件顶层（全局）。
4. **B (Built-in)**：Python 内置名字（如 `len`, `print`）。

如果要在函数内部修改全局变量，需要声明 `global var_name`（一般不建议滥用全局变量）。

### 6.3 高阶函数与装饰器进阶
```python
from functools import wraps
import time

def timer(func):
    @wraps(func)  # 保留原函数的名称和文档注释，写装饰器必加！
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        cost = time.perf_counter() - start
        print(f"[耗时统计] {func.__name__} 执行了 {cost:.4f} 秒")
        return result
    return wrapper

@timer
def compute():
    return sum(range(1_000_000))

compute()
```

### 6.4 模块、`__name__ == "__main__"` 与包管理
每个 `.py` 文件都是一个模块。当你写下这行经典判断时：

```python
if __name__ == "__main__":
    # 只有直接运行这个文件（python my_file.py）时，这里的代码才会执行；
    # 如果被别的文件 import 导入，这里的代码不会自动乱跑！
    print("正在直接运行主程序")
```

---

## 第 7 章：面向对象编程（OOP）从概念到精通

### 7.1 类属性、实例属性与三种方法
```python
class Employee:
    company = "星辰科技"  # 类属性：所有员工共享同一份

    def __init__(self, name: str, salary: float):
        self.name = name        # 实例属性：每个员工各自独立
        self._salary = salary   # 单下划线约定“受保护”，外部尽量别直接改

    # 1. 实例方法（最常见）：第一个参数是 self（代表当前对象）
    def show_info(self):
        print(f"{self.company} - {self.name}")

    # 2. @property 属性装饰器：像访问变量一样调用方法，还能做校验！
    @property
    def salary(self):
        return self._salary

    @salary.setter
    def salary(self, value):
        if value < 0:
            raise ValueError("薪水不能为负数")
        self._salary = value

    # 3. 类方法：第一个参数是 cls（代表类本身），常用于做替代构造器
    @classmethod
    def from_string(cls, text: str):
        name, sal = text.split("-")
        return cls(name, float(sal))

    # 4. 静态方法：不依赖实例也不依赖类，只是寄存在类里的工具函数
    @staticmethod
    def is_workday(day: int) -> bool:
        return 1 <= day <= 5

emp = Employee.from_string("赵六-12000")
emp.show_info()
print(emp.salary)  # 像属性一样读取，无需加括号！
```

### 7.2 继承、多态与常用魔术方法
魔术方法（以双下划线开头和结尾）能让自定义对象支持 Python 内置操作（如 `print()`、`len()`、`+`）：

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

v1 = Vector(1, 2)
v2 = Vector(3, 4)
print(v1 + v2)  # 自动调用 __add__ 和 __repr__ -> Vector(4, 6)
```

---

## 第 8 章：文件读写、异常处理与高频标准库

### 8.1 `pathlib` 与文件读写全模式
| 模式 | 含义 | 文件不存在时 | 文件已存在时 |
| :--- | :--- | :--- | :--- |
| `"r"` | 只读文本（默认） | 报错 `FileNotFoundError` | 正常读取 |
| `"w"` | 只写文本 | 自动创建 | **清空原内容**重写！ |
| `"a"` | 追加文本 | 自动创建 | 在文件末尾接着写 |
| `"rb"` / `"wb"` | 二进制读写（图片/音频/PDF） | 同上 | 同上（注意二进制模式不能传 `encoding`） |

```python
from pathlib import Path

base = Path("workspace")
base.mkdir(parents=True, exist_ok=True)  # 安全创建多级目录，已存在不报错

file_path = base / "hello.txt"           # 用斜杠 / 优雅拼接路径（跨平台！）
file_path.write_text("你好，Pathlib！", encoding="utf-8")
print(file_path.read_text(encoding="utf-8"))

# 遍历目录下所有 .py 文件
for py_file in Path(".").rglob("*.py"):
    print(py_file.name, py_file.stat().st_size)
```

### 8.2 主动抛出异常与自定义异常
```python
class BalanceError(Exception):
    """自定义余额不足异常"""
    pass

def withdraw(balance, amount):
    if amount > balance:
        raise BalanceError(f"余额不足！当前 {balance}，试图取出 {amount}")
    return balance - amount
```

### 8.3 高频标准库实战速览
```python
# 1. collections.Counter：一行统计词频
from collections import Counter, defaultdict
words = ["apple", "banana", "apple", "orange", "apple"]
print(Counter(words).most_common(2))  # [('apple', 3), ('banana', 1)]

# 2. defaultdict：不用再写 if key not in d: d[key] = []
groups = defaultdict(list)
groups["水果"].append("苹果")

# 3. re 正则表达式基础
import re
text = "联系邮箱：admin@test.com，备用：hi@demo.org"
emails = re.findall(r"[\w.-]+@[\w.-]+\.\w+", text)
print(emails)
```

---

## 第 9 章：进阶精通特性、十大避坑指南与综合实战项目

### 9.1 迭代器、生成器与上下文管理器
- **生成器表达式**：把列表推导式的 `[]` 换成 `()`，瞬间变成省内存的惰性生成器：`total = sum(x * x for x in range(10_000_000))`。
- **并发选型指南**：
  - **IO 密集型**（爬虫、接口请求、读写文件）：用 **`asyncio`**（高并发首选）或 **`threading`**（多线程）。
  - **CPU 计算密集型**（视频处理、大规模数学运算）：用 **`multiprocessing`**（多进程，绕过 Python GIL 全局解释器锁）。

### 9.2 小白最容易踩的 10 个坑（必看）
1. **可变默认参数**：`def f(a=[]):` 会导致多次调用共享同一个列表，必须写成 `def f(a=None):`。
2. **遍历列表时删元素**：用 `for x in lst:` 时 `lst.remove(x)` 会漏删，应遍历副本 `lst[:]` 或用推导式。
3. **浅拷贝误区**：`b = a` 只是引用赋值，修改 `b` 会改掉 `a`。
4. **用 `is` 比较数字或字符串**：`is` 只用于 `None`、`True`、`False`，比值用 `==`。
5. **忘记写 `encoding="utf-8"`**：Windows 默认用 GBK 打开文件，读 UTF-8 文件必报 `UnicodeDecodeError`。
6. **把函数名和变量名起成内置函数**：比如写了 `list = [1, 2]`，之后再调用 `list("abc")` 就会报错！
7. **文件打开忘了关闭**：永远用 `with open(...)` 自动管理。
8. **浮点数直接判等**：`0.1 + 0.2 == 0.3` 为 `False`，应使用 `math.isclose()` 或 `Decimal`。
9. **脚本文件名与库名冲突**：比如把自己的测试脚本命名为 `requests.py` 或 `random.py`，结果 `import requests` 导入了自己导致报错！
10. **循环里用 `+` 拼大字符串**：效率极低，应收集到列表后用 `"".join(list)`。

### 9.3 综合实战：命令行个人记账本（含统计与持久化）
保存为 `ledger.py` 运行，体验完整的小型项目架构：

```python
import json
from dataclasses import dataclass, asdict
from datetime import datetime
from pathlib import Path

DATA_PATH = Path("ledger_data.json")

@dataclass
class Record:
    category: str
    amount: float
    note: str
    created_at: str

def load_records() -> list[Record]:
    if not DATA_PATH.exists():
        return []
    try:
        raw = json.loads(DATA_PATH.read_text(encoding="utf-8"))
        return [Record(**item) for item in raw]
    except (json.JSONDecodeError, TypeError):
        return []

def save_records(records: list[Record]) -> None:
    DATA_PATH.write_text(
        json.dumps([asdict(r) for r in records], ensure_ascii=False, indent=2),
        encoding="utf-8",
    )

def main():
    records = load_records()
    while True:
        print("\n====== 个人极简记账本 ======")
        print("1. 记一笔  2. 查看账单  3. 分类统计  4. 退出")
        choice = input("请选择操作: ").strip()

        if choice == "1":
            cat = input("分类（如 餐饮/交通/购物）: ").strip() or "其他"
            try:
                amt = float(input("金额（元）: ").strip())
            except ValueError:
                print("金额必须是数字！")
                continue
            note = input("备注: ").strip()
            now = datetime.now().strftime("%Y-%m-%d %H:%M")
            records.append(Record(cat, amt, note, now))
            save_records(records)
            print("记录成功！")

        elif choice == "2":
            if not records:
                print("暂无记录。")
            for i, r in enumerate(records, 1):
                print(f"{i}. [{r.created_at}] {r.category} | ¥{r.amount:.2f} | {r.note}")

        elif choice == "3":
            summary: dict[str, float] = {}
            for r in records:
                summary[r.category] = summary.get(r.category, 0.0) + r.amount
            total = sum(summary.values())
            for cat, val in sorted(summary.items(), key=lambda x: x[1], reverse=True):
                print(f"- {cat}: ¥{val:.2f}")
            print(f"总支出: ¥{total:.2f}")

        elif choice == "4":
            print("数据已自动保存，再见！")
            break

if __name__ == "__main__":
    main()
```
