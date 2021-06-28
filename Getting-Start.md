## 在 Linux 上构建
因为 Candy 语言是使用 Java 写的，所以需要 Java 运行时环境。

下载 Candy 工具包：
``` shell
wget https://github.com/nano-go/JCandy-Lang/releases/download/0.0.1/candy.tar.gz
tar zxvf candy.tar.gz
```

将下载的 candy 目录的路径设置给 CANDY_HOME 环境变量：
```shell
export CANDY_HOME=.../candy/
```

设置别名：
``` shell
alias candy='java -jar --add-opens java.base/java.lang=ALL-UNNAMED $CANDY_HOME/libs/candy.jar'
```

测试：
``` shell
candy --help
```

## 运行你的第一个程序

创建 my_first.cd 文件
``` candy
println("Hello World.")
```

运行
```
candy my_first.cd
```

预期输出：
```
Hello World.
```

## 基础语法
Candy 程序由语句和表达式组成。
```
var a = 5
println(a); // 末尾的 ';' 是可选的。
```

大括号风格，使用大括号来表示一个语句块。
```
if (a > b) {
    println(a)
}
```