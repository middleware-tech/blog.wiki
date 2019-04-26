### 虚拟机
***
目前主流的Java虚拟机为HotSpot，常用的虚拟机还有IcedTea(OpenJDK)，JRocket，J9 VM(IBM)等。

* HotSpot：它实现 Java 虚拟机规范，并作为 Java 运行时环境中的一个共享库来提供。作为 Java 字节码执行引擎，它在多种操作系统和架构上提供 Java 运行时设施，如线程和对象同步。它包括自适应将 Java 字节码编译成优化机器指令的动态编译器，并使用为降低暂停时间和提升吞吐量而优化的GC收集器来高效管理 Java 堆。它为分析、监视和调试工具及应用程序提供数据和信息。

* IcedTea： IcedTea长期以来一直是OpenJDK的一套补丁，它有一个 基于“./configure”的不同的构建系统。目的就是要用开源实现去替换OpenJDK中那些非开源部分。

* JRocket: JRockit是一个专有Java虚拟机（JVM），最初是由Appeal Virtual Machines开发的，2002年被BEA Systems收购，2007年BEA Systems被Oracle收购，2008年又成为Oracle Fusion Middleware的一部分。基本JRockit JVM是世界上最快的JVM。

* J9 VM: IBM Technology for Java Virtual Machine（J9 VM）是 IBM 自己开发的一款 JVM，它支持在当前流行的大部分平台上的安装和使用，这其中就包括 IBM i。

