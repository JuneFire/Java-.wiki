* [jvm里面的一些参数以及组成](https://blog.csdn.net/qiyueqinglian/article/details/45970571)
* [类加载器与双亲委派模型](https://blog.csdn.net/u011080472/article/details/51332866)
* [类加载机制：全盘负责和双亲委托](https://blog.csdn.net/zhangzeyuaaa/article/details/42499839)
* [类加载的过程](https://www.cnblogs.com/dooor/p/5289994.html)
* [Java垃圾回收机制](http://www.importnew.com/19085.html)
* [能不能自己写一个类叫java.lang.System](https://blog.csdn.net/tang9140/article/details/42738433)
* [JVM 堆和栈的区别](https://www.cnblogs.com/gdufs/p/6407432.html)
* [JVM调优浅谈](http://www.cnblogs.com/xingzc/p/5756119.html)
1.寄存器：最快的存储区, 由编译器根据需求进行分配,我们在程序中无法控制。
2.栈：存放基本类型的变量数据和对象的引用，但对象本身不存放在栈中，
      而是存放在堆（new 出来的对象）或者常量池中（字符串常量对象存放在常量池中）。
3.堆：存放所有new出来的对象。
4.静态域：存放静态成员（static定义的）。
5.常量池：存放字符串常量和基本类型常量（public static final）。
6.非RAM存储：硬盘等永久存储空间。