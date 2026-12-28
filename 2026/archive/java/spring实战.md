附：一开始其实是想跟着《spring实战（第六版）》学的，但是这本书 基于Spring 5.3 与 Spring Boot 2.4 技术栈编写，很多过时了，只适合理解核心思想

下面的笔记来自大模型和spring官方文档学习

# Start

首先先来理解JVM、构建工具、JVM 编程语言的关系

```text
┌─────────────────────────────────────────────────────────────┐
│                    （源码层）                               |
│                                                             |
│   用 JVM 编程语言写：Java / Kotlin / Groovy / Scala ...     |
│   （.java / .kt / .groovy / .scala 文件）                   |
└─────────────────────────────────────────────────────────────┘
                          │
                          │ 编译、管理依赖、打包、测试
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                   构建工具（工程层）                        |
│                                                             |
│   Maven（pom.xml） / Gradle（build.gradle / .kts）          |
│                                                             |
│   职责：解析依赖 → 调用编译器 → 运行测试 → 打包 → 发布      |
│   构建工具自身也是 JVM 应用                                 |
└─────────────────────────────────────────────────────────────┘
                          │
                          │ 编译产物：.class 字节码 + jar
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    JVM（运行层）                            |
│                                                             |
│   java 命令启动 JVM → 加载 .class → 解释/JIT 编译 → 执行    |
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
                    操作系统 / 硬件
```

| 层次 | 角色 | 代表 | 职责 | 输出 |
| ------ | ------ | ------ | ------ | ------ |
| 源码层 | JVM 编程语言 | Java、Kotlin、Groovy、Scala、Clojure | 表达业务逻辑 | 源码文本文件 |
| 工程层 | 构建工具 | Maven、Gradle | 依赖管理、编译调度、测试、打包、发布 | `.class`、jar/war、发布到仓库 |
| 运行层 | JVM | HotSpot、OpenJ9、GraalVM | 加载字节码、解释/JIT 编译、垃圾回收、执行 | 运行中的程序 |

## GraalVM Native Image

Native Image是JVM 上运行字节码的一种交付方式：
将 Java 应用提前编译成一个独立的、特定平台的原生可执行文件，运行时**不再需要完整的 JVM**。

前面的流程是：源码 → 构建工具 → `.class` 字节码 → JVM 解释/JIT 编译执行

GraalVM Native Image 流程是：源码 → 构建工具 → GraalVM `native-image` 工具 → 原生可执行文件（机器码）

可执行文件**不包含 JVM**，但是内嵌了一个极简的运行时（Substrate VM），只负责内存管理、线程调度等基础功能。

关于Pros and Cons的化简单了解就是：启动和内存性能好但构建也更复杂

主要适合云原生微服务、Serverless（FaaS）和需要快速扩缩容的场景

## Spring Boot CLI

Spring Boot CLI是一个辅助项目初始化的命令行客户端，适合在cli下面快速创建spring项目

# Specification

## Configuration Metadata

这一部分笔记只作为简单了解

Spring Boot jars include metadata files that provide details of
all supported configuration properties.

就是可以在配置文件里面配置一些元数据然后可以使用`ConfigurationProperties`来加载到java里面，
这一部分和![后端入门笔记](./后端入门笔记.md)里面`@Value`部分有一些类似，但是也有一些不同

设计目的是让 IDE 开发者能够在用户处理 `application.properties` 或 `application.yaml` 文件时提供上下文帮助和“代码补全”。

有三种处理元数据文件的方法：

- `ConfigurationProperties`注解
- 从外部类型中获取元数据
- 手动编写部分元数据

### MetaData Format

配置元数据文件位于 jar 内部的 `META-INF/spring-configuration-metadata.json` 中。内容项分为“groups”或“properties”两类，额外值提示归入“hints”，忽略项归入“ignored”

