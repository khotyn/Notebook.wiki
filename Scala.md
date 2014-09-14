### 如何在 Intellij IDEA 中运行 Scala 脚本

Intellij IDEA 默认建立一个 Scala 脚本的 Run Configuration 中，在 Run 之前会进行 Make，而 Scala 脚本一般上不是一个简单的 Scala Class，所以得在 Run Configuration 里面把 Make 的步骤删除掉，如下：

![img/run_scala_script_in_idea.png](img/run_scala_script_in_idea.png)

### 类

#### 简单定义一个类

```scala
class Main {
    
}
```

#### 带有 getter 和 setter 的属性

```scala
class Person {
    var age = 0
}
```

在 Scala 中 getter 和 setter 分别对应 `age` 和 `age_`

#### 只有 getter 属性

```scala
class Person {
    val age = 0
}
```

val 在 scala 的类中声明是 final private 的，并且生成类的时候只带有一个 getter 方法，没有 setter 方法

##### Bean 属性

Scala 定义一个 Bean 非常方便

```scala
import scala.reflect.BeanProperty

class Person {
    @BeanProperty var firstName = ""
    @BeanProperty var lastName = ""
}
```

上面的代码会自动给 person 类生成 get 和 set 方法，也许你会问，这和前面说到的 getter 和 setter 到底有什么区别，前面的没有 @BeanProperty 的例子，实际上是没有 `getXXX()` 和 `setXXX()` 这样的方法的，只有 `xxx` 和 `xxx_` 这两个方法，不是标准的 JavaBean

而 @BeanProperty 存在的必要性就是采用 Scala 来生成 JavaBean 方便了很多

#### 主构造函数

```
class Person(val firstName : String, val lastName : String) {
    
}
```

上面的代码定义了一个 Person 类，这个类有一个构造函数，第一个参数是 firstName，第二个参数是 lastName

并且，scala 做的一键给我们提供方便的事情是，我们在参数前面声明了 val/var，这些参数会自动变成 Person 类的字段，无需我们再在 Person 类中再声明一遍。

如果你只是想在构造函数中单纯地使用参数，这些参数你不希望他们成为字段，那么可以把 val/var 去掉：

```
class Person(firstName : String, lastName : String) {
    
}
```

#### 辅助构造函数

Scala 中除了主构造函数之外的都是辅助构造函数，所有的辅助构造函数都必须以调用主构造函数为开始，比如：

```scala
class Person {
    var firstName = ""
    var lastName = ""

    def this(fn : String) {
        this()
        this.firstName = fn
    }
}
```