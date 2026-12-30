# Java Relearn

## Basis

鉴于前面学过java，这里只收录一些值得记录的内容

### Comment

java 注释可以可以用于自动生成文档，方便其他人阅读和使用代码。

文档注释：以“/**”开头，“*/”结尾，注释内容在两个符号之间。文档注释是一种特殊的注释，用于生成API文档。

````text
/**
 * 这是一个文档注释，用于生成API文档。
 * 可以写多行内容，包括HTML标签。
 */
````

文档注释中可以使用特殊的标签来表示注释内容的含义，例如：

- @author：指定作者。
- @version：指定当前代码版本。

### javadoc 使用javadoc命令可以生成API文档

````java
/**
 * 这是一个简单的Java HelloWorld程序。
 *
 * @author ：张三
 * @version ：1.0
 */
public class HelloWorld {

  /**
   * 这是主方法，用于将消息“Hello, World!”输出到控制台。
   *
   * @param args 未使用的命令行参数。
   */
  public static void main(String[] args) {
    System.out.println("Hello, World!");
  }

}
````

输入以下命令：

`javadoc -author -version -d doc HelloWorld.java`

执行命令后，javadoc会在当前目录下生成一个名为“doc”的文件夹，其中包含了生成的API文档，打开“doc”文件夹，找到“index.html”文件，用浏览器打开即可查看生成的API文档。

### Frame

每个方法在被调用时都会分配一个独立的空间，该空间中又包括局部变量表和操作数栈两个部分。

局部变量表用来存储方法中定义的局部变量、方法参数等等，它是在编译时确定大小的，具体的大小可以在字节码中看到。

操作数栈用来存储方法执行中的操作数据，操作数栈是一个后进先出（LIFO）的数据结构，Java 虚拟机在执行指令时会将数据压入操作数栈中，然后再从栈中取出数据进行计算。

![java_method_frame](_res/java_method_frame.png)

````java
public class ReadClass{
    public static void main(String[] args){
        int i = 10;
        int j = i;
    }
}
````

编译生成：ReadClass.class

javap -c ReadClass.class，以上程序字节码如下：

````text
public class ReadClass {
  public ReadClass();
    Code:
       0: aload_0
       1: invokespecial #1                  // Method java/lang/Object."<init>":()V
       4: return

  public static void main(java.lang.String[]);
    Code:
       0: bipush        10
       2: istore_1
       3: iload_1
       4: istore_2
       5: return
}
````

- iload_1 指令：将局部变量表中第1个位置存储的数据复制一份，放到操作数栈当中。
- istore_2 指令：将操作数栈顶部数据弹出，将其存放到局部变量表的第2个位置上。

### Package

package

1. 包机制作用：便于代码管理。
2. 怎么定义包：在java源码第一行编写 package 语句。
  a. package语句只能出现在java代码第一行。
3. 包名命名规范
  a. 要求是全部小写。
  b. 公司域名倒序 + 项目名 + 模块名 + 功能名。例如：com.jkweilai.oa.emp.service
4. 带包编译：javac -d 编译后的存放目录 java源文件路径
5. 有了包机制后，完整类名是包含包名的，例如类名是：com.jkweilai.javase.chapter02.PackageTest

### 构造方法的执行流程

````java
/*
对象实例化的过程：当new发生后
1. 堆内存中分配空间，所有实例变量赋默认值。
2. 给实例变量手动赋值与构造代码块执行在同一个时间执行，执行顺序依靠代码的上下顺序。
3. 执行构造方法体。
 */
public class CodeExeOrder {
    CodeExeOrder(){
        System.out.println("构造方法执行");
    }
    int x = getX();
    {
        System.out.println("构造代码块执行");
    }
    int y = getY();
    public int getX(){
        System.out.println("getX执行了");
        return 100;
    }
    public int getY(){
        System.out.println("getY执行了");
        return 200;
    }
    public static void main(String[] args) {
        new CodeExeOrder();
    }
}
````

执行结果

````text
getX执行了
构造代码块执行
getY执行了
构造方法执行
````

在 Java 中，当执行 new 时，底层会严格按照以下顺序执行：

- 分配内存：给对象在堆内存中分配空间。
- static 块优先于 main 方法执行，且随类加载只执行一次，按代码顺序。
- 赋默认值：给所有的成员变量赋默认值（x = 0, y = 0）。
- 执行代码：按照代码自上而下的顺序，执行实例变量初始化（如 = getX()）和实例代码块（{ ... }）。
- 执行构造方法：最后才执行构造方法 CodeExeOrder() 里面的逻辑。

PS: this存储在：栈帧的局部变量表的第0个槽位上。

### JVM run time data area

1. The pc Register（程序计数器）【线程私有】：是一块较小的内存空间，此计数器记录的是正在执行的虚拟机字节码指令的地址；
2. Java Virtual Machine Stacks（Java虚拟机栈）【线程私有】：Java虚拟机栈用于存储栈帧。栈帧用于存储局部变量表、操作数栈、动态链接、方法出口等信息。
3. Heap（堆）【线程共享】：是Java虚拟机所管理的最大的一块内存。堆内存用于存放Java对象实例以及数组。堆是垃圾收集器收集垃圾的主要区域。
4. Method Area（方法区）【线程共享】：用于存储已被虚拟机加载的类的元数据、常量、静态变量、即时编译器编译后的代码等数据。
5. Run-Time Constant Pool（运行时常量池）【线程共享】：是方法区的一部分，用于存放数字字面量与符号引用（类和方法的全限定名）。程序运行是，会将符号引用转换成直接引用。符号引用是名字，直接引用是地址。
6. Native Method Stacks（本地方法栈）【线程私有】：在本地方法的执行过程中，会使用到本地方法栈。和 Java 虚拟机栈十分相似。

![JVM_run_time_data_area](_res/JVM_run_time_data_area.png)

HotSpot java8 layout:

````text
JVM内存（Java 8+）
├── 堆（Heap） - 线程共享，存储对象实例
│   ├── 年轻代（Young Generation） - 新创建对象所在区域
│   │   ├── 伊甸园区（Eden） - 对象首次分配区域
│   │   └── 幸存者区（Survivor Spaces） - 2个，存放Minor GC后存活的对象
│   │       ├── Survivor 0（S0/From区）
│   │       └── Survivor 1（S1/To区）
│   ├── 老年代（Old Generation） - 存放长期存活对象
│   ├── 静态变量（存储在堆内存的Class对象内部）
│   └── 字符串常量池（String Table）
│       ├── 字符串字面量对象（"hello"等）的地址
│       └── intern()方法放入的字符串对象
│
├── 元空间（Metaspace） - 线程共享，取代永久代，使用本地内存，防止OOM
│   ├── 类元信息（Class Metadata） - 类结构、字段、方法信息等
│   ├── 方法字节码（Method Code） - 编译后的方法字节码
│   └── 运行时常量池（Runtime Constant Pool） - 符号引用、数字字面量
│
├── 虚拟机栈（JVM Stacks） - 线程私有，方法执行内存模型
│   ├── 栈帧（Stack Frames） - 每个方法对应一个栈帧
│   │   ├── 局部变量表（Local Variables） - 方法局部变量
│   │   ├── 操作数栈（Operand Stack） - 计算中间结果
│   │   ├── 动态链接（Dynamic Linking）
│   │   └── 方法返回地址（Return Address）
│   └── ...（每个线程独立）
│
├── 本地方法栈（Native Method Stacks） - 线程私有，Native方法执行
│
└── 程序计数器（Program Counter Register） - 线程私有，当前指令地址
````

对象生命周期：

1. 新对象创建 → Eden区（年轻代）
2. 第一次Minor GC存活 → Survivor区（年轻代）
  a. Minor GC只清理年轻代（Eden区 + Survivor区）的垃圾回收。
  b. 简单说：专门打扫"年轻人区域"的保洁工作，只清理新创建的对象，速度快但频率高。
