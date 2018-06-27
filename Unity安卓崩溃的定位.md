### 闪退
    闪退的错误基本上是“Fatal Signal 11(SIGSEGV)”,即内存引用错误，错误栈中会有类似这种的符号“#00 pc 00a3b342”，需要有带符号表的so才能看懂。
### 定位方法
    一般说来定位崩溃有两种方式，一是打包的时候勾选“Development Build”，这样通过adb logcat可以直接看到崩溃日志，另一种就是通过符号表的方式来定位，这种方式更通用，Unity已将
参考文章：https://blog.uwa4d.com/archives/USparkle_Crash.html
