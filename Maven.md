## Maven ToolChains Plugin

`maven-toolchains-plugin` 插件的作用是为了让一些插件，比如 `maven-compiler-plugin` 不要受限于启动 Maven 所使用的环境，比如 JDK 的版本。

目前 Maven 已经演进到了 3.3.3，此版本已经不支持 JDK 6，如果使用了这个版本的 Maven，意味着如果不用 `maven-toolchains-plugin`，编译工程的 JDK 版本被强制升级到了 JDK 7。如果使用 `maven-toolchains-plugin`，那么我们可以在工程的 `pom.xml` 里面增加 `maven-toolchains-plugin` 的配置：

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-toolchains-plugin</artifactId>
  <version>1.1</version>
  <executions>
	<execution>
	  <goals>
		<goal>toolchain</goal>
	  </goals>
	</execution>
  </executions>
  <configuration>
	<toolchains>
	  <jdk>
		<version>1.6</version>
	  </jdk>
	</toolchains>
  </configuration>
</plugin>
```

然后在 `$user.home/.m2` 目录下放置一份 `toolchains.xml`，内容如下：

```xml
<?xml version="1.0" encoding="UTF8"?>
<toolchains>
  <!-- JDK toolchains -->
  <toolchain>
    <type>jdk</type>
    <provides>
      <version>1.5</version>
    </provides>
    <configuration>
      <jdkHome>/path/to/jdk/1.5</jdkHome>
    </configuration>
  </toolchain>
  <toolchain>
    <type>jdk</type>
    <provides>
      <version>1.6</version>
    </provides>
    <configuration>
      <jdkHome>/path/to/jdk/1.6</jdkHome>
    </configuration>
  </toolchain>
</toolchains>
```

这样，`maven-compiler-plugin` 就会根据 toolchain 的设置来选择 JDK 6 来进行编译。

虽然配置了 `maven-toolchains-plugin`，其他的插件必须能够感知到 toolchains，这个链接中列了能够感知到 `maven-toolchains-plugin` 的 Maven 插件：[https://maven.apache.org/guides/mini/guide-using-toolchains.html](https://maven.apache.org/guides/mini/guide-using-toolchains.html)

**注意在上面，为了使用 `maven-toolchains-plugin`，需要在 `$user.home/.m2` 目录下放置一份 toolchains.xml。这样，工程编译就和环境强关联在一起，如果一台机器上，没有放 toolchains.xml，那就无法编译成功了。**