3. 多次GC后年龄达标 → 老年代（还有一种可能就是对象是一个体积较大的对象，当然这个对象大小的阈值是可以配置的。当创建的对象大小超过了阈值，会直接进入老年代。）

### 设计模式

经典设计模式：

1. GoF设计模式：《Design Patterns: Elements of Reusable Object-Oriented Software》
2. 架构设计模式（Architectural Pattern）：主要用于软件系统的整体架构设计，包括多层架构、MVC架构、微服务架构、REST架构和大数据架构等。
3. 企业级设计模式（Enterprise Pattern）：主要用于企业级应用程序设计，包括基于服务的架构（SOA）、企业集成模式（EIP）、业务流程建模（BPM）和企业规则引擎（BRE）等。
4. 领域驱动设计模式（Domain Driven Design Pattern）：主要用于领域建模和开发，包括聚合、实体、值对象、领域事件和领域服务等。
5. 并发设计模式（Concurrency Pattern）：主要用于处理并发性问题，包括互斥、线程池、管道、多线程算法和Actor模型等。
6. 数据访问模式（Data Access Pattern）：主要用于处理数据访问层次结构，包括数据访问对象（DAO）、仓库模式和活动记录模式等。

super(实参); 主要应用是：当父类中的属性是私有的，子类构造方法中无法直接给父类的属性赋值，通过 super(实参);来调用父类的构造方法完成赋值。

抽象类是半抽象的，接口是完全抽象的。接口没有构造方法，也无法实例化。

### 异常

JDK 中定义了很多异常类，这些类对应了各种各样可能出现的异常事件，所有异常对象都是派生于`Throwable`类的一个实例。如果内置的异常类不能够满足需要，还可以创建自己的异常类。

`Thorwable`类（表示可抛出）是所有异常和错误的超类，两个直接子类为`Error`和`Exception`，分别表示错误和异常。

![exception](_res/exception.png)

`Throwable`类是所有异常或错误的超类，它有两个子类：`Error`和`Exception`，分别表示错误和异常。其中异常`Exception`又分为运行时异常(`RuntimeException`)和编译时异常。

Error和运行时异常，因为程序在编译时不检查这种异常，所以又称为 **未检查异常(Unchecked Exception)** 。

编译时异常，因为程序在编译时异常可以被检查出，所以又称为**检查异常(Checked Exception)**

Throwable常用方法介绍：

| 方法名 | 描述 |
| :--- | :--- |
| public String getMessage() | 返回此throwable的详细消息字符串。 |
| public String toString() | 返回此throwable的简短描述 |
| public void printStackTrace() | 打印异常的堆栈的跟踪信息 |

### 自动装箱缓存问题

针对整数型的包装类，如果整数值在[-128, 127]之间时，那么触发自动装箱机制的时候，默认会从“缓冲池”中取出一个包装类对象并返回，而不会创建一个新的包装类对象并返回；

如果整数值在[-128, 127]之外时，那么触发自动装箱机制的时候，则就会创建一个新的包装类对象并返回，而不会从“缓冲池”中取出一个包装类对象并返回。

在实际业务中，大部分使用的数字都很小（比如 0, 1, -1, 用户的年龄, 数量等）。如果每次使用这些小数字都去堆内存里 new 一个对象，不仅耗时，还会给垃圾回收器（GC）带来巨大压力。

下面是jdk源码：

````java
public static Integer valueOf(int i) {
    // 如果数值在 -128 到 127 之间（默认情况下）
    if (i >= IntegerCache.low && i <= IntegerCache.high)
        // 直接从缓存数组里掏出已经建好的对象返回
        return IntegerCache.cache[i + (-IntegerCache.low)];

    // 否则，new 一个新对象
    return new Integer(i);
}
````

### 字符串理解

````java
// 创建了几个对象（5个）
// "a"、"b"、new String("b")导致堆中1个、s1+s2拼接的时候底层有一个StringBuilder对象、拼接之后生成一个新String对象。
String s1 = "a";
String s2 = new String("b");
String s3 = s1 + s2;

// 程序执行结果是？
String s1 = "ab";
final String s2 = "b";
String s3 = "a" + s2;
System.out.println(s1 == s3); // true

public static void main(String[] args){
    String s1 = "ab";
    final String s2 = getB();
    String s3 = "a" + s2;
    System.out.println(s1 == s3); // false
}

public static String getB(){
    return "b";
}
````

### 常用类

System类我们称之为“系统工具类”，在System类中只存在“静态属性”和“静态方法”，因此System类就无需被实例化，那么System类的构造方法使用了private关键字修饰。

System类提供了标准输入流、标准输出流和标准错误输出流，也是Java中最底层的类。

````java
public enum Season {
    SPRING, SUMMER, AUTUMN, WINTER;
}
````

enum的语法结构尽管和class的语法不一样，但是我们将枚举反编译后，发现所有的

枚举都隐式的继承于java.lang.Enum抽象类。也就意味着，枚举类实质上还是一个类，并且所有的枚举类都采用final修饰。
而枚举中的所有枚举值，本质上都是枚举类型的全局静态常量，也就是默认都采用public static final来修饰（可以通过反编译查看）。

````java
public final class Season extends java.lang.Enum {
    public static final Season SPRING;
    public static final Season SUMMER;
    public static final Season AUTUMN;
    public static final Season WINTER;
    public static Season[] values();
    public static Season valueOf(String str);
    static {}
}
````

### 数据结构与集合

![overview](_res/overview.png)

### Thread Basis

非静态同步方法 (synchronized)：锁的是当前对象实例（this）。每个 new 出来的对象都有自己的一把锁。

静态同步方法 (static synchronized)：锁的是当前类的 Class 对象。

在 Java 中，创建线程主要有 **4 种**方式。前两种是传统方式，第三种是带有返回值的高级方式，第四种是现代企业开发的主流：

1. **继承 Thread**：最简单，但不推荐，因为无法多继承。
2. **实现 Runnable**：最常用，解耦好，推荐。
3. **实现 Callable**：需要返回值时使用，配合 `FutureTask`。
4. **线程池**：**企业级开发的核心**，性能最好，管理最规范。

#### 方式一：继承 `Thread` 类

这是最基础的方式。创建一个类继承 `Thread`，并重写 `run()` 方法。

```java
// 1. 继承 Thread
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("线程执行了: " + Thread.currentThread().getName());
    }
}

public class Main {
    public static void main(String[] args) {
        MyThread t1 = new MyThread();
        t1.start(); // 启动线程 (不能调用 run())
    }
}
```

- **优点**：代码简单直接。
- **缺点**：Java 是单继承，继承了 `Thread` 就无法再继承其他类，灵活性差。

#### 方式二：实现 `Runnable` 接口

因为 Java 支持多实现，这种方式比继承 `Thread` 更灵活，可以实现**任务与线程的解耦**。

```java
// 1. 实现 Runnable
class MyRunnable implements Runnable {
    @Override
    public void run() {
        System.out.println("线程执行了: " + Thread.currentThread().getName());
    }
}

public class Main {
    public static void main(String[] args) {
        MyRunnable task = new MyRunnable();
        // 2. 将任务作为参数传给 Thread
        Thread t1 = new Thread(task, "自定义线程名");
        t1.start();

        // 也可以用 Lambda 表达式简化：
        // new Thread(() -> System.out.println("Lambda线程")).start();
    }
}
```

- **优点**：避免了单继承的局限性，适合多个线程共享同一个任务资源。
- **缺点**：没有返回值，无法抛出受检异常。

#### 方式三：实现 `Callable` 接口 + `FutureTask`（带返回值）

如果你需要线程执行完后**返回结果**，或者需要**抛出异常**，前面的方式就做不到了，必须用 `Callable`。