````text
{
  "groups": [
    {
      "name": "server",
      "type": "org.springframework.boot.web.server.autoconfigure.ServerProperties",
      "sourceType": "org.springframework.boot.web.server.autoconfigure.ServerProperties"
    },
    {
      "name": "spring.jpa.hibernate.naming",
      "type": "org.springframework.boot.hibernate.autoconfigure.HibernateProperties$Naming",
      "sourceType": "org.springframework.boot.hibernate.autoconfigure.HibernateProperties",
      "sourceMethod": "getNaming()"
    }
    ...
  ],
  "properties": [
    {
      "name": "server.port",
      "type": "java.lang.Integer",
      "sourceType": "org.springframework.boot.web.server.autoconfigure.ServerProperties"
    },
    {
      "name": "server.address",
      "type": "java.net.InetAddress",
      "sourceType": "org.springframework.boot.web.server.autoconfigure.ServerProperties"
    },
    {
      "name": "spring.jpa.hibernate.ddl-auto",
      "type": "java.lang.String",
      "description": "DDL mode. This is actually a shortcut for the \"hibernate.hbm2ddl.auto\" property.",
      "sourceType": "org.springframework.boot.hibernate.autoconfigure.HibernateProperties"
    }
    ...
  ],
  "hints": [
    {
      "name": "spring.jpa.hibernate.ddl-auto",
      "values": [
        {
          "value": "none",
          "description": "Disable DDL handling."
        },
        {
          "value": "validate",
          "description": "Validate the schema, make no changes to the database."
        },
        {
          "value": "update",
          "description": "Update the schema if necessary."
        },
        {
          "value": "create",
          "description": "Create the schema and destroy previous data."
        },
        {
          "value": "create-drop",
          "description": "Create and then destroy the schema at the end of the session."
        }
      ]
    }
    ...
  ],
  "ignored": {
    "properties": [
      {
        "name": "server.ignored"
      }
      ...
    ]
  }
}
````

## The Executable Jar Format

### Nested Jar

我们希望产出一个完全自包含的可执行 JAR

Java 标准的类加载机制（URLClassLoader 等）没有提供加载*JAR 中的 JAR（nested jar）*的标准方式
，这样我们需要一些依赖的jar文件就有问题了

传统的是方案使用Uber JAR（把所有类摊平合并）：把所有依赖 JAR 解压，把里面所有的 .class、资源文件全部摊平，合并到一个大 JAR 里。

uber jar存在缺点：

- 所有类和资源混在一起，排查依赖冲突困难
- 同名文件冲突
- 如果依赖 JAR 带数字签名，解压重打包会破坏签名。
- 资源覆盖

Spring Boot 自定义的 `LaunchedURLClassLoader` 能够实现嵌套 Jar

### Jar and War

两者本质都是 ZIP 压缩包，区别在于**约定目录结构、用途和运行/部署方式**：

- JAR 是通用的 Java 归档格式
- WAR 是专门用于 Web 应用的归档格式

| 格式 | 全称 | 本质 | 用途 |
|------|------|------|------|
| **JAR** | Java Archive | ZIP + `META-INF/MANIFEST.MF` | 通用：类库、可执行应用、依赖包 |
| **WAR** | Web Application Archive | ZIP + 特定 Web 目录结构 | 专用于 Java Web 应用，部署到 Servlet 容器 |

JAR 文件结构

````text
example.jar
 |
 +-META-INF
 |  +-MANIFEST.MF
 +-org
 |  +-springframework
 |     +-boot
 |        +-loader
 |           +-<spring boot loader classes>
 +-BOOT-INF
    +-classes
    |  +-mycompany
    |     +-project
    |        +-YourClasses.class
    +-lib
       +-dependency1.jar
       +-dependency2.jar
````

WAR文件结构：

````text
example.war
 |
 +-META-INF
 |  +-MANIFEST.MF
 +-org
 |  +-springframework
 |     +-boot
 |        +-loader
 |           +-<spring boot loader classes>
 +-WEB-INF
    +-classes
    |  +-com
    |     +-mycompany
    |        +-project
    |           +-YourClasses.class
    +-lib
    |  +-dependency1.jar
    |  +-dependency2.jar
    +-lib-provided
       +-servlet-api.jar
       +-dependency3.jar
