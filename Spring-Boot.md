### Spring Boot 学习笔记

{:toc}

Spring Boot 是一个 Spring 提供的工具，它的目的是为了让开发人员可以非常快速地使用 Spring，开箱即用，不用特别配置什么东西。

Spring Boot 的文档在：[http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/)

#### Spring Boot Gradle 插件

要使用 Spring Boot 的 Gradle 插件，只需要在 build.gradle 里面添加一段 buildscript

```groovy
buildscript {
    dependencies {
        classpath("org.springframework.boot:spring-boot-gradle-plugin:1.1.3.RELEASE")
    }
}
apply plugin: 'spring-boot'
```

Spring Boot 的 Gralde 插件提供了两个非常便利的命令，分别是：

```
gradle bootRun
```

直接运行你的 Spring Boot 工程。

```
gradle bootRepackage
```

将你的 Spring Boot 工程打包成一个可执行的 Jar，这样你就可以直接用 `java -jar` 命令来运行这个 Jar 包了。

#### Spring Boot 自动配置

Spring Boot 的 Configuration Classes 似乎和 Google 的 Guice 类似。

`@EnableAutoConfiguration` 注解，尝试根据你的 Jar 包依赖，自动配置你的 Spring 程序。

如果不想要某一些东西，Spring 给你做自动配置，你可以配置 `@EnableAutoConfiguration` 的 `exclude` 属性，比如我想要把内嵌 Sevlet 容器的自动配置给 exclude 掉，那么可以这么干：

```java
@EnableAutoConfiguration(exclude = {EmbeddedServletContainerAutoConfiguration.class})
```

你可以通过添加 `--debug` 参数来看你的 Spring Boot 程序到底加载了那些自动配置的选项。

#### Spring Boot 启动

直接用静态方法启动：

```java
SpringApplication.run(Application.class, args);
```

对启动进行配置：

```java
SpringApplication springApplication = new SpringApplication(Application.class);
springApplication.setShowBanner(false); // 不显示启动的 Banner
springApplication.run(args);
```

采用流式 API：

```java
new SpringApplicationBuilder().showBanner(false).sources(Application.class).run(args);
```

#### Spring Boot 程序的事件监听

Spring Boot 程序也有一些事件可以监听，主要是下面这几个事件：

* `ApplicationStartedEvent`：应用程序刚刚启动的时候就会发出这个事件。
* `ApplicationEnvironmentPreparedEvent`：当环境准备完成，但是  Spring 上下文还没有初始化出来之前会发出这个事件。
* `ApplicationPreparedEvent`：应用程序的 Spring 上下文启动完毕后发出这个事件。
* `ApplicationFailedEvent`：应用程序启动失败后发出这个事件

可以在运行调用 `run` 方法之前调用 `SpringApplication` 的 `addListeners` 方法来添加事件的监听器，比如：

```java
SpringApplication springApplication = new SpringApplication(Application.class);
springApplication.addListeners(new ApplicationListener<ApplicationStartedEvent>() {
    @Override
    public void onApplicationEvent(ApplicationStartedEvent event) {
        System.out.println("应用程序启动啦！");
    }
}, new ApplicationListener<ApplicationEnvironmentPreparedEvent>() {
    @Override
    public void onApplicationEvent(ApplicationEnvironmentPreparedEvent event) {
        System.out.println("环境准备完毕！");
    }
}, new ApplicationListener<ApplicationPreparedEvent>() {
    @Override
    public void onApplicationEvent(ApplicationPreparedEvent event) {
        System.out.println("Spring 上下文启动完成！");
    }
}, new ApplicationListener<ApplicationFailedEvent>() {
    @Override
    public void onApplicationEvent(ApplicationFailedEvent event) {
        System.out.println("程序启动失败啦！");
    }
});
springApplication.run(args);
```

#### CommandLineRunner

用于传入的命令启动参数，在 Spring Boot 程序启动完毕后即被调用，样例：

```java
@Component
public class SampleCommandLineRunner implements CommandLineRunner {
    @Override
    public void run(String... args) throws Exception {
        System.out.println("默认的 CommandLineRunner");
    }
}
```

#### Spring Boot 的配置

Spring 的配置可以非常简单地使用 `@Value` 注解注入到对应的 Bean 里面去：

比如我在 `application.properties` 里面定义了一个 `app.name` 的配置：

```
app.name=test
```

在代码中如下使用：

```java
@Component
public class SampleCommandLineRunner implements CommandLineRunner {
    @Value("${app.name}")
    private String appName;

    @Override
    public void run(String... args) throws Exception {
        System.out.println(appName);
    }
}
```

Spring Boot 对于这种配置做了更进一步的改进，可以将配置注入到一个配置类里面：

```java
@Component
@ConfigurationProperties(prefix = "app")
public class AppSettings {
    private String name;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
```

上面的 `@ConfigurationProperties` 注解写了一个 `prefix` 属性，表示会将以 `app` 开头的配置注入到这个 Bean 对应的属性里面去，这里面 `AppSettings` 的 `name` 属性就被注入成了 `test` 了。

另外，Spring 还提供了 Profile 的功能，在不同的环境下，可以采用不同的配置，具体可以看 Spring Boot 的文档。

#### 日志配置

Spring Boot 的日志前端采用的是 Commons Logging，后面集成了 Java Util Logging，Log4J 以及 Logback，默认采用的是 Logback，对于日志的配置可以配置各自日志框架的配置文件。

#### Web 开发，数据库，消息支持

Spring Boot 针对 Web 开发，数据库和消息还有特殊的支持，使用到的时候可以查文档，对这些部分不感兴趣，跳过。

---

To be continued
