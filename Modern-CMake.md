# 尝试CMake记录

- 生成库时即使只需要头文件，也要添加一个空的源文件并包含头文件，否则会提示[CMake unable to determine linker language with C++](https://stackoverflow.com/questions/11801186/cmake-unable-to-determine-linker-language-with-c)

  Even if your "library" is header only, you should create one .cpp file that does a `#include` for each file. Even though there will be no output when your library is compiled, it will do syntax checking of your file, and also check for header dependencies (for example system headers) that you may have missed. 

- GNU/Linux![image.png](https://i.loli.net/2020/01/02/uc6bXvj1MfdnDJr.png)

- <https://cliutils.gitlab.io/modern-cmake/chapters/basics.html>

- target_include_directories和include_deirectories的区别

include_directories对之后的所有targets起作用；

target_include_directories只对指定的target起作用，并且可以设置权限。

**modern CMake的思想是所有的操作都针对targets，比如如果需要include某个目录，不同的targets各自使用target_include_directories进行包含。**

- PUBLIC PRIVATE INTERFACE

参考：

<https://cmake.org/pipermail/cmake/2016-May/063400.html> <https://stackoverflow.com/questions/26037954/cmake-target-link-libraries-interface-dependencies>

如果：

target_link_libraries(A PRIVATE B)，意义是虽然A依赖于B，但是B仅仅被A的实现（源文件）使用，在接口（头文件）中没有用到。如果另一个C依赖A，那么？

如果INTERFACE，表示仅仅在接口中用到了B，但是实现里没有用到B。这种情况多用在仅有头文件(header-only)的库中。

PUBLIC是指接口中和实现中都用到了B。如果不填，那么默认就是PUBLIC。

**如下面两张图所示，target有usage requirements和build requirements。其中build...是本target要完成编译需要满足的条件，包括要检索的头文件路径、源文件、编译器版本等；而usage...是本target给其他target做依赖时，传递给其他target的要求，也就是“能用”需要满足的要求。在给其他target做依赖时，build...是不可见的，其他target只会得到usage...。CMakeLists中常见的target_include_directories, target_link_libraries等就是在将后面的一些依赖target的usage...传递给第一个参数表示的target。**

**依赖的target的usage...可能传递给本target的usage...或者build...。那么究竟传到哪里去了呢？就是PUBLIC，PRIVAT和INTERFACE决定的。如果是PRIVATE，那么只传给build...；如果是INTERFACE，就只传给usage...；如果是PUBLIC，就都传递。下面的图虽然本targets用了object-library举例，但是所有的targets类型都是这样：**

![image.png](https://i.loli.net/2020/01/02/Ck957NpdrGnZxB4.png)

**这样，当本target传给其他target当依赖时，其他target又能顺着本target的usage...找到本target依赖的那些target的usage...。**

- 普通变量和cached变量

普通变量：set(my_var value)

cached变量：set(<variable> <value>... CACHE <type> <docstring> [FORCE])

cached变量会储存在cmakeCached.txt中。如果已经写进了这个文件中，那么如果CMakeLists中的语句不加false，那么不会修改这个变量的值。如果设置了同名普通变量，cached变量会被覆盖。

参考：<https://www.cnblogs.com/ncuneugcj/p/9756324.html> 里面包括两种变量的作用范围，相互关系，如何在子作用域修改父作用域的变量值等。

- 设置参数

-D可以修改cached变量的值。

-L列出可以修改的变量。

- ```cpp
  ${CMAKE_CURRENT_SOURCE_DIR}
  ```

![image.png](https://i.loli.net/2020/01/02/92WBvX1pqtPUcM6.png)

imported targets包含了所有的usage requirements，也就不需要分别include和link或设置compile要求，直接link就好。

不要在每个子目录下找相同的包，而是在一个位置找到包，然后将import targets提升到全局作用域（3.11之后，**存疑**）。

如果boost没有用modern cmake呢？

SYSTEM关键字是为了忽略警告 ？ 



