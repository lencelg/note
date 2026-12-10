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
