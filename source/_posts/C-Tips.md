---
title: 'C++'
date: 2022-07-14 17:03:38
toc: true
categories: CS Language
tags: 
    - C++
    - Shell
---

### Introduction
C++是一种兼具面向过程和面向对象特征的编程语言
<!--more-->
### Start

* **让我们写下第一个C++文件!**

{% codeblock hello.cpp lang:cpp %}
#include <iostream>

using namespace std;

int main()
{
    cout << "Hello World!" << endl;
    return 0;
}
{% endcodeblock %}

* **使用Linux命令行来调用编译器**
```shell
$ g++ -o hello hello.cpp
```
* **运行编译好的程序**
```shell
$ ./hello
Hello World!
```


