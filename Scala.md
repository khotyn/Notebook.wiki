### 如何在 Intellij IDEA 中运行 Scala 脚本

Intellij IDEA 默认建立一个 Scala 脚本的 Run Configuration 中，在 Run 之前会进行 Make，而 Scala 脚本一般上不是一个简单的 Scala Class，所以得在 Run Configuration 里面把 Make 的步骤删除掉，如下：

![img/run_scala_script_in_idea.png](img/run_scala_script_in_idea.png)
