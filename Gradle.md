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

这样就会仅仅依赖于 spring-context 4.0.5.RELEASE 这个版本的 Jar 包