```java
import java.util.concurrent.Callable;
import java.util.concurrent.FutureTask;

public class Main {
    public static void main(String[] args) throws Exception {
        // 1. 定义任务 (Callable 带有泛型，表示返回值的类型)
        Callable<Integer> task = () -> {
            System.out.println("正在计算...");
            Thread.sleep(1000);
            return 100 + 200; // 返回结果
        };

        // 2. 用 FutureTask 包装 Callable
        FutureTask<Integer> futureTask = new FutureTask<>(task);

        // 3. 启动线程
        new Thread(futureTask).start();

        System.out.println("主线程继续做别的事...");

        // 4. 获取结果 (futureTask.get() 会阻塞，直到线程执行完毕并返回结果)
        Integer result = futureTask.get();
        System.out.println("获取到计算结果: " + result);
    }
}
```

- **优点**：有返回值，可以抛出异常，还能通过 `FutureTask.isDone()` 判断任务是否完成。
- **缺点**：写起来相对繁琐。

#### 方式四：使用线程池

原因很简单：每次 `new` 都要在操作系统底层创建真实的物理线程，销毁也要回收，极其消耗性能。高并发下会直接导致内存溢出（OOM）。所以必须使用**线程池**来复用线程。

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {
        // 1. 创建固定大小为 3 的线程池
        // (注：实际开发中建议用 ThreadPoolExecutor 手动创建)
        ExecutorService pool = Executors.newFixedThreadPool(3);

        // 2. 提交任务 (使用 Runnable)
        for (int i = 1; i <= 5; i++) {
            final int taskId = i;
            pool.submit(() -> {
                System.out.println("任务 " + taskId + " 在 " +
                Thread.currentThread().getName() + " 执行");
            });
        }

        // 3. 关闭线程池
        pool.shutdown();
    }
}
```

- **优点**：线程复用，降低资源消耗；提高响应速度；控制最大并发数；提供定时执行等高级功能。
- **核心**：在 `Spring Boot` 中写的 `@Async` 或者 Tomcat 底层处理 HTTP 请求，本质上全是在用线程池。

### 多线程单例模式

在 Java 中，最经典的 **线程不安全的单例模式** 是 **“懒汉式”（Lazy Initialization）**。

#### 直接加锁

```java
public static synchronized UnsafeSingleton getInstance() { ... }
```

- **缺点**：`synchronized` 锁住了整个方法，每次调用都会加锁，性能差。

#### 双重检查锁定 DCL（Double-Checked Locking）

经典的多线程单例写法：

```java
public class SafeSingleton {
    // volatile 防止指令重排
    private static volatile SafeSingleton instance;

    private SafeSingleton() {}

    public static SafeSingleton getInstance() {
        if (instance == null) { // 第一次检查：避免每次都加锁
            synchronized (SafeSingleton.class) {
                if (instance == null) { // 第二次检查：防止多个线程同时排队进入
                    instance = new SafeSingleton();
                }
            }
        }
        return instance;
    }
}
```

#### 静态内部类

利用 JVM 的类加载机制保证线程安全，而且做到了延迟加载。

```java
public class HolderSingleton {
    private HolderSingleton() {}

    // 静态内部类在 HolderSingleton 被加载时不会立刻初始化
    // 只有第一次调用 getInstance() 时，JVM 才会去加载内部类，且类加载过程是绝对加锁、线程安全的
    private static class InstanceHolder {
        private static final HolderSingleton INSTANCE = new HolderSingleton();
    }

    public static HolderSingleton getInstance() {
        return InstanceHolder.INSTANCE;
    }
}
```

#### 枚举

枚举是编译成一个继承自 java.lang.Enum 的 final 类，实例化枚举不能被反射

```java
public enum EnumSingleton {
    INSTANCE;
    // 天然线程安全，还能防止反射破坏和反序列化破坏
}
```

枚举有一个硬伤：不支持延迟加载（Lazy Loading）。

### Stream API

一个完整的 Stream 流水线包含三个部分：

1. **创建 Stream**：把数据源（集合、数组）转成流。
2. **中间操作（Intermediate Operations）**：处理数据，如过滤、映射、排序。**（返回的还是 Stream，可以链式调用）**
3. **终端操作（Terminal Operations）**：触发执行，如收集、打印、统计。**（没有终端操作，中间操作根本不会执行，这叫“惰性求值”）**

```java
List<String> list = Arrays.asList("apple", "banana", "cherry", "date");

List<String> result = list.stream() // 1. 创建流
    .filter(s -> s.length() > 5)    // 2. 中间操作：过滤长度 > 5 的
    .map(String::toUpperCase)       // 2. 中间操作：转大写
    .sorted()                       // 2. 中间操作：排序
    .collect(Collectors.toList());  // 3. 终端操作：收集成 List

