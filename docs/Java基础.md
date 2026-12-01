# Java 从入门到精通完全教程（零基础小白超详细版）

> **适合人群**：零基础想学企业级后端开发（Spring Boot）、Android 开发或大数据开发的初学者。
> **学习目标**：从彻底理解 JVM/JRE/JDK 和环境变量开始，扎实掌握基础语法、引用与内存模型、面向对象核心、集合框架底层、泛型与 Stream 流、多线程并发、Maven 工程管理及实战项目。

---

## 目录概览

- 第 1 章：Java 生态原理、JDK 安装与 `javac`/`java` 命令
- 第 2 章：基础语法、8 大数据类型、运算符与字符串深入
- 第 3 章：流程控制、数组与方法传递机制
- 第 4 章：面向对象核心（封装、继承、多态、抽象类与接口）
- 第 5 章：异常体系、常用核心类与新日期时间 API
- 第 6 章：Java 集合框架全解（List / Set / Map 与遍历陷阱）
- 第 7 章：泛型、注解反射、Lambda 与 Stream 流式编程
- 第 8 章：IO 流、NIO 与多线程并发编程
- 第 9 章：现代 Java（17/21）特性、Maven 构建与综合实战

---

## 第 1 章：Java 生态原理、JDK 安装与命令行

### 1.1 JVM / JRE / JDK 到底是什么？
- **JVM（Java Virtual Machine，Java 虚拟机）**：不同操作系统（Windows/macOS/Linux）有不同的 JVM。Java 源码编译成统一的 `.class` 字节码文件，交给当前系统的 JVM 去翻译执行，这就是**“一次编写，到处运行”**的秘密。
- **JRE（Java Runtime Environment）**：`JVM` + Java 核心运行类库。只运行程序装它就够了。
- **JDK（Java Development Kit）**：`JRE` + 开发工具（`javac` 编译器、`javadoc`、`jdb` 调试器等）。**写代码必须安装 JDK！**

### 1.2 安装 JDK 与环境变量配置
推荐安装 **JDK 17** 或 **JDK 21**（长期支持版 LTS），可从 [Adoptium (Eclipse Temurin)](https://adoptium.net/) 或 Oracle 官网下载。

**手动配置环境变量（若安装包未自动配置）**：
1. 新建系统变量 `JAVA_HOME`，值为 JDK 安装根目录（如 `C:\Program Files\Eclipse Adoptium\jdk-21`）。
2. 在系统变量 `Path` 中新增一条：`%JAVA_HOME%\bin`。
3. 打开新终端验证：`java -version` 与 `javac -version` 均正常输出版本号。

### 1.3 `javac` 与 `java` 命令行全参数
新建 `HelloWorld.java`（**铁律：`public class` 的名字必须和文件名完全一致，区分大小写！**）：

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("你好，Java！");
    }
}
```

常用终端命令：

```bash
# 1. 编译（遇到中文报错时加上 -encoding UTF-8）
javac -encoding UTF-8 HelloWorld.java

# 2. 指定字节码输出目录到 out 文件夹
javac -d out HelloWorld.java

# 3. 运行（注意：不要加 .class 后缀！）
java -cp out HelloWorld

# 4. Java 11+ 单文件免手动编译直接运行
java HelloWorld.java
```

---

## 第 2 章：基础语法、8 大数据类型、运算符与字符串深入

### 2.1 标识符命名规范（业界标准）
- **类名 / 接口名**：大驼峰（`UserService`, `OrderItem`）。
- **方法名 / 变量名**：小驼峰（`getUserName`, `totalPrice`）。
- **包名（`package`）**：全小写，公司域名倒写（`com.company.project.service`）。
- **常量**：全大写下划线分隔（`MAX_RETRY_COUNT`）。

### 2.2 八大基本数据类型与包装类陷阱

| 类型 | 包装类 | 字节 | 数值范围 / 说明 | 字面量后缀注意 |
| :--- | :--- | :--- | :--- | :--- |
| `byte` | `Byte` | 1 | `-128 ~ 127` | 常用于文件/网络字节流 |
| `short` | `Short` | 2 | `-32768 ~ 32767` | 极少用 |
| `int` | `Integer` | 4 | 约 `±21.4 亿`（整数默认类型） | `int n = 1_000_000;`（支持下划线分隔！） |
| `long` | `Long` | 8 | 约 `±9.22 × 10^18` | 超过 int 范围末尾必须加 **`L`**：`10000000000L` |
| `float` | `Float` | 4 | 单精度小数 | 末尾必须加 **`f`**：`3.14f` |
| `double` | `Double` | 8 | 双精度小数（小数默认类型） | `double p = 99.5;` |
| `char` | `Character` | 2 | 单个 Unicode 字符 | 用单引号 `'中'` |
| `boolean` | `Boolean` | 1 | `true` / `false` | **不能和 `0`/`1` 互转！** |

> **经典面试与实战坑：`Integer` 缓存池！**
> ```java
> Integer a = 100, b = 100;
> System.out.println(a == b);      // true（-128 到 127 之间有缓存池，是同一对象）
> Integer c = 200, d = 200;
> System.out.println(c == d);      // false！（超出范围会 new 新对象，== 比的是地址！）
> System.out.println(c.equals(d)); // true！（包装类比较大小永远用 .equals()！）
> ```

### 2.3 `String` 深入与高频方法
`String` 是不可变对象（底层由 `final byte[]` 保存）。

```java
String s = "  Hello, Java!  ";
System.out.println(s.trim());                // 去除首尾空格 -> "Hello, Java!"
System.out.println(s.length());              // 长度（注意：数组是 .length 属性，字符串是 .length() 方法！）
System.out.println(s.contains("Java"));      // true
System.out.println(s.trim().substring(0, 5));// "Hello"
String[] parts = "a,b,c".split(",");         // ["a", "b", "c"]
String joined = String.join("-", parts);     // "a-b-c"

