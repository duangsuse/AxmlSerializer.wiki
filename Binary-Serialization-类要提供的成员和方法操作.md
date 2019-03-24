# Binary Serializatoin

为了使 AxmlSerializer 能够优雅地处理二进制文件格式，必须有一个合适的类辅助它完成底层的二进制操作，诸如读写整形数、字符串等

参考 [加强版二进制读写器 BinaryDataReader](https://www.cnblogs.com/conmajia/p/a-more-powerful-binary-reader-writer.html)

`java.io.DataInput` 是一个二进制流接口规范，但是明显地，我们只是应该将它的实例作为输入，再加以过程组合形成新的体系。
`DataInputStream` 是它的一个实现

不同于 AxmlParser，我们不使用 Delegate（`Reader` 拿到一个输入流的实现，在上面简单地转发所有方法，Extension 则继承它，添加方法并且提供真正的子类输入流实现），而是简单地继承 `DataInputStream` （虽然 Kotlin 支持 `by` Delegate）尽可能少地添加额外复杂性（我们实际上只需要处理 `InputStream` 而已，而且 `DataInputStream` 实际上已经足够用了）以留足时间解决关于文件格式真正的问题。

我希望 AxmlSerializer 不要过于复杂（比如，弄一大堆字节数组处理帮助方法，手动用 position 索引数组、手动 subsequence、子解析器），尽可能以最好的组合优先方式，aapt2-compatible 的方式解析/输出 AXML 结构

[ChunkParser](https://github.com/duangsuse/AXMLEdit/blob/master/src/main/java/cn/wjdiankong/axmledit/helper/ChunkParser.java)

[AAPT](https://github.com/sdklite/aapt/blob/master/src/main/java/com/sdklite/aapt/ChunkHeader.java)
[AXML](https://gist.github.com/duangsuse/3ae94e339eb188fa4ec8a87b6e105331)

我们要求它是 __完全面向对象的__，面向输入流的，不应该出现手动传递输入流引用的方法。

## 它要支持的操作

首先，对于二进制数据操作上的基础属性，它要支持一些基础操作：
尽可能面向 Scanner 的组合。

但出于对『完全解析』和业务逻辑需要的考虑，不会支持流定位（seek IO）方法，但会尽可能实现 mark/reset 方法（比如，在解析 AXML String Pool 时）

+ 指定临时字节顺序（ByteOrder）
+ 读取 `\0` 字符串和长度前缀字符串
+ 临时指定字符串编码
+ 读取各种数值类型，长度包括 `8 16 32 64`、有符号或无符号
+ 判断本机默认字节长，提供 `size` 机器大小操作方法
+ 读取浮点数，长度包括 `32 64`
+ 读取任意类型的数组（包括长度前缀数组），并且支持 Lambda `also` 操作以支持更多种类的数组
+ 断言方法（CheckNext）和 skip（nextN），基于异常系统（并且支持自定义 message lambda）
+ 基于异常的 EOF Exception
+ file size、current position、mark/reset

还有这些糖方法：

+ readEnum（还要接受类型）
+ readStruct （按顺序读取指定基元类型的值，Annotation 来指定额外信息，比如 ScanMode、Encoding、ByteOrder、Signed/Unsigned（如果是 unsigned 定义时就只能用下一个长度阶的数据类型了，比如 unsigned short 得定义为 int、unsigned long 就得定义为 `BigInteger`，为了保证数值稳定信息不丢失）、SkipBytes）

+ readUntilCase （expected, possiblities...）