// result = [BANANA, CHERRY]
```

高频中间操作 (Intermediate)

- `filter(Predicate)`：过滤
- `map(Function)`：映射/转换。
- `flatMap(Function)`：扁平化。把流中的每个元素展开成一个新流，再把所有流合并成一个大流。
- `distinct()`：去重（基于 `equals` 和 `hashCode`）。
- `sorted()`：排序。无参为自然排序，带参（Comparator）为自定义排序。
- `limit(n)` / `skip(n)`：限制数量 / 跳过前 n 个。

高频终端操作 (Terminal)

- `collect(Collectors.xxx)`：最强大的收集器。
  - `.collect(Collectors.toList())`
  - `.collect(Collectors.toSet())`
  - `.collect(Collectors.groupingBy(...))`
- `forEach(Consumer)`：遍历处理。
- `reduce(BinaryOperator)`：归约/聚合。
- `count()`：统计数量。
- `anyMatch` / `allMatch` / `noneMatch`：短路判断，是否至少有一个匹配、是否全部匹配等。

1. Stream 只能消费一次！一旦调用了终端操作（或者被遍历过），这个 Stream 就关闭了。再调用会抛出 `IllegalStateException`。
2. 惰性求值：如果只写了 `stream.filter(x -> x > 5)` 而没有终端操作，代码**什么都不会干**。因为 Stream 在等你下达最后执行的命令。
3. 不要用 Stream 替代普通的 `for` 循环
    - 对于极简的操作（比如只是遍历打印，或者简单的数组求和），老老实实写 `for` 循环，性能最高，JIT 优化最好。
    - 对于复杂的转换、过滤、分组，用 Stream，代码可读性高。
4. 并行流 `parallelStream()` 只适合无状态、无共享变量、数据量大且纯 CPU 计算的场景（比如对几十万条数据做大数字运算）。

## sql

### sql基础

#### DQL：数据查询语言

- **`SELECT`**：挑选列
- **`FROM`**：指定去哪张表里查
- **`WHERE`**：过滤条件
- **`GROUP BY`**：分组
- **`HAVING`**：分组后的过滤
- **`ORDER BY`**：排序（`ORDER BY age ASC` 升序，`ORDER BY age DESC` 降序）
- **`LIMIT`**：限制返回条数，常用于分页
- **`DISTINCT`**：去重
- **`JOIN`**：连表查询
  - `INNER JOIN`（内连接）：只保留两表匹配的行。
  - `LEFT JOIN`（左连接）：保留左表所有行，右表没数据的补 `NULL`。
  - `RIGHT JOIN`（右连接）：保留右表所有行。
- **`AS`**：起别名

PS：`WHERE` 不能用聚合函数，必须用 `HAVING`

#### DML：数据操作语言

用来修改表里的数据行

- **`INSERT INTO`**：插入数据
  - 如：`INSERT INTO student (id, name, age) VALUES ('001', '张三', 20);`
- **`UPDATE`**：更新数据
  - 如：`UPDATE student SET age = 21 WHERE id = '001';`
- **`DELETE`**：删除数据
  - 如：`DELETE FROM student WHERE id = '001';`

#### DDL：数据定义语言

用来操作表的**结构（表级别）**，执行通常不可逆

- **`CREATE TABLE`**：建表
  - 如：`CREATE TABLE student (id TEXT PRIMARY KEY, name TEXT);`
- **`ALTER TABLE`**：修改表结构
  - 如：`ALTER TABLE student ADD COLUMN gender TEXT;`
- **`DROP TABLE`**：彻底删掉整张表
- **`TRUNCATE TABLE`**：清空表内所有数据，但保留表结构（比 `DELETE` 快，但不支持事务回滚）

#### DCL：数据控制与事务

- **`BEGIN` / `START TRANSACTION`**：开启事务。
- **`COMMIT`**：提交事务（真正写入磁盘）。
- **`ROLLBACK`**：回滚事务（撤销未提交的修改）。
- **`GRANT` / `REVOKE`**：授予/撤销用户的权限。

#### 约束关键字

- **`PRIMARY KEY`**：主键（唯一且不能为空）
- **`FOREIGN KEY`**：外键（保证关联数据的完整性）
- **`NOT NULL`**：该列不能为空
- **`UNIQUE`**：该列的值必须唯一
- **`DEFAULT`**：设置默认值
- **`AUTO_INCREMENT`**：自增

#### 条件与逻辑关键字（配合 WHERE 使用）

- **`AND` / `OR`**：逻辑与 / 逻辑或
- **`NOT`**：取反
- **`IN`**：包含
- **`BETWEEN ... AND ...`**：在某范围内（如 `WHERE age BETWEEN 18 AND 25`）。
- **`LIKE`**：模糊查询（`%` 代表任意字符，`_` 代表单个字符。如 `WHERE name LIKE '张%'`）。
- **`IS NULL` / `IS NOT NULL`**：判断空值。

#### 聚合函数

- **`COUNT()`**：计数。
- **`SUM()`**：求和。
- **`AVG()`**：求平均值。
- **`MAX()`**：求最大值。
- **`MIN()`**：求最小值。

#### 执行顺序

| 书写顺序 | 执行顺序 |
| :--- | :--- |
| `SELECT` | 6. **`SELECT`** (提取列、计算别名) |
| `FROM` | 1. **`FROM`** (定位数据表) |
| `JOIN ... ON ...` | 2. **`JOIN ... ON ...`** (连表) |
| `WHERE` | 3. **`WHERE`** (过滤原始行) |
| `GROUP BY` | 4. **`GROUP BY`** (分组) |
| `HAVING` | 5. **`HAVING`** (过滤分组) |
| `ORDER BY` | 7. **`ORDER BY`** (排序) |
| `LIMIT` | 8. **`LIMIT`** (截取) |

通俗的比喻：做饭

- **FROM**：去菜市场买食材（定位表）。
- **WHERE**：择菜、洗菜，把烂叶子扔掉（过滤不符合条件的行）。
- **GROUP BY**：把菜分类，放不同的盘子（按某种规则分组）。
- **HAVING**：挑出那些分量不足的盘子（过滤组）。
- **SELECT**：开始炒菜，把食材变成菜品（提取列、计算）。
- **ORDER BY**：按照口味轻重摆放菜品（排序）。
- **LIMIT**：最后端上桌指定数量的菜（截取结果）。

### sql语句的执行简析

数据库底层其实是一个复杂的 C/C++ 程序

sql语句的执行主要分为三大战役：解析、优化、执行。

#### 解析阶段

数据库首先要像编译器一样处理它：

- 词法与语法分析
- 生成抽象语法树 (AST)

#### 优化阶段

数据库有一个“成本优化器（Cost-Based Optimizer）”。

- 查统计信息（哪张表有多大，哪列建了索引）。
- 决定：走全表扫描？还是走索引？如果有 JOIN，先查哪张表？最终生成一个最高效的“执行计划（Execution Plan）”。

#### 执行阶段

按照执行计划，调用底层的存储引擎，去磁盘或内存里把数据一行行取出来

### 数据在底层的物理结构

#### 页（Page）—— 最小的 IO 单位

磁盘读写极慢，数据库按**“页”**（Page）来读取。SQLite 默认一页是 4KB，MySQL 默认是 16KB。一页里能装几十到几百条数据。

#### B+ 树 —— 索引与表的结构

SQLite 的表（有 rowid 的表）底层就是一棵 **B+ 树**。

- **非叶子节点**：只存键值（如 rowid）
- **叶子节点**：存真实的数据
- **链表相连**：所有叶子节点用双向链表连起来，适合范围查询（比如 `WHERE id > 10`）。

### SQL 查询的几种方式

如执行`WHERE name = '张三'`

#### 全表扫描 (Full Table Scan)

如果 `name` 没有索引，数据库会从 B+ 树的第一个叶子节点开始，顺着链表往后遍历并比较。

- **C++ 视角**：就是拿个指针，从链表头 `while(p != nullptr)` 一直遍历到底。耗时极长。

#### 索引扫描 + 回表 (Index Scan)

如果 `name` 建了索引。SQLite 会在底层额外维护一棵 `name` 的 B+ 树。

1. 查索引树：数据库先在 `name` 的 B+ 树里，通过二分查找找到 `'张三'`。这个节点里存着张三的 `rowid`
2. 回表：拿到rowid后，数据库再次回到主表里，定位到rowid这个节点，把整行数据取出来

#### 覆盖索引 (Covering Index)

如果一个索引已经包含某次查询所需要的全部数据，那么数据库就可以直接从索引中获取查询结果，无需回表。

这种情况下，该索引就构成了此次查询的覆盖索引（Covering Index）。

### PS：SQLite 的VDBE

SQLite 把 SQL 编译成了**字节码**。

当 SQLite 解析完 SQL 后，会生成一段类似于 Java 字节码或汇编代码的指令集，
然后交给**VDBE (Virtual Database Engine)** 虚拟机来执行。

虚拟机把“复杂 SQL 逻辑”和“底层 B+ 树读写”解耦了。

## JPA 实体关联映射

需要区分几个层次

- 内存中的Java 对象集合
- JPA 实体生命周期
- 数据库记录

### 设置默认值

默认情况下，需要应用程序在持久化之前提供主键值。

| GenerationType | 实现方式 |
| :--- | :--- |
| IDENTITY | 数据库插入时生成主键 |
| SEQUENCE | 数据库序列 |
| TABLE | 额外的表维护主键 |
| AUTO | 由持久化提供者选择 |
| UUID | 生成 UUID |

`@ColumnDefault`与其他的区别

| 写法 | 作用层面 |
| :--- | :--- |
| `private Long version = 0L;` | Java 对象初始化 |
| `@ColumnDefault("0")` | Hibernate DDL 默认值声明 |
| `SQL DEFAULT 0` | 数据库默认值 |
| `@Version` | JPA 乐观锁版本管理 |

### entityManager

| 操作 | 职责 |
| :--- | :--- |
| `persist()` | 将新实体纳入持久化管理 |
| `flush()` | 将持久化上下文中的待处理变更同步到数据库 |
| `commit()` | 提交数据库事务 |
| `clear()` | 清空持久化上下文，分离实体 |
| `close()` | 清空持久化上下文，分离实体，关闭 Session |

需要特别注意：使用 `GenerationType.IDENTITY` 时，Hibernate 通常需要提前执行 INSERT，以获得数据库生成的主键。

因此，不能认为所有 INSERT 都一定发生在 `flush()` 时。

### 故障排查

遇到 Lombok 相关的 cannot find symbol 错误，可以按照以下顺序排查：

1. 检查源代码中的 Lombok 注解。
2. 使用 javap 检查实际字节码。
3. 使用 mvn clean compile 排除旧编译产物。
4. 如果仍然失败，再检查注解处理器配置和 JDK 兼容性。

### Dirty checking

Dirty Checking（脏检查）是 Hibernate 自动检测受管理实体属性变化，并将变化同步到数据库的机制。

Hibernate 通常通过比较实体当前状态与之前保存的状态快照来检测变化，也可以利用字节码增强进行属性变更跟踪。

脏检查不仅能够检测普通属性变化，也能够检测实体关联属性的变化。

| 实体状态 | 调用 Setter | 是否会被自动同步 |
| :--- | :--- | :--- |
| Transient（瞬时） | 可以 | 否 |
| Managed（受管理） | 可以 | 正常 Flush 时同步 |
| Detached（游离） | 可以 | 否 |

### 关联关系维护方

修改 Inverse Side（反向关联方），不会改变数据库中的外键关系。

只修改双向关联中的任意一端，都可能造成 Java 内存中的对象关系不一致。

![modify_three_times](_res/modify_three_times.png)

1. 从旧课程的集合中移除 Enrollment
2. 修改 Enrollment 的 Course 引用
3. 将 Enrollment 添加到新课程集合

可以将这些操作封装在实体内部，这就是 Association Helper Method（关联辅助方法）。

### JPA多对多映射关系

在 JPA 中实现多对多映射，主要有**两种方式**。取决于**中间表是否只包含两个外键**，还是**包含了额外的业务字段**。

#### `@ManyToMany`（隐式中间表）

**适用场景**：两张表之间是非常纯粹的关联关系，中间表**只有**关联双方的两个外键（比如“用户”和“角色”的关联，中间表只有 `user_id` 和 `role_id`）。

不需要手动写中间表对应的实体类，JPA 会通过 `@JoinTable` 自动帮你生成。

```java
@Entity
public class Student {
    @Id
    @GeneratedValue
    private Long id;
    private String name;