// 字符串判等黄金法则：把确定非空的常量写在前面，防止 NullPointerException！
String input = null;
System.out.println("admin".equals(input));   // 安全返回 false，不会报错崩溃！
```

**`String` vs `StringBuilder` vs `StringBuffer`**：
- `String`：不可变，少量拼接可用。
- `StringBuilder`：可变、性能极高、非线程安全（**单线程循环拼接首选**）。
- `StringBuffer`：线程安全（加了锁），多线程共享拼接时使用。

---

## 第 3 章：流程控制、数组与方法传递机制

### 3.1 现代 `switch` 表达式（Java 14+）
告别繁琐的 `break;` 穿透：

```java
int day = 3;
String type = switch (day) {
    case 1, 2, 3, 4, 5 -> "工作日";
    case 6, 7 -> "周末";
    default -> "无效日期";
};
```

### 3.2 数组与 `Arrays` 工具类
```java
import java.util.Arrays;

int[] nums = {5, 2, 9, 1};
Arrays.sort(nums);                         // 排序：[1, 2, 5, 9]
System.out.println(Arrays.toString(nums)); // 打印数组内容（直接打印 nums 只会输出内存哈希地址！）
int idx = Arrays.binarySearch(nums, 5);    // 二分查找下标
```

### 3.3 Java 只有“值传递”！
- 传基本类型（如 `int`）：把数字拷贝一份给方法，方法内修改不影响外面。
- 传引用类型（如 `User` 对象或数组）：把**对象的内存地址**拷贝一份给方法。方法内通过地址修改对象的属性会影响外面，但如果把形参重新 `new` 了一个新对象，外面不会变。
- **可变参数**：`public static int sum(int... nums)`，调用时可传任意个 `int`。

---

## 第 4 章：面向对象核心（封装、继承、多态、接口）

### 4.1 四大访问修饰符权限表（必背）

| 修饰符 | 同类内部 | 同包（Package） | 不同包的子类 | 任意位置 |
| :--- | :--- | :--- | :--- | :--- |
| `private` | ✓ | ✗ | ✗ | ✗ |
| 默认（不写） | ✓ | ✓ | ✗ | ✗ |
| `protected` | ✓ | ✓ | ✓ | ✗ |
| `public` | ✓ | ✓ | ✓ | ✓ |

### 4.2 `static` 与 `final` 关键字
- **`static`**：属于“类”而不属于某个具体对象。例如工具方法 `Math.max()`。**静态方法里不能使用 `this`，也不能直接访问非静态成员变量**。
- **`final`**：
  - 修饰变量：变成常量，只能赋值一次。
  - 修饰方法：禁止子类重写（Override）。
  - 修饰类：禁止被继承（如 `String` 类就是 `final` 的）。

### 4.3 抽象类 vs 接口（Java 8+）

| 对比维度 | 抽象类（`abstract class`） | 接口（`interface`） |
| :--- | :--- | :--- |
| 核心定位 | “是不是（is-a）”，提取公共代码与属性 | “能不能（can-do）”，定义行为规范 |
| 继承/实现 | 单继承（`extends`） | 可**多实现**（`implements A, B`） |
| 成员变量 | 可以有普通成员变量 | 只能是 `public static final` 常量 |
| 方法 | 可有抽象方法与普通方法 | 默认抽象方法；Java 8+ 支持 `default` 默认方法和 `static` 方法 |

### 4.4 `Object` 类的 `equals` 与 `hashCode` 契约
当把自定义类（如 `Student`）放进 `HashSet` 或作为 `HashMap` 的 Key 时，**必须同时重写 `equals()` 和 `hashCode()`**！因为哈希容器先比 `hashCode()`，一样再比 `equals()`。实际开发中可以用 IDE 一键生成，或者直接用 Java 16+ 的 `record`！

---

## 第 5 章：异常体系、常用核心类与新日期时间 API

### 5.1 异常继承树
- `Throwable`（顶层祖宗）
  - `Error`：JVM 严重错误（如内存溢出 `OutOfMemoryError`），代码无法处理。
  - `Exception`：
    - **受检异常（Checked）**：如 `IOException`、`SQLException`，编译器强制要求 `try-catch` 或 `throws`。
    - **运行时异常（`RuntimeException`）**：如 `NullPointerException`、`IndexOutOfBoundsException`、`ArithmeticException`。

**`try-catch-finally` 与 `try-with-resources`**：
```java
try (var reader = new java.io.BufferedReader(new java.io.FileReader("a.txt"))) {
    System.out.println(reader.readLine());
} catch (java.io.IOException e) {
    e.printStackTrace();
}
// 凡是实现了 AutoCloseable 接口的资源，写在 try(...) 里都会自动关闭！
```

### 5.2 金融精度神器 `BigDecimal` 与防空指针 `Optional`
```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Optional;

