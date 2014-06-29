Gradle 是一个基于 Groovy 的构建工具

### Gradle 的依赖管理

Gradle 相对于其他的依赖管理工具一个重要的区别是：Gradle 并不是提供了一个单一的以来管理的解决方案，而是将依赖管理和依赖冲突解决的控制权交给用户，用户可以自定义如何去做传递依赖，如何解决依赖冲突。

但是将控制权交给用户也意味着，特别是对于大型工程，如果用户对控制权使用不当，将会把工程的依赖管理搞得一团糟，其结果是项目组中的人没有人再敢去修改工程的依赖。

### 定义依赖

#### 定义外部的模块依赖

在 build.gradle 中进行如下定义：

```groovy
dependencies {
    runtime "org.springframework:spring-context:4.0.5.RELEASE"
}
```

即表示在运行时依赖 spring-context 的 4.0.5.RELEASE 这个版本。默认的情况下，会进行传递依赖，这个 Jar 包依赖的 Jar 包也会被依赖进来。如果不想进行传递依赖，可以进行如下配置：

```groovy
dependencies {
    runtime("org.springframework:spring-context:4.0.5.RELEASE") {
        transitive = false
    }
}
```

这样就会仅仅依赖于 spring-context 4.0.5.RELEASE 这个版本的 Jar 包。在可以不进行传递依赖这个选择上，Gradle 要比 Maven 好地多。Maven 没有选项可以控制是否进行传递依赖，在某些场景下，需要耗费更多的精力来解决依赖冲突的问题。

前面的几种方式都是用 String 来定义依赖的，你也可以用属性来定义依赖，比如下面这个配置，就和前面的配置是同等的：

```groovy
runtime group: "org.springframework", name: "spring-context", version: "4.0.5.RELEASE", transitive: false
```

#### 定义项目依赖

项目依赖可以使用下面这种方式来定义：

```groovy
dependencies {
    compile project(':sub_module1')
}
```

表示本项目依赖于项目 `sub_module1`。

#### 定义文件依赖

如果你的 Jar 是脱离在仓库之外的，那么你可以使用文件依赖来添加依赖，配置如下：

```groovy
dependencies {
    runtime files('libs/a.jar', 'libs/b.jar')
    runtime fileTree(dir: 'libs', include: '*.jar')
}
```

前一种依赖于特定的 Jar 包，后一种表示依赖于一个目录下符合特定表达式的 Jar 包。

注意，文件依赖只在本 Build 内生效，也就是说在本 Build 内，它会作为传递依赖的一部分，但是在 Build 之外，则是没有用的，文件依赖的关系不会随着 Jar 包的 Release 而 Release。

#### 排除传递依赖

Maven 中我们可以在 dependecny 里面定义 exclusions 来排除依赖，在 Gradle 中，我们同样可以排除传递依赖，方法如下：

```groovy
dependencies {
    runtime("org.springframework:spring-context:4.0.5.RELEASE") {
        exclude module: "spring-beans"
    }
}
```

上面表示，我引入 spring-context，但是我需要排除 spring-beans。

在 Maven 中，如果你要在一个工程中排除某一个依赖，这个依赖可能来自于你依赖的几个 Jar 的传递依赖，那么在 Maven 中，你需要在每一个 Jar 包都写上一个 exclusion，在 Gradle 中，你可以直接在工程配置中进行配置：

```groovy
configurations {
    all*.exclude module: "spring-beans"
}
```

#### 将依赖归组

在 Gradle，凭借其强大的 DSL，我们可以将依赖进行规则，不只是 Maven 那种简单的 `<!-- -->` 注解表示对依赖进行区分，而是直接定义变量，示例如下：

```groovy
List spring = ["org.springframework:spring-context:4.0.5.RELEASE", "org.springframework:spring-beans:4.0.5.RELEASE"]

dependencies {
    runtime spring
}
```

上面的代码中，我们将 Spring 的依赖进行了分组，定义在了一个 spring 的 List 中。

#### 依赖报告

在 Maven 中，我们经常用 `mvn dependency:tree` 来生成依赖树，这在帮助我们做依赖冲突的解决非常有用。

在 Gradle 中，也有对应的命令：

```gradle
gradle -q dependencies
```

这个命令就将各种配置下的依赖树打印出来，你也可以选择打印特定配置的依赖树：

```gradle
gradle -q dependencies --configuration runtime
```

上面这个命令只打印出配置为 runtime 的依赖树，它的输出结果如下：

```
------------------------------------------------------------
Root project
------------------------------------------------------------

runtime - Runtime classpath for source set 'main'.
\--- org.springframework:spring-context:4.0.5.RELEASE
     +--- org.springframework:spring-aop:4.0.5.RELEASE
     |    +--- aopalliance:aopalliance:1.0
     |    +--- org.springframework:spring-beans:4.0.5.RELEASE
     |    |    \--- org.springframework:spring-core:4.0.5.RELEASE
     |    |         \--- commons-logging:commons-logging:1.1.3
     |    \--- org.springframework:spring-core:4.0.5.RELEASE (*)
     +--- org.springframework:spring-beans:4.0.5.RELEASE (*)
     +--- org.springframework:spring-core:4.0.5.RELEASE (*)
     \--- org.springframework:spring-expression:4.0.5.RELEASE
          \--- org.springframework:spring-core:4.0.5.RELEASE (*)

(*) - dependencies omitted (listed previously)
```

另外，你也可以使用 命令来查看你的工程依赖的某个 Jar 包的依赖树，比如我们想要知道 spring-aop 的依赖，那么可以这么做：

```groovy
gradle dependencyInsight --dependency spring-aop --configuration compile
```

它的输出如下：

```
org.springframework:spring-aop:4.0.5.RELEASE
\--- org.springframework:spring-context:4.0.5.RELEASE
     \--- compile
```

---

一个模块有多个 Artifacts 是啥意思？