    @ManyToMany(fetch = FetchType.LAZY)
    @JoinTable(
        name = "student_course", // 自动生成的中间表名
        joinColumns = @JoinColumn(name = "student_id"), // 本表外键
        inverseJoinColumns = @JoinColumn(name = "course_id") // 对方表外键
    )
    private Set<Course> courses = new HashSet<>();
}

@Entity
public class Course {
    @Id
    @GeneratedValue
    private Long id;
    private String title;

    @ManyToMany(mappedBy = "courses", fetch = FetchType.LAZY)
    private Set<Student> students = new HashSet<>();
}
```

#### 显式定义中间实体（两个一对多）

**适用场景**：除了关联关系外，你还需要在中间表里**记录额外的数据**（比如学生选课的时间、成绩；或者用户点赞文章的时间）。

将多对多关系拆解为两个 `@ManyToOne`（以及对应的 `@OneToMany`）。中间表升级成了一个真正的实体类。

```java
@Entity
public class Student {
    @Id
    @GeneratedValue
    private Long id;
    private String name;

    // 放弃 @ManyToMany，改为一对多
    @OneToMany(mappedBy = "student", cascade = CascadeType.ALL)
    private Set<Enrollment> enrollments = new HashSet<>();
}

@Entity
public class Course {
    @Id
    @GeneratedValue
    private Long id;
    private String title;

    @OneToMany(mappedBy = "course", cascade = CascadeType.ALL)
    private Set<Enrollment> enrollments = new HashSet<>();
}

// 中间表升级为实体类
@Entity
public class Enrollment {
    @Id
    @GeneratedValue
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "student_id")
    private Student student;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "course_id")
    private Course course;

    // 额外的业务字段
    private LocalDate enrollDate;
    private Integer score;
}
```

| 特性 | 直接 ManyToMany | 显式中间实体 |
| :--- | :--- | :--- |
| 需要数据库中间表 | 是 | 是 |
| 需要 Java 中间实体 | 否 | 是 |
| 映射代码量 | 较少 | 较多 |
| 管理关联附加属性 | 不方便 | 支持 |
| 单独查询关联记录 | 不方便 | 支持 |
| 独立管理关联生命周期 | 不方便 | 支持 |
| 业务扩展能力 | 较低 | 较高 |

### Cascade 与 orphanRemoval

Cascade（级联操作）用于描述：当对一个实体执行生命周期操作时，是否将该操作传播给关联实体。

CascadeType 的六种类型

| 类型 | 传播的操作 |
| :--- | :--- |
| `PERSIST` | 持久化新实体 |
| `MERGE` | 合并实体状态 |
| `REMOVE` | 删除实体 |
| `REFRESH` | 从数据库刷新实体状态 |
| `DETACH` | 将实体从持久化上下文分离 |
| `ALL` | 以上五种操作全部传播 |

默认情况下，`@OneToMany`、`@ManyToOne` 和 `@ManyToMany` 都不配置任何级联操作。

可以同时配置多种级联操作：

````java
cascade = {
    CascadeType.PERSIST,
    CascadeType.MERGE
}
````

| 机制 | 解决的问题 |
| :--- | :--- |
| `mappedBy` | 谁负责维护关联关系 |
| `FetchType` | 何时加载关联数据 |
| `CascadeType` | 是否传播实体生命周期操作 |
| `Dirty Checking` | 如何检测并同步受管理实体的变化 |

四种机制相互独立，不能混为一谈。

例如，反向关联方虽然不负责更新外键，但仍然可以配置 Cascade。

### spring test 中不同注解的职责

| 注解 | 作用 | 是否提供默认回滚 |
| :--- | :--- | :--- |
| `@Test` | 声明 JUnit 测试方法 | 否 |
| `@SpringBootTest` | 加载 Spring 应用上下文 | 否 |
| `@Transactional` | 在 Spring 测试中开启测试事务 | 是 |
| `@Rollback(true)` | 显式指定测试事务回滚 | 是 |
| `@Rollback(false)` | 禁用默认回滚 | 否 |
| `@Commit` | 测试结束时提交事务 | 否 |

### orphanRemoval 孤儿删除

假设学生退掉一门课程，但学生本身并没有被删除。

执行：

````java
student.getEnrollments().remove(enrollment);
````

即使配置了 `CascadeType.REMOVE`，`Hibernate` 也不会仅凭这个集合操作删除 `Enrollment` 记录。

因为我们没有调用 `entityManager.remove(student)`，所以没有触发 `REMOVE` 级联。

而 `orphanRemoval = true` 正是用于处理这种关联解除场景的机制。

| 特性 | CascadeType.REMOVE | orphanRemoval |
| :--- | :--- | :--- |
| 删除父实体时删除子实体 | 是 | 是 |
| 从关联集合移除子实体时删除子实体 | 单独配置时不会 | 是 |
| 是否必须删除父实体才能触发 | 是 | 否 |
| 默认启用 | 否 | 否 |
| 主要用途 | 传播删除操作 | 管理依附于父实体的子实体生命周期 |

`orphanRemoval` 不是 `CascadeType` 的一种，而是独立的关联映射配置属性。

> [!NOTE]
> 根据 Jakarta Persistence 规范，当 orphanRemoval = true 时，
> 删除父实体也会向关联子实体传播删除操作，不需要额外声明 CascadeType.REMOVE

### 数据库级联和JPA级联

JPA 级联配置：

```java
@OneToMany(cascade = CascadeType.REMOVE)
```

数据库级联配置：

```sql
FOREIGN KEY(student_id)
REFERENCES student(id)
ON DELETE CASCADE
```

两种机制的区别

| 对比项目 | JPA Cascade.REMOVE | ON DELETE CASCADE |
| :--- | :--- | :--- |
| 所属层次 | ORM | 数据库 |
| 执行者 | Hibernate | SQLite |
| 配置位置 | Java 实体映射 | 数据库外键约束 |
| 触发条件 | JPA 实体删除操作 | 数据库父记录删除 |
| 直接执行 SQL 能否触发 | 否 | 是 |
| 是否负责管理 Java 实体状态 | 是 | 否 |
| 是否需要 JPA | 是 | 否 |

数据库并不知道 Java 实体的生命周期，Hibernate 的级联配置也**不能代替**数据库外键约束。

### FetchType

FetchType解决的是Hibernate 在什么时候加载关联实体

JPA 提供两种关联加载策略：

| 加载策略 | 含义 |
| :--- | :--- |
| `FetchType.EAGER` | 要求关联数据被及时加载 |
| `FetchType.LAZY` | 提示持久化提供者延迟加载关联数据 |

![fetchtype_example](_res/fetchtype_example.png)

| 关联注解 | 默认 FetchType |
| :--- | :--- |
| `@ManyToOne` | EAGER |
| `@OneToOne` | EAGER |
| `@OneToMany` | LAZY |
| `@ManyToMany` | LAZY |

### Hibernate Proxy代理对象

在下面情景里面：

在LAZY模式下，Hibernate 虽然没有查询 Student 表，但是已经通过 student_id 获得了 Student 的主键。

因此，Hibernate 可以构造一个持有主键信息的代理对象，而不需要立即加载完整的 Student 实体。

![fetch_lazy_notice](_res/fetch_lazy_notice.png)

| 对比项目 | Repository Proxy | Hibernate Proxy |
| :--- | :--- | :--- |
| 代理目标 | Repository 接口 | Entity 实体 |
| 主要目的 | 实现数据访问方法 | 延迟加载实体 |
| 典型实现 | JDK 动态代理 | Byte Buddy 生成子类 |
| 拦截内容 | Repository 方法调用 | 实体方法调用 |

代理对象的初始化改变的是内部状态，而不是对象的运行时类型。

两个重要接口：

| 接口 | 主要职责 |
| :--- | :--- |
| `HibernateProxy` | 提供 Hibernate 实体代理相关操作，包括获取 LazyInitializer |
| `ProxyConfiguration` | 支持代理拦截器的配置与方法调用拦截 |

### Hibernate 单值关联延迟加载

下面是一个简化的逻辑结构图：

![lazy_initlizer](_res/lazy_initlizer.png)

![lazyinitlizer_explain](_res/lazyinitlizer_explain.png)

### Hibernate 持久化集合与延迟初始化

Hibernate 对单值关联和集合关联采用不同的延迟加载机制。

![comparison_of_hibernate_proxy](_res/comparison_of_hibernate_proxy.png)

| 对比项目 | 单值关联 | 集合关联 |
| :--- | :--- | :--- |
| 典型实现 | HibernateProxy | PersistentCollection |
| 加载对象 | 单个实体 | 关联集合 |
| 典型触发操作 | getName() | size()、get() |
| 延迟初始化 | 支持 | 支持 |
| 关联 Session | 是 | 是 |

Hibernate 提供了多种持久化集合实现：

| 实现类 | 对应集合语义 |
| :--- | :--- |
| `PersistentBag` | 无序、允许重复的集合 |
| `PersistentList` | 具有持久化索引的列表 |
| `PersistentSet` | Set 集合 |
| `PersistentMap` | Map 集合 |

延迟初始化不具有自动递归性。

初始化集合，并不意味着初始化集合元素的全部关联属性。

例子：

初始化了`enrollments`，但是其中关联的`course`是延迟加载

| | |
| :--- | :--- |
| `enrollments.size()` | 正常 |
| `enrollments.get(0)` | 正常 |
| `enrollments.get(0).getCourse()` | 正常获取代理 |
| `enrollments.get(0).getCourse().getId()` | 当前配置下正常 |
| `enrollments.get(0).getCourse().getName()` | 抛出异常 |

### OSIV(Open Session in View)

OSIV**一般不建议开启**

OSIV 全称 Open Session In View。在 Spring JPA 环境中，对应的实现通常是 Open EntityManager In View。

它的核心作用是将 EntityManager 的生命周期延长至整个 Web 请求处理过程，而不是仅限于 Service 事务内部。

![OSIV](_res/OSIV.png)

OSIV 延长的是**持久化上下文**的生命周期，而不是数据库事务的生命周期。

OSIV的优点是允许 Controller 或 JSON 序列化阶段访问尚未初始化的关联属性，减少延迟加载异常，简化部分开发工作。

| 缺点 | 解释 |
| :--- | :--- |
| 隐式 SQL | 普通 getter 可能触发查询 |
| N+1 查询 | 遍历关联对象时逐个初始化 |
| 数据一致性风险 | 不同查询可能处于不同数据库事务 |
| 分层职责模糊 | Controller 间接执行数据库查询 |
| 资源管理复杂 | 数据库连接使用时机更难预测 |

## Jackson 序列化机制

Jackson 是 Java 生态中的一套数据处理库。在 Spring Web 中，它主要负责 Java 对象与 JSON 数据之间的转换。

| 操作 | 转换方向 | 典型场景 |
| --------------------- | ----------- | ------------- |
| Serialization（序列化） | Java → JSON | HTTP Response |
| Deserialization（反序列化） | JSON → Java | HTTP Request |

Jackson 的核心模块主要有三个：

| 模块 | 职责 |
| ------------------- | ------------------- |
| jackson-core | JSON 底层读写、流式处理 |
| jackson-annotations | 提供控制转换行为的注解 |
| jackson-databind | Java 对象与 JSON 的数据绑定 |

假设我们有如下 Java 类，不涉及 Spring、Hibernate 或数据库：

```java
public class Student {