````

### 可执行 JAR、WAR 与 Native Image

| 维度 | Spring Boot 可执行 JAR | WAR | GraalVM Native Image |
| ------ | ---------------------- | ----- | --------------------- |
| 产物 | `app.jar`（含内嵌容器 + 嵌套依赖） | `app.war`（部署到外部容器） | 原生可执行文件（如 `app`） |
| 运行环境 | JVM + 内嵌 Tomcat | 外部 Tomcat/WebLogic + JVM | **无 JVM**（Substrate VM） |
| 启动速度 | 较慢 | 取决于容器启动 | 极快 |
| 内存占用 | 较高 | 较高 | 低 |
| 部署方式 | `java -jar` | 放入 `webapps/` | 直接执行 |
| 动态特性 | 完整支持 | 完整支持 | 受限（AOT，需 Hint） |
| 典型场景 | 微服务、Docker | 传统企业、共享容器 | Serverless、冷启动敏感 |

### Launching Executable Jars

`Launcher` 是一个特殊的引导类（bootstrap class），作为可执行 JAR 的入口点。
它是 JAR 中 `MANIFEST.MF` 里真正的 `Main-Class`，负责创建合适的
`ClassLoader`，并最终调用应用中的 `main()` 方法。

需要在 `META-INF/MANIFEST.MF` 中把合适的 `Launcher` 配为 `Main-Class`；真正要启动的业务类（含 `main` 方法）配为 `Start-Class`

一个典型可执行 JAR 的 `MANIFEST.MF`：

````text
Main-Class: org.springframework.boot.loader.launch.JarLauncher
Start-Class: com.example.course.CourseApplication
Spring-Boot-Version: 3.2.0
Spring-Boot-Classes: BOOT-INF/classes/
Spring-Boot-Lib: BOOT-INF/lib/
````

流程大致是

````text
java -jar app.jar
   │
   ▼
JVM 读取 META-INF/MANIFEST.MF 的 Main-Class
   │
   ▼
