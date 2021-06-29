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
fun sqrt(n) { ... }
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

class Bar : Foo {
    fun printBar() {
        println("Bar")
    }
}
var bar = Bar() // print 'Foo Initializer'
bar.printBar() // print 'Bar'
bar.printFoo() // print 'Foo'
```

如果子类重写了初始化器，那么应该在初始化器最开始调用父类的初始化器。

可以通过 `super.xxx` 来调用父类的方法。
```
class Foo {
    fun init(value) {
        this.value = value
    }
    fun printValue() {
        println(this.value)
    }
}

class Bar : Foo {
    fun init() {
        super.init(5)
    }
    
    fun printValue() {
        println(this.value*2)
    }
    
    fun superPrintValue() {
        super.printValue()
    }
}
var bar = Bar()
bar.printValue() // print 10
bar.superPrintValue() // print 5
```

如果访问的父类方法不存在，它会抛出 `AttributeError` 异常来提示用户该属性未找到。

```
class Foo {
    fun init(value) {
        this.value = value
    }
    
    fun printValue() {
        println(this.value)
    }
}

class Bar : Foo {
    fun init() {
        super.init(5)
    }
    
    fun superPrintValue() {
        super.printValua()
    }
}

var bar = Bar()
bar.superPrintValue()
```

输出：
```
AttributeError: The attribute 'printValua' is not found in the super class 'Foo'.
    at superPrintValue (xxx.cd.17)
    at xxx.cd (tmp.cd:21)
```

Candy 语言并不支持多继承。

## Built-in Classes

对于一些内置的类，有一些类是不可继承的，有一些类你也无法调用它的初始化器去创建实例。  

下面列出相对应的表格：

| 类           | 可继承  | 可实例化 |
|:------------:|:------:|:--------:|
| Integer      | false  | false    |
| Double       | false  | false    |
| String       | false  | false    |
| Callable     | false  | false    |
| Array        | false  | true     |
| Map          | false  | true     |
| Tuple        | false  | true     |
| Range        | false  | true     |
| Module       | false  | false    |
| Error 及子类  | true   | true     |