    private String id = "002";

    private String name = "李四";

    private Integer age = 21;

    public String getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public Integer getAge() {
        return age;
    }
}
```

Jackson 可以通过 `ObjectMapper` 将其转换为 JSON。

```java
String json = mapper.writeValueAsString(new Student());
```

得到类似结果：

```json
{
    "id": "002",
    "name": "李四",
    "age": 21
}
```

那么，Jackson 是如何知道这个对象有哪些属性的？

Jackson 默认不是扫描所有 public 方法并执行，而是根据 JavaBean 属性命名规则（JavaBeans Convention） 识别哪些方法属于属性访问器。

对于普通 JavaBean，Jackson 默认识别的 getter 通常满足以下条件：

- 方法为 public。
- 不接收任何参数。
- 具有返回值。
- 方法名符合 `getXxx()` 或布尔属性的 `isXxx()` 命名规则。

`@JsonIgnore` 默认影响的是整个逻辑属性，而不仅仅是被标注的 Java 成员。

### Jackson 内部序列化流程

![jackson](_res/jackson.png)

这是简化后的逻辑流程。实际实现还涉及序列化器缓存、属性访问器、类型处理等机制。

### Introspection（内省）

Jackson 利用 Java 反射和属性发现规则分析对象类型。

Jackson 会结合方法、字段、可见性配置和注解，建立逻辑属性模型。

### Property Discovery（属性发现）

在默认的 JavaBean 属性发现规则下：

| Java 成员 | JSON 属性 | 默认是否识别 |
| --------------------------- | ------- | ------ |
| `public String getName()` | name | 是 |
| `public Integer getAge()` | age | 是 |
| `public boolean isActive()` | active | 是 |
| `public String major` | major | 是 |
| 仅有 private 字段，无 getter | — | 通常否 |
| 普通方法 `calculateScore()` | — | 否 |

**Java 字段与 JSON 属性并不是完全等价的概念。**

例如，即使类中不存在 `description` 字段，只要存在符合规则的 getter：

```java
public String getDescription() {
    return name + "，今年" + age + "岁";
}
```

Jackson 默认也可能生成：

```json
"description": "李四，今年21岁"
```

### Serializer（序列化器）

Jackson 根据类型选择相应的序列化器

| Java 类型 | JSON 表示 |
| --- | --- |
| `String` | 字符串 |
| `Integer / Long` | 数字 |
| `Boolean` | 布尔值 |
| `List / Set` | 数组 |
| `Map` | 对象 |
| 普通 `JavaBean` | 对象 |
| `null` | `null` |

如果属性值又是一个 Java 对象，Jackson 就需要继续序列化该对象。

**这就是递归序列化产生的原因。**

### JsonGenerator

JsonGenerator 负责底层 JSON 内容的生成。

例如：

```java
generator.writeStartObject();

generator.writeStringField("id", "002");
generator.writeStringField("name", "李四");
generator.writeNumberField("age", 21);

generator.writeEndObject();
```

上层 Serializer 决定写什么，下层 JsonGenerator 负责如何写入 JSON。

### Jackson 为什么会触发 Hibernate 查询？

```java
public class Enrollment {

    @ManyToOne(fetch = FetchType.LAZY)
    private Course course;