启动 Spring Boot 的 Launcher（如 JarLauncher）
   │
   ├── 创建自定义 ClassLoader（LaunchedURLClassLoader）
   ├── 加载 BOOT-INF/classes 和 BOOT-INF/lib/*.jar
   ▼
反射调用 Start-Class的 main()
````

There are three launcher subclasses:

- `JarLauncher`
- `WarLauncher`
- `PropertiesLauncher`

| Launcher | 查找嵌套依赖的固定路径 | 适用形态 | 特点 |
| ---------- | ---------------------- | --------- | ------ |
| `JarLauncher` | `BOOT-INF/lib/` | 可执行 JAR | 路径固定，直接加载嵌套 JAR |
| `WarLauncher` | `WEB-INF/lib/` 和 `WEB-INF/lib-provided/` | 可执行 WAR | 除普通依赖外，还加载 `provided` 依赖（`lib-provided/`），以便 WAR 也能内嵌容器独立运行 |
| `PropertiesLauncher` | 默认 `BOOT-INF/lib/` | 可执行 JAR/WAR，需灵活扩展 | 可通过配置追加外部加载路径 |

# Developing with Spring Boot

## Using build system

首先考虑使用一个构建系统，Spring官方支持三种构建构建系统：

- Maven
- Gradle
- Ant

Starters 是一组方便的依赖描述符，让你只需引入一个依赖，就能获得某一类应用所需的全部 Spring 及相关技术依赖，无需自己逐个查找和拼凑。

## Structing Code

> When a class does not include a package declaration, it is considered to be
> in the “default package”.

Spring 的默认扫描规则是：

> **从启动类所在的包开始，扫描它及其所有子包。**

如果启动类在默认包里，Spring 就没有一个明确的包边界，
只能被迫读取并检查所有 jar 中的所有类（*every class from every jar is read*）

> The `@SpringBootApplication` annotation is often placed on your main class, and
> it implicitly defines a base “search package” for certain items.

一个典型的文件结构是：

````text
com
 +- example
     +- myapplication
         +- MyApplication.java
         |
         +- customer
         |   +- Customer.java
         |   +- CustomerController.java
         |   +- CustomerService.java
         |   +- CustomerRepository.java
         |
         +- order
             +- Order.java
             +- OrderController.java
             +- OrderService.java
             +- OrderRepository.java
````

`@SpringBootApplication` Indicates a configuration class that declares one or
more `@Bean` methods and also triggers *auto-configuration*
and *component scanning*. This is a convenience annotation that
is equivalent to declaring
`@SpringBootConfiguration`, `@EnableAutoConfiguration` and `@ComponentScan`.

## Configuration Classes

> Spring Boot favors Java-based configuration.

Spring Boot 优先使用基于 Java 的注解配置（`@Configuration`），而不是老式的 XML 配置。

Importing Additional Configuration Classes：配置可以拆开

不必把所有配置都塞进 `DemoApplication`。可以单独写配置类，再通过两种方式被主类发现：

### using `@ComponentScan`

`@SpringBootApplication` 自带 `@ComponentScan`。只要配置类放在**主类所在包及其子包**下，就会被自动扫描到

目录结构：

```text
com.example.demo
├── DemoApplication.java        // @SpringBootApplication
├── config
│   └── WebConfig.java          // @Configuration
└── controller
    └── HomeController.java     // @RestController
```

`WebConfig.java`：

```java
package com.example.demo.config;

import org.springframework.context.annotation.Configuration;

@Configuration
public class WebConfig {
    // 一些 Bean 定义
}
```

### using `@Import`

如果配置类不在扫描范围内，或者想明确指定导入哪个配置类，可以用使用`@Import`注解：

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Import;

@SpringBootApplication
@Import(OtherConfig.class)
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

`@Import` 使用场景：

- 配置类放在其他包，不在默认扫描路径下
- 第三方库或模块提供的配置类，需要显式启用
- 想把配置关系写得更明确

## Auto-configuraion

自动配置（Auto-configuration）： 根据 classpath 上出现的 jar 包，自动推断并配置应用

官方给的例子很直观：如果 `HSQLDB` 在 classpath 上，而你**没有手动配置任何数据库连接相关的 Bean**，Spring Boot 就会自动配置一个内存数据库。

启用自动配置：在主 `@Configuration` 类上加 `@EnableAutoConfiguration` 或者 `@SpringBootApplication`

### non-invasive

自动配置是非侵入式的，可以自定义来**替换**自动配置的某一部分。
这也就是显式配置优先

例：显示声明了一个 `DataSource` Bean，Spring Boot 默认的嵌入式数据库支持就会*自动退让（backs away）*

如果想排查“到底哪些自动配置生效了、为什么生效”，启动应用时加上 `--debug` 开关

这会开启核心日志记录器的调试日志，并在控制台输出一份 **conditions report（条件评估报告）**，逐项说明每个自动配置类是否匹配、原因是什么。

### Disabling Specific Auto-configuration Classes

如果并不想要某些自动配置类被应用了，可以用 `@SpringBootApplication` 的 **`exclude`** 属性来进行排除：

```java
@SpringBootApplication(exclude = { DataSourceAutoConfiguration.class })
public class MyApplication { }
```

如果该类不在 classpath 上，可以用 `excludeName` 指定全限定名。
也可以直接在配置文件中通过 `spring.autoconfigure.exclude` 属性来排除。

> 自动配置类是 `public` 的，但只有类名属于公共 API。这些类内部的嵌套配置类、Bean 方法等*建议仅供内部使用，不建议直接调用*

## Spring Beans and Dependency Injection

> We generally recommend using constructor injection to wire up dependencies
> and `@ComponentScan` to find beans.

可以使用任何标准的 Spring 技术来定义 Bean 和注入依赖，但通常推荐使用*构造器注入（Constructor Injection）* 来装配依赖
，构造器可以自动注册Spring Bean

常见的构造器有

- `@Component`
- `@Service`
- `@Repository`
- `@Controller`

一个示例的代码如下：

> If a bean has more than one constructor, you will need to mark the one you
> want Spring to use with `@Autowired`:

````java
@Service
public class MyAccountService implements AccountService {

 private final RiskAssessor riskAssessor;

 private final PrintStream out;

 @Autowired
 public MyAccountService(RiskAssessor riskAssessor) {
  this.riskAssessor = riskAssessor;
  this.out = System.out;
 }

 public MyAccountService(RiskAssessor riskAssessor, PrintStream out) {
  this.riskAssessor = riskAssessor;
  this.out = out;
 }

 // ...

}
````

## Running Your Application

这一节可以了解其中的*how-swapping(热重启)*

Spring Boot 应用就是普通 Java 应用，所以 *JVM 自带的热交换默认就可用*（通常需要在 Debug 模式下运行，IDE 重新编译类后触发）。

但限制很明显：**JVM 只能替换方法体内部的字节码**：

- 修改方法里的逻辑、表达式，通常能生效
- 新增/删除方法、字段、类，修改类签名、继承关系、注解等，原生 HotSwap 一般处理不了

JRebel作为第三方商业工具是更完整的商业方案，能力比 JVM 原生热交换完整得多，但通常需要付费/授权。

`spring-boot-devtools`有*快速重启*的功能，于是也可以进行快速开发

重启速度快的原因在于使用了两个类加载器：

- **Base ClassLoader** 负责加载不会变化的第三方 jar
- **Restart ClassLoader** 负责加载项目自身的类。检测到变更时只
丢弃并重建 Restart ClassLoader，而 Base ClassLoader 保持不动。

开发时缓存会阻碍看到修改效果，因此 devtools **默认禁用多项缓存**，并调整了一些开发不友好的默认值：

| 属性 | 默认值 |
| :--- | :--- |
| `spring.thymeleaf.cache` | `false` |
| `spring.freemarker.cache` | `false` |
| `spring.web.resources.cache.period` | `0` |
| `spring.h2.console.enabled` | `true` |
| `spring.mvc.log-resolved-exception` | `true` |
| `management.tracing.sampling.probability` | `1.0` |

可通过 `spring.devtools.add-properties=false` 关闭这些默认值。

devtools 支持远程调试和远程更新，但**默认不启用**，且存在安全风险

# Core features

The SpringApplication class provides a convenient way to bootstrap a Spring
application that is started from a `main()` method.

a typical start code likes the following:

````java
@SpringBootApplication
public class MyApplication {

 public static void main(String[] args) {
  SpringApplication.run(MyApplication.class, args);
 }

}
````

## Startup Failure

如果遇到启动失败还可以注册`FailureAnalyzer` Bean来获取详细的错误信息和可能的解决方法

## Lazy Initialization

懒加载可以提升在需要的时候才初始化对象，但是这样也会延迟发现应用程序问题。

> lazy initialization is **not enabled*8 by default and it is recommended that
> fine-tuning of the JVM’s heap size is done before enabling lazy initialization.

可以在Properties文件或者yaml文件里面配置全局设置，下面是Properties文件的配置示例：

````text
spring.main.lazy-initialization=true
````

也可以使用`@Lazy(false)`注解来对特定的Bean来进行配置

## Customizing the Banner

其实就是可以定制终端启动时打印的logo，作为简单了解

The banner that is printed on start up can be changed by adding a `banner.txt`
file to your classpath or by setting the `spring.banner.location` property to the
location of such a file.

If the file has an encoding other than UTF-8, you can set `spring.banner.charset`.
