## Candy 语言类型
Candy 中的所有类型均为对象，都属于 Object 类的子类型。

此外，在 Candy 语言中函数也属于对象，你可以将一个函数作为实参传递或者从方法中返回一个函数。有一种通用的说法称这类函数为一等公民(First Class Object)。

## Number
Candy 支持两种数字类型，64位整型和双精度浮点型，它们之间都可以进行隐式转换。

``` candy
var i = 5
var d = 5.0
// 当整型加浮点型时会进行隐式转换，结果为浮点型。
println(i + d) // 10.0
```
数字类型支持 `+, -, *, /, %` 操作符。

## Bool

```
var bool = true
if (bool) 
    println("True")
else
    println("False")
// will print false
```

在条件表达式中， `null` 被默认为 `false` 类型，可以通过这样的特性来检测对象是否为 `null`。
```
if (obj) println("Obj is not null.")
else println("Obj is null.")

// 或者这样来预防 null。
obj && obj.set..
```

## String
String 用于表示一个字符序列。字符串可以用一对双引号来表示。

``` candy
var str = "Hello World"
println(str)
```

字符串支持与所有类型进行加法操作，在连接时，会调用另一个对象的 `_str` 方法获取它的字符串值。
``` candy
println("Integer: " + 5) // Integer: 5
println("Double: " + 5.5) // Double: 5.5
println("Strstr: " + "- -") // Strstr: - -
```

但要注意如果一个对象重载了加法运算符，那么它可能就不支持与 `String` 对象连接。

## Array
数组表示一组对象，它重载了 `_getItem` 方法，你可以通过操作符 `arr[i]` 去访问第 i 个元素，不过要注意， i 必须是整型。

```
var arr = [1, 2, 3, 4]
println(arr) // [1, 2, 3, 4]
println(arr[0]) // 1

// 你也可以修改元素。
arr[0] = 2
println(arr[0]) // is 2
```

你可以通过 `for` 循环快速遍历一个数组。
```
for (i in arr) {
    println(i)
}
```

`Array` 的 `size` 方法可以获取一个数组的长度。
```
var arr = [1, 2, 3, 4]
println(arr.size()) // is 4
```

数组提供了一个初始化器用于构造数组。这个初始化器接受两个参数：第一个为数组的长度，第二为数组中元素的默认值，如果这个值为函数类型，那就调用它并且将它的返回值作为元素。
```
var arr = Array(10, 5)
println(arr) // [5, 5, 5, 5, 5, 5, 5, 5, 5, 5]

var arr = Array(10, println)
// will print 0..10
println(arr) // [null, null...]
```

## Tuple
元组可以理解为一个不可改变的数组，你可以使用一对圆括号来表示它。
```
var tuple = (1, 2, 3)
println(tuple) // (1, 2, 3)
```

要注意，如果元组只有一个元素，那么它会与数学上的括号产生冲突。
```
var tuple = (1)
println(tuple) // 1
```

Candy 支持尾随逗号，可以在后面加个逗号来表示元组。
```
var tuple = (1,)
println(tuple) // (1) is a tuple.
```

通过数组的 `toTuple` 方法可以轻易的将数组转换成元组。
```
var tuple = [1, 2, 3].toTuple()
println(tuple) // (1, 2, 3)
```

元组是不可改变的，你只能访问它。
```
tuple[0] = 1 // will throw an error.

tuple[0] // correct.
```

通样，你也可以迭代元组，这里就不演示了。

## Map
`Map` 可以将一个 Key 和一个 Value 进行映射，它可以储存多个映射。

`Map` 重载了操作符 `map[key]`，你可以通过这样的方式来根据 Key 访问或者设置相对应的 Value.
```
var map = {"a": 0, "b": 1}
println(map["a"]) // print 0
map["a"] = 1
println(map["a"]) // print 1

map["c"] = 2 // add a new mapping.
println(map["c"]) // print 2
```

注意！`Map` 字面量不可作为语句出现在程序中，他会被识别为一个语句块。
```
{"a": 0, "b": 1} // syntax error.
```

## Function
在 Candy 语言中，函数也是对象。

通过 `fun` 关键字声明一个函数。
```
fun max(a, b) {
    return a > b ? a : b
}
println(max(5, 6)) // print 6
```

将函数作为参数传递。
```
fun foreach(arr, fn) {
    for (e in arr) fn(e)
}
foreach([1, 2, 3], print) // will print 123
```

## Lambda 表达式
Candy 提供了匿名函数支持。通过 `lambda` 关键字来编写匿名函数。
```
fun foreach(arr, fn) {
    for (e in arr) fn(e)
}
// lambda [paramter1 [, paranter2...]] body
foreach([1, 2, 3], lambda e -> print(e*2)) // will print 246
```