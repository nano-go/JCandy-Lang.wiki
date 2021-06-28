## Candy 中的类
Candy 是基于 Class 实现的面向对象特性，拥有类定义和单继承的特性。

## 定义一个类

通过 `class` 关键字声明一个类。
```
class User{}
```

编写初始化器并创建实例。
```
class User {
    fun init(id, name) {
        this.id = id
        this.name = name
    }
}

var user1 = User(1, "nano1")
println(user1.id) // 1
println(user1.name) // nano1
```

类中的方法也可以像初始化器那样定义，它们都会接受一个隐式的 `this` 指针来表示当前的对象。
这个有点像一些编程语言中的 `self`，不过它是隐式的。
```
fun sqrt(n) {}
class Point {
     fun init(x, y) {
        this.x = x
        this.y = y
    }

    fun distance(point) {
        var x = this.x - point.x
        var y = this.y - point.y
        return sqrt(x*x + y*y)
    }
}
```

## 继承
一个类可以通过 `:` 去继承另一个类。子类去继承一个类会时会拥有父类的所有方法，子类会默认继承父类的初始化器。
```
class Foo {
    fun init() {
        println("Foo Initializer")
    }
    fun printFoo() {
        println("Foo")
    }
}

class Bar {
    fun printBar() {
        println("Bar")
    }
}
var bar = Bar() // print 'Foo Initializer'
bar.printBar() // print 'Bar'
bar.printFoo() // print 'Foo'
```