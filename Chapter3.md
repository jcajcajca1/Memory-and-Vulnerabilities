## 第三章 内存的运用

在上一章啊，我们了解了内存的分区和结构，那我们就放在那不用吗？其实在我们敲入第一个程序时，我们就已经开始使用它了。

### 3.1 你敲的第一个C语言程序

```c
#include<stdio.h>
int main(){
  printf("Hello World");
  return 0;
}
```
这里的“Hello World”就是放在.rodata（只读常量区）区的，再比如：
```c
#include<stdio.h>
int main(){
  int x;
  scanf("%d",&x);
  printf("%d",x);
  return 0;
}
```
x是一个局部变量，根据上一章学的，它应该在内存的栈区，事实也确实如此。

### 3.2 static or const?对内存使用有影响吗

但是在学习过程中，我遇到了一个让我折腾了很久的问题：

**static和const究竟对分区有没有影响，前者叫静态变量，静态？在静态区？后者可以让变量无法修改变量值，那应该也在静态区？**

其实会有影响，但不是完全取决于它们两个，为了解决这个问题，我们可以编写个程序试一试：

```c
#include<stdio.h>
int x=10;
int main(){
    int y=10;
    printf("&x=%p\n&y=%p",(void*)&x,(void*)&y);//%p要求的参数是void *，为了严谨要强制改变一下类型
    return 0;
}
```
这个实验程序怎么用呢？需要去加前缀（static或者const)，但首先，我们应该先把没有加前缀之前的结果记录下来：

初始数据：

  <img width="109" height="25" alt="截屏2026-12-26 14 17 34" src="https://github.com/user-attachments/assets/86108592-4045-4448-b1bb-80e66063bdeb" />
  
* 两个变量都是const：

<img width="111" height="36" alt="截屏2026-12-26 14 19 21" src="https://github.com/user-attachments/assets/f82d0329-8554-408f-ad1d-33371d228c14" />


* 两个变量都是static

<img width="118" height="31" alt="截屏2026-12-26 14 20 13" src="https://github.com/user-attachments/assets/06a98c99-6820-4db5-9a74-4c15329acbd1" />

* x是const，y是static

<img width="138" height="30" alt="截屏2026-12-26 14 21 33" src="https://github.com/user-attachments/assets/ea391cd7-bed1-4d19-bff6-5f70acb7ad92" />

* x是static，y是const

<img width="112" height="32" alt="截屏2026-12-26 14 22 52" src="https://github.com/user-attachments/assets/12efebd1-8c23-4f75-a2d6-e62640a1a8a8" />

通过这几次对比，我们就可以知道了:

一开始，x在静态数据区上，y在栈上，在所有的情况下，x都大概在0x10000....地址，我通过终端查了一下，0x100008....是静态数据区，在x有const修饰时的0x1000005...是只读常量节。y除了有static修饰下在静态数据区，其他情况都在栈上。

所以综上：
* **普通全局变量**默认位于静态数据区（.data），程序运行全程存在。

* **普通局部变量**默认位于栈上，随函数点用创建、返回销毁。

* 其实，const只限制“能不能改”，不单独决定存储位置：

  * 局部const仍然在栈上；
 
  * 全局const通常会进只读常量节
 
* static改变的是存储期和链接属性：

  * 局部变量加static后，不再位于栈上，而是进入静态数据区，与全局变量相邻；
 
  * 全局变量加static主要限制为本文本可见，位置仍在静态数据区。
 
* 两者同时出现时各管各的：

  * x是const、y是static->x偏只读节，y进静态数据区；
 
  * x是static、y是const->x在静态数据区，y仍在栈上。

const主要还是决定变量的能不能修改，在特定情况下会改变变量的内存分区。

static 中的“静态”指的是静态存储期（分配时机在程序加载时，生命周期贯穿整个程序运行），以及修饰文件作用域符号时的内部链接（仅本文件可见）；它既不表示值不可变，也不直接等于只读段。