    public Course getCourse() {
        return course;
    }
}
```

Jackson 序列化 Enrollment 时，会获取 Course 属性。

`enrollment.getCourse()` 本身不一定触发查询，它可能只是返回代理对象。

真正触发查询的是 Jackson 继续序列化 Course 时，访问了需要初始化代理的属性。

Jackson 本身并不知道这个 getter 会触发数据库查询。对于 Jackson 而言，它只是在读取一个 Java 对象的属性。

### JPA 实体与 JSON 序列化

Jackson 在默认的 Bean 序列化方式下，通常通过 getter 获取属性值。

而 Hibernate 的 getter 可能触发延迟加载。

因此，JSON 序列化不仅可能涉及 Java 对象访问，还可能间接触发数据库查询。

双向关联可能存在循环引用问题。

### DTO

直接将持久化对象交给 Jackson，导致 Jackson 决定访问哪些实体属性，可能会**存在延迟加载异常的问题**

于是考虑将数据访问的控制权交还给 Service 层，在事务边界内完成 Entity 到 DTO 的转换，并且不将实体或代理引用带入 DTO。

DTO 不会消除转换过程中的延迟加载，它只是避免转换完成后的序列化过程继续触发延迟加载。

### JPA考核验收复盘

`EntityManager.clear()` 并没有关闭 EntityManager，而是清空了持久化上下文，并解除相关实体及代理与当前上下文的关联。

因此，即使 EntityManager 仍然开放，已经脱离管理的代理也不能自动利用它完成延迟加载。

| 机制 | 能解决的问题 | 不能解决的问题 |
| :--- | :--- | :--- |
| LAZY | 推迟不必要的数据加载 | 循环引用、N+1 |
| @JsonIgnore | 忽略指定 JSON 属性 | Session 关闭后的代理初始化 |
| OSIV | 请求期间保持持久化上下文 | 循环引用、查询性能、跨事务一致性 |
| DTO | 解耦 API 与实体模型 | 自动优化 SQL、事务管理 |

| 层级 | 主要职责 |
| :--- | :--- |
| Controller | HTTP 请求处理、参数接收、响应返回 |
| Service | 业务逻辑、事务边界、数据组织与 DTO 转换 |
| Repository | 数据访问、查询定义与执行 |
| DTO | 定义 API 数据传输结构 |
| Jackson | 执行 JSON 序列化与反序列化 |

`refresh()` 是读取数据库，而不是写入数据库。

`flush()` 是更新到事务里面，但是还没有提交，可以被撤销

`rollback` 不保证恢复 Java 对象的属性值

![JPA_status](_res/JPA_status.png)

`flush` 不会解除实体管理

从 Student 集合(配置了孤儿删除)中移除 Enrollment，并不会立即使 Enrollment 进入 Detached 状态。

从集合移除 Enrollment 后、flush 之前，它仍然处于 Managed 状态。

需要区分三个层面的访问机制：

| 组件 | 当前访问方式 |
| :--- | :--- |
| Hibernate | Field Access |
| Jackson | 默认主要通过公开 getter 等可见属性 |
| 业务代码 | getter、setter、业务方法 |

需要持续巩固以下区别：

- flush 不等于 commit，也不会使实体自动脱管。
- clear 不等于 flush。
- rollback 不保证恢复 Java 对象的属性值。
- merge 返回受管理对象，而不是让原对象自动恢复管理状态。
- Java 对象关联、持久化上下文状态和数据库记录是三个不同层面。

## lab 11: Hibernate 查询机制与性能优化

在 Hibernate 中，主要接触以下三种查询语言。

| 特性 | SQL | JPQL | HQL |
| :--- | :--- | :--- | :--- |
| 全称 | Structured Query Language | Jakarta Persistence Query Language | Hibernate Query Language |
| 操作对象 | 数据库表 | Java 实体 | Java 实体 |
| 属性名称 | 数据库列名 | Entity 属性名 | Entity 属性名 |
| 标准制定者 | SQL 标准组织 | Jakarta Persistence | Hibernate |
| 数据库可移植性 | 取决于具体语法 | 较高 | 较高 |
| 执行者 | 数据库 | ORM Provider 翻译后交给数据库 | Hibernate 翻译后交给数据库 |

HQL 可以看作 JPQL 的扩展，提供了更多 Hibernate 特有的查询能力。

下面是Hibernate的查询流程：

![Hibernate_query](_res/Hibernate_query.png)

这里是示例代码

````java
// 这里e.student.id是路径表达式
// createQuery() 的第二个参数查询结果的 Java 类型。
void testJpqlByStudentId() {
    List<Enrollment> enrollments = entityManager
            .createQuery("""
                SELECT e
                FROM Enrollment e
                WHERE e.student.id = :studentId
                """, Enrollment.class)
            .setParameter("studentId", "002")
            .getResultList();

    System.out.println("Result size: " + enrollments.size());

    for (Enrollment enrollment : enrollments) {
        System.out.println("Enrollment ID: " + enrollment.getId());
    }
}
````

### SQM 和 SQL AST

Hibernate 将查询翻译划分为多个层次。

![sqm_and_sqlAst](_res/sqm_and_sqlAst.png)

| 特性 | SQM | SQL AST |
| :--- | :--- | :--- |
| 全称 | Semantic Query Model | SQL Abstract Syntax Tree |
| 抽象层次 | 实体模型 | 关系数据库模型 |
| 操作对象 | Entity | Table |
| 属性表示 | Java 属性路径 | 数据库列引用 |
| 类型信息 | Java 与映射类型 | SQL 与 JDBC 相关类型 |
| 主要职责 | 表达查询语义 | 表达待生成的 SQL 结构 |

Hibernate 根据启动时构建的**实体映射元数据（Mapping Metadata）**判断属性是否合法，而不是临时创建一个 Java 对象检查属性。

Hibernate 构建 SQM 时需要知道参数的语义及预期类型，但不需要知道参数的实际值。

因此，查询结构与参数值可以分离。这也是后续查询计划复用和参数绑定的重要基础。

Java 类的属性集合不一定等于 JPA 实体模型的属性集合。

### N+1 查询问题

#### JOIN FETCH

N+1 的本质是关联数据被逐个查询，而不是集中获取。

`EAGER` 要求提前获取关联数据，但不保证使用 JOIN，因此仍然可能产生 N+1。

`JOIN FETCH` 是 JPQL 提供的一种关联抓取机制，可以在查询主实体的同时加载指定的关联实体（也就是初始化）。

`JOIN FETCH` 不需要修改实体上的 `FetchType.LAZY`，它可以针对当前查询指定关联抓取方式。

一个示例：

````sql
-- 普通 JPQL
SELECT e FROM Enrollment e

-- JOIN FETCH
SELECT e FROM Enrollment e
JOIN FETCH e.course
````

![join_fetch_example](_res/join_fetch_example.png)

#### Entity Graph

`JOIN FETCH` 虽然能够解决 N+1，但需要将关联抓取策略写进了 JPQL。

于是当关联了很多实体的时候，写起来就比较麻烦，于是有了 `EntityGraph`： 将查询逻辑与关联抓取计划分离。

![entity_graph](_res/entity_graph.png)

##### 动态 EntityGraph

通过 EntityManager 在运行时构建实体图。

JPQL 本身没有发生变化，但指定了需要主动加载的两个关联。

```java
var graph = entityManager.createEntityGraph(Enrollment.class);

graph.addAttributeNodes("course", "student");

