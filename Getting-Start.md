## Candy Language
一个基于 Class 实现的面向对象、函数式和动态类型脚本语言，拥有简单的流程控制、异常处理等特性。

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

## 在 Linux 上运行第一个程序

创建 my_first.cd 文件
``` candy
println("Hello World.")
```

运行
``` shell
candy my_first.cd
```

预期输出：
``` shell
Hello World.
```

## 性能
因为是使用 Java 编写的虚拟机，所以性能可能不太乐观。相对于其他脚本语言，在没有 JIT 的优化下可能要慢几倍。