// 1. 钱的计算永远用 String 构造 BigDecimal！
BigDecimal price = new BigDecimal("19.99");
BigDecimal qty = new BigDecimal("3");
BigDecimal total = price.multiply(qty).setScale(2, RoundingMode.HALF_UP);

// 2. Optional 优雅判空
Optional<String> opt = Optional.ofNullable(null);
String name = opt.orElse("默认用户名");
```

### 5.3 Java 8+ 新日期时间 API（彻底取代旧的 `Date`）
```java
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

LocalDateTime now = LocalDateTime.now();
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
System.out.println(now.format(fmt));
LocalDateTime nextWeek = now.plusDays(7); // 线程安全且不可变！
```

---

## 第 6 章：Java 集合框架全解

| 接口 | 实现类 | 底层结构 | 有序性 | 线程安全 | 核心特点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `List` | `ArrayList` | 动态数组 | 有序可重复 | 否 | 查询 $O(1)$，默认初始容量 10，扩容 1.5 倍 |
| `List` | `LinkedList` | 双向链表 | 有序可重复 | 否 | 头尾增删 $O(1)$，随机查找 $O(n)$ |
| `Set` | `HashSet` | 基于 `HashMap` | 无序去重 | 否 | 必须重写 `equals` 和 `hashCode` |
| `Set` | `TreeSet` | 红黑树 | **自动排序**去重 | 否 | 需实现 `Comparable` 或传入 `Comparator` |
| `Map` | `HashMap` | 数组+链表+红黑树 | 无序 | 否 | Key 唯一，允许 1 个 null Key；多线程并发危险 |
| `Map` | `ConcurrentHashMap` | CAS + 分段锁 | 无序 | **是** | **高并发场景首选线程安全 Map** |

> **集合遍历删除大坑**：
> 在 `for (String s : list)` 增强 for 循环里直接调用 `list.remove(s)` 会立刻抛出 **`ConcurrentModificationException`**！
> **正确做法**：使用 `list.removeIf(s -> s.equals("bad"));`（Java 8+ 最优雅），或使用 `Iterator` 的 `it.remove()`。

---

## 第 7 章：泛型、注解、Lambda 与 Stream 流式编程

### 7.1 泛型与通配符
泛型的作用是**编译期类型安全检查**，避免强转报错。
- 泛型类：`class Box<T> { private T val; }`
- 通配符：**PECS 原则**（Producer Extends, Consumer Super）
  - `? extends Number`：只能读取（上限），不能写入。
  - `? super Integer`：只能写入（下限）。

### 7.2 Stream API 常用操作速查
```java
import java.util.*;
import java.util.stream.*;

List<Integer> nums = List.of(1, 2, 2, 3, 4, 5, 6);
// 过滤偶数 -> 去重 -> 平方 -> 求和
int sum = nums.stream()
        .filter(n -> n % 2 == 0)
        .distinct()
        .mapToInt(n -> n * n)
        .sum();
System.out.println(sum); // 4 + 16 + 36 = 56
```

---

## 第 8 章：IO 流、NIO 与多线程并发编程

### 8.1 现代文件读写（NIO `Files`）
```java
import java.nio.file.*;
import java.util.List;

Path p = Path.of("notes.txt");
Files.writeString(p, "第一行\n第二行\n");
List<String> lines = Files.readAllLines(p); // 一行代码读取所有行
```

### 8.2 多线程创建、锁与线程池
Java 线程的 6 种状态：`NEW`、`RUNNABLE`、`BLOCKED`、`WAITING`、`TIMED_WAITING`、`TERMINATED`。

```java
import java.util.concurrent.*;

