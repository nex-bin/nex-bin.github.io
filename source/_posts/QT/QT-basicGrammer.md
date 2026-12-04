---
title: QT-basicGrammer
permalink: QT/basicGrammer/
date: 2026-11-15 09:27:09
tags: C++
---

## 类的实例化
### 类的继承以及类承接的参数
在一个类的声明文件中，比如KNXnetip如果需要使用QT内部的信号和槽机制，一般都会选择继承自QObject。
{% codeblock C++/basicGrammer KNXnetip.h   lang:objc first_line:1  line_number:true  highlight:true %}
class KNXnetip : public QObject 		#这里是表明继承关系。
{
	Q_OBJECT
public:
	explicit KNXnetip(QObject * parent = nulllptr);		#这里是表明接收的参数。
	~KNXnetip():
	
}
{% endcodeblock %}

{% codeblock C++/basicGrammer KNXnetip.cpp   lang:objc first_line:1  line_number:true  highlight:true %}
KNXnetip::KNXnetip(QObject * parent)
:QObject(parent)     #这里是表明继承关系。指出QObject是KNXnetip的父类。实例化时需要先实例父类，然后把参数parent传递给父类，调用父类的带参版本进行初始化。
{

}
{% endcodeblock %}


## 引用语法
### 引用的本质是给一个已有的空间起一个别名。
{% codeblock C++/basicGrammer test.h first_line:1  line_number:true  highlight:true %}
int a = 10;
int &ref = a; // ref 是 a 的引用（别名）
{% endcodeblock %}

引用的三大铁律：
- 必须初始化：引用在定义时必需绑定在一个已存在的变量上，不能先声明后绑定。 （int &ref; 是错误的）
- 不能重新绑定：引用一旦绑定到某个变量，这辈子就只能指向它，不能改成指向别人。
- 没有“空引用”：引用必须指向有效的内存，不存在指向 **`nullptr`**的引用。

### 引用的常见分类
- #### 普通引用（非const引用）
可以通过引用修改原变量的值。
{% codeblock C++/basicGrammer test.h first_line:1  line_number:true  highlight:true %}
int a = 10;
int &ref = a; // ref 是 a 的引用（别名）
ref = 20;
//此时 a 的值也变成 20
{% endcodeblock %}

- #### 常引用（const 引用）
形如 **`const int & ref`**。不可以通过这个引用去修改原变量。
最大用途：作为函数参数。它可以避免拷贝（提高性能），同时保证原数据不被意外修改。
{% codeblock C++/basicGrammer test.h first_line:1  line_number:true  highlight:true %}
void printInfo(const QKnxNetIpServerInfo &server) {
    // server.hostAddress() 可以读
    // server.setHostAddress() 编译报错，因为 const 限制了修改
}
{% endcodeblock %}
这就是为什么在遍历容器、或者暴露容器时，都要用 **`const auto &`** 或者 **`const QVector<……>&`**的原因。

- #### 右值引用（C++11引入）
形如 **`int & ref`**它通过用于绑定临时变量（比如函数返回的临时对象），是实现**`移动语义 move Semantics`**和 **`完美转发`** 的基础。

### 引用 VS 指针 （为什么C++更倾向引用？）
| 特性 | 指针（pointer）| 引用 （reference）|
|---|---|---|
| 语法 | **`int * p`**| **` int & r`**|
| 是否可为空 | 可以为 nullptr |不能为空，必须绑定有效对象 |
| 能否改指向 | 可以随时指向别的地址| 不能，终身绑定一个对象 |
| 内存占用 | 本身是一个占8字节的变量，寸地址 | 逻辑上是别名，底层通常也是指针实现，但语法上不占独立内存 |
| 使用方式 | 需要用 ** *p**解引用 | 像普通变量一样直接用 |

结论：当你能用引用的时候，尽量用引用。因为引用比指针更安全。

### 引用作为函数返回值的“致命陷阱”
当函数返回引用时，千万不要返回局部变量的引用。


{% codeblock C++/basicGrammer test.h first_line:1  line_number:true  highlight:true %}
// ❌ 致命错误：返回局部变量的引用（悬垂引用）
QVector<int>& getList() {
    QVector<int> localList = {1, 2, 3};
    return localList; 
} 
// 函数结束时，localList 被销毁。调用者拿到的是一个指向已释放内存的幽灵引用。使用它必定崩溃。
{% endcodeblock %}
正确的做法：
- 如果返回的是类内部的成员变量，只要保证这个类对象在使用引用期间还活着，就可以返回引用。（通常配合const,即const QVector<int>&）。
- 如果返回的是计算出来的临时数据，直接按值返回（QVector<int>）。现代C++编译器有RVO（返回值优化）和移动语义，不会产生额外的拷贝开销。

### 实际应用
- #### 范围 for 循环中的引用（消除Clazy警告）
{% codeblock C++/basicGrammer test.h first_line:1  line_number:true  highlight:true %}
// ❌ 每次循环都会拷贝一个 QKnxNetIpServerInfo（慢）
for ( auto device : list )

// ❌ 试图修改不可变容器，可能触发 Qt 隐式共享的深拷贝（Clazy 警告）
for ( auto & device : list )

// ✅ 黄金写法：只读且零拷贝
for (const auto &device : qAsConst(list)) 
{% endcodeblock %}

- #### 暴露容器
{% codeblock C++/basicGrammer test.h first_line:1  line_number:true  highlight:true %}
const QVector<QKnxNetIpServerInfo> & exposeDiscoveredDevice () {
	return discoveredDeviceList;
}
//调用者必须用引用接收，千万别用 auto 接收 （auto会推导成值，导致深拷贝）
const auto & list = deviceManager -> exposeDiscoveredDevice() ;
{% endcodeblock %}

### 总结
引用是C++ 的灵魂之一。记住：参数传大对象用 const 引用，循环遍历用 const auto & ,返回内部成员用 const 引用，返回局部变量绝对不能加 & 。