var enrollments = entityManager.createQuery(
    "SELECT e FROM Enrollment e",
    Enrollment.class
)
.setHint("jakarta.persistence.fetchgraph", graph)
.getResultList();
```

##### NamedEntityGraph

在实体类上预先定义可复用的抓取计划。

```java
@Entity
@NamedEntityGraph(
    name = "Enrollment.detail",
    attributeNodes = {
        @NamedAttributeNode("course"),
        @NamedAttributeNode("student")
    }
)
public class Enrollment {
    // ...
}
```

使用时通过名称获取：

```java
var graph = entityManager.getEntityGraph("Enrollment.detail");
```

适合多个查询共用相同抓取计划的场景。

##### Spring Data JPA 的 @EntityGraph

实际 Spring 项目中比较方便的使用方式。

```java
public interface EnrollmentRepository
        extends JpaRepository<Enrollment, Long> {

    @EntityGraph(attributePaths = {"course", "student"})
    List<Enrollment> findByStudentId(String studentId);
}
```

##### JOIN FETCH 与 EntityGraph 对比

| 对比项目 | JOIN FETCH | EntityGraph |
| -------- | ------------ | ----------- |
| 抓取计划位置 | JPQL 内部 | 独立配置 |
| 可读性 | 查询行为直观 | 查询逻辑更简洁 |
| 动态组合 | 相对麻烦 | 支持动态构建 |
| 派生查询支持 | 通常需要自定义 JPQL | 直接支持 |
| JPA 标准 | 是 | 是 |
| 能否解决 N+1 | 能 | 能 |

EntityGraph 定义的是抓取计划，并不保证底层一定生成一条 JOIN SQL。具体 SQL 策略仍然由 Hibernate 决定。

### Batch Fetching（批量抓取）

之前的 JOIN FETCH 是通过主动加载关联实体解决 N+1，而 Batch Fetching 则是在保留延迟加载的基础上，将多个独立查询合并为批量查询。

- Batch Fetching 优化了 LAZY 的执行方式。
- Batch Fetching 可以将课程和选课记录分开查询，减少主实体数据的重复传输。

![batch_fetching](_res/batch_fetching.png)

#### 使用Batch Fetching

全局配置：最简单的方式，可以为符合条件的实体代理和集合提供默认批量抓取大小。

在 `application.properties` 中设置：

```java
spring.jpa.properties.hibernate.default_batch_fetch_size=16
```

实体级配置：Hibernate 提供了 `@BatchSize` 注解，这里配置在被加载的关联实体上

```java
import org.hibernate.annotations.BatchSize;

@Entity
@BatchSize(size = 16)
public class Course {
    // ...
}
```

集合级配置：也可以对集合关联进行批量抓取。

```java
@OneToMany(mappedBy = "student")
@BatchSize(size = 16)
private List<Enrollment> enrollments;
```

### DTO Projection（DTO 投影查询）

即使业务只需要少量字段，Hibernate 仍然需要加载完整的实体。

DTO Projection 则允许我们直接查询所需字段，并构造 DTO 对象。

![dto_projection](_res/dto_projection.png)

DTO Projection 主要减少以下开销：

- 不必要的数据库字段读取与传输。
- Entity 对象的构造。
- 持久化上下文管理与脏检查。
- 关联实体延迟加载产生的额外查询。

DTO Projection 特别适合只读业务，但不能完全替代 Entity 查询。

### 分页与关联查询

数据库分页针对的是结果行，而业务分页针对的是学生实体，于是可能存在不匹配的情形

为了避免这种情况，Hibernate 在集合 FETCH JOIN 与分页同时出现时，通常会采用内存分页。

于是可以将分页和集合抓取拆分成两次查询，也就是**两阶段分页（Two-phase Pagination）**

- 第一阶段进行数据库分页
- 第二阶段进行关联抓取

````java
// 第一阶段：分页查询 ID
var ids = entityManager.createQuery("""
    SELECT s.id FROM Student s
    ORDER BY s.id
    """, String.class)
    .setFirstResult(0)
    .setMaxResults(2)
    .getResultList();

// 第二阶段：抓取实体及关联集合
var students = entityManager.createQuery("""
    SELECT s FROM Student s
    LEFT JOIN FETCH s.enrollments
    WHERE s.id IN :ids
    ORDER BY s.id
    """, Student.class)
    .setParameter("ids", ids)
    .getResultList();
````

两阶段分页还需要考虑以下问题：

- 第一阶段必须具有稳定的排序条件。
- IN 不保证结果顺序，第二阶段需要保持相同排序，或者在 Java 中重新排序。
- 第一阶段返回空集合时，应跳过第二阶段。
- 两次查询之间的数据一致性取决于事务和数据库隔离机制。
- 如果接口还需要返回总页数，通常需要额外执行 COUNT 查询。

也可以进行普通分页 + Batch Fetching，但是这样无法适应所有的场景

````text
spring.jpa.properties.hibernate.default_batch_fetch_size=32
````

## lab12: 事务管理与业务数据一致性

当一个事务方法调用另一个事务方法时，被调用的方法应该如何处理已经存在的事务？

Spring 定义了七种传播行为。

| 传播机制 | 当前存在事务 | 当前不存在事务 |
| :--- | :--- | :--- |
| REQUIRED | 加入当前事务 | 创建事务 |
| REQUIRES_NEW | 挂起当前事务，创建新事务 | 创建事务 |
| NESTED | 创建嵌套事务，使用保存点 | 创建事务 |
| SUPPORTS | 加入当前事务 | 非事务执行 |
| NOT_SUPPORTED | 挂起当前事务，非事务执行 | 非事务执行 |
| MANDATORY | 加入当前事务 | 抛出异常 |
| NEVER | 抛出异常 | 非事务执行 |

REQUIRED 是 `@Transactional` 的默认传播机制

事务的区别：

- 逻辑事务（Logical Transaction）：每个经过事务代理的 @Transactional 方法拥有自己的逻辑事务范围。
- 物理事务（Physical Transaction）：数据库实际执行的事务。

自调用是普通的java方法调用，会越过Spring AOP 代理，还会影响rollback-only

### 事务回滚规则（Rollback Rules）

Spring 默认的 @Transactional 回滚规则：

| 异常类型 | 示例 | 默认行为 |
| :--- | :--- | :--- |
| RuntimeException | IllegalStateException | 回滚 |
| RuntimeException | NullPointerException | 回滚 |
| RuntimeException | DataIntegrityViolationException | 回滚 |
| Error | AssertionError | 回滚 |
| Checked Exception | IOException | 不触发回滚 |
| Checked Exception | SQLException | 不触发回滚 |
| Checked Exception | 自定义受检业务异常 | 不触发回滚 |

## lab13: concurrency

### Spring AOP 代理与方法锁的执行顺序

实例锁与类锁

| 写法 | 锁对象 |
| :--- | :--- |
| `public synchronized void run()` | 当前实例 `this` |
| `public static synchronized void run()` | 当前类的 Class 对象 |
| `synchronized(this)` | 当前实例 |
| `synchronized(Course.class)` | Course 的 Class 对象 |
| `synchronized(lock)` | 指定对象 |

下面是一段简化的事务代理伪代码：

```java
public Object invoke() {
    beginTransaction();

    try {
        Object result = target.enroll();

        commitTransaction();

        return result;
    } catch (RuntimeException e) {
        rollbackTransaction();
        throw e;
    }
}
```

而真正的方法锁位于：`target.enroll();`

| 顺序 | 操作 | 是否持有方法锁 |
| :--- | :--- | :--- |
| 1 | 进入 Spring 事务代理 | 否 |
| 2 | 开启事务 | 否 |
| 3 | 获取 synchronized 锁 | 是 |
| 4 | 查询数据库 | 是 |
| 5 | 检查容量 | 是 |
| 6 | 修改实体 | 是 |
| 7 | Service 目标方法返回并释放锁 | 否 |
| 8 | 事务提交阶段可能执行 Flush | 否 |
| 9 | Commit | 否 |
| 10 | 代理返回调用方 | 否 |

关键在于第 7～9 步，Java 方法锁已经释放，但数据库事务可能尚未提交。

存在如下执行窗口：

| 时间 | 线程 A | 线程 B |
| :--- | :--- | :--- |
| T1 | 开启事务 | |
| T2 | 获得方法锁 | |
| T3 | 读取人数 29 | |
| T4 | 修改为 30 | 开启事务 |
| T5 | 释放方法锁 | 等待方法锁 |
| T6 | 尚未提交 | 获得方法锁 |
| T7 | | 可能读取旧人数 29 |
| T8 | 提交事务 | 继续执行业务 |

最终是否发生覆盖，还取决于数据库的隔离与锁机制，方法锁本身没有覆盖完整事务。

### JPA 乐观锁（Optimistic Locking）

乐观锁假设并发冲突相对较少，允许多个事务同时读取数据，在更新时检查数据是否已经被其他事务修改。