public class ConcurrencyDemo {
    private static int count = 0;

    // synchronized 保证同一时刻只有一个线程能修改 count（防止并发丢失更新）
    public static synchronized void increment() {
        count++;
    }

    public static void main(String[] args) throws Exception {
        // 生产环境禁止直接 new Thread，应使用线程池
        ExecutorService pool = Executors.newFixedThreadPool(4);
        Future<Integer> future = pool.submit(() -> {
            for (int i = 0; i < 1000; i++) increment();
            return count;
        });
        System.out.println("异步计算结果：" + future.get());
        pool.shutdown();
    }
}
```

---

## 第 9 章：现代 Java 特性、Maven 构建与综合实战

### 9.1 Maven 工程管理核心概念
Maven 通过项目根目录下的 `pom.xml` 管理所有第三方库依赖：
- **GAV 三维坐标**：`groupId`（组织）、`artifactId`（项目名）、`version`（版本号）。
- **常用命令**：`mvn clean`（清理）、`mvn compile`（编译）、`mvn test`（跑 JUnit 测试）、`mvn package`（打成 `.jar` 包）。

### 9.2 综合实战：持久化图书管理系统（基于 `record` + `Files` + `Stream`）
保存为 `LibrarySystem.java`，运行 `java LibrarySystem.java`：

```java
import java.io.IOException;
import java.nio.file.*;
import java.util.*;

record Book(int id, String title, String author, boolean borrowed) {
    String toLine() {
        return id + "|" + title + "|" + author + "|" + borrowed;
    }
    static Book fromLine(String line) {
        String[] p = line.split("\\|");
        return new Book(Integer.parseInt(p[0]), p[1], p[2], Boolean.parseBoolean(p[3]));
    }
}

public class LibrarySystem {
    private static final Path DB = Path.of("books_db.txt");
    private static final Map<Integer, Book> store = new TreeMap<>();

    public static void main(String[] args) throws IOException {
        load();
        if (store.isEmpty()) {
            store.put(1, new Book(1, "Java 核心技术", "Cay Horstmann", false));
            store.put(2, new Book(2, "Effective Java", "Joshua Bloch", false));
            save();
        }

        Scanner sc = new Scanner(System.in);
        while (true) {
            System.out.println("\n=== 图书管理系统 ===");
            System.out.println("1. 查看所有图书  2. 添加图书  3. 借阅/归还  4. 书名搜索  0. 退出");
            System.out.print("请选择: ");
            String choice = sc.nextLine().trim();

            switch (choice) {
                case "1" -> store.values().forEach(b ->
                    System.out.printf("[%d] 《%s》 - %s (%s)\n",
                        b.id(), b.title(), b.author(), b.borrowed() ? "已借出" : "在馆")
                );
                case "2" -> {
                    System.out.print("输入书名: ");
                    String title = sc.nextLine().trim();
                    System.out.print("输入作者: ");
                    String author = sc.nextLine().trim();
                    int nextId = store.isEmpty() ? 1 : Collections.max(store.keySet()) + 1;
                    store.put(nextId, new Book(nextId, title, author, false));
                    save();
                    System.out.println("添加成功，编号：" + nextId);
                }
                case "3" -> {
                    System.out.print("输入图书编号: ");
                    int id = Integer.parseInt(sc.nextLine().trim());
                    Book b = store.get(id);
                    if (b == null) {
                        System.out.println("编号不存在！");
                    } else {
                        store.put(id, new Book(b.id(), b.title(), b.author(), !b.borrowed()));
                        save();
                        System.out.println("状态已更新为：" + (!b.borrowed() ? "已借出" : "在馆"));
                    }
                }
                case "4" -> {
                    System.out.print("输入关键词: ");
                    String kw = sc.nextLine().trim().toLowerCase();
                    store.values().stream()
                         .filter(b -> b.title().toLowerCase().contains(kw))
                         .forEach(b -> System.out.println("匹配: " + b.title()));
                }
                case "0" -> {
                    save();
                    System.out.println("已保存，再见！");
                    return;
                }
                default -> System.out.println("无效选项！");
            }
        }
    }

    private static void save() throws IOException {
        List<String> lines = store.values().stream().map(Book::toLine).toList();
        Files.write(DB, lines);
    }

    private static void load() throws IOException {
        if (!Files.exists(DB)) return;
        for (String line : Files.readAllLines(DB)) {
            if (!line.isBlank()) {
                Book b = Book.fromLine(line);
                store.put(b.id(), b);
            }
        }
    }
}
```
