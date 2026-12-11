# 第 9 章 构建和安装 FreeBSD 内核

作为内核开发者，需要理解内核的构建过程。要调试 FreeBSD 内核，就必须能够构建一个内核。已知有两种做法：

构建并安装内核的受支持流程，记录在 FreeBSD 手册的[构建并安装自定义内核](https://docs.freebsd.org/en/books/handbook/kernelconfig/#kernelconfig-building)一章中。

>**注意**
>
> 本章假定读者已经熟悉 FreeBSD 手册的[构建并安装自定义内核](https://docs.freebsd.org/en/books/handbook/kernelconfig/#kernelconfig-building)一章中所述的内容。如果不是这样，请先通读上述章节，弄清构建过程是如何运作的。

## 9.1. 更快但更脆弱的方法

在着手处理内核代码时，用这种方式构建内核可能很有用，而且如果只在内核配置文件中改动了一两个选项，它实际上可能比文档所述的流程更快。另一方面，它也可能导致出乎意料的内核构建失败。

1. 运行 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 生成内核源代码：

   ```sh
   # /usr/sbin/config MYKERNEL
   ```

2. 切换到构建目录。按上面的方式运行 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 后，它会打印出该目录的名称。

   ```sh
   # cd ../compile/MYKERNEL
   ```

3. 编译内核：

   ```sh
   # make depend
   # make
   ```

4. 安装新内核：

   ```sh
   # make install
   ```
