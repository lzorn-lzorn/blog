---
title: C语言内存分配 {0}
date: 2026-06-26 22:58:12
tags:
  - C++
  - 内存分配器
categories:
  - C++
cover: /lib/background/p5/3.jpg
---

# C语言的内存模型
```C
#include "stdio.h"
int a = 1;
int *p = &a;

int main(){
	int b = 2;
	void *q = molloc(16);
	*q = 4;
	printf("Hello World");
	return 0;
}
```
在这个程序执行之前, 进程中会有一个 `<_start>` 的调用标识(汇编的标号), 在这个标识中:
```asm
callq <main>
mov   %rax,  %rdi   # main 的返回值放入 rdi
mov   $0x3c, %rax   # 将系统调用的编号存用 rax
syscall             # 调用rax中存放的系统调用    
add   %al,   (%rax)
add   %al,   (%rax)
```
这个 `_start()` 会调用 `main()` 在 main 结束之后 将 `0x3c` 放入 rax 寄存器, 使用系统调用, 去调用 rax中系统调用的编号. 而在Linux中 `0x3c` 对应的系统调用是 `exit()`

在 `main` 的执行过程中, 
- 变量 `a` 和 `p` 由于是全局变量都会存在 `.data` 段中
- 变量 `b` 由于是局部变量会存在 对应进程的栈区
- 变量 `q` 由于是全局变量存在 对应进程的堆区
- `"Hello World"` 作为一个常量存在 `.rodata` 段中
- 函数 `printf` 存在 `.text` 段中

分这些段的原因是为了权限控制, 在main执行后, OS会根据数据的不同段赋予其对应的权限:
`.text` 代码段 R E, 可写可执行
`.rodata` 只读代码段 R
`.data` 数据段 R W 可写

汇编是不看类型的, 类型系统只对高级语言有效.
汇编只看指令码, 不同指令不同的操作生成的指令码不同 `int a >> 4` 生成 `asr` 算数右移, 如果是 uint_32 则移位生成 `shr` 逻辑右移指令. 所以**特殊的汇编指令抽象成了类型**

**全局数据**: 在C语言中全局数据的初始化会先于 `main()` 的执行, 同样在C++全局对象也会先于main执行, 而全局对象的构造函数会存于.init段中, 在 `main()` 之前调用全局构造
在C语言中, 常常出现 `struct` 中存放了一堆函数指针, 这些指针依旧存在.data段中, 但是编译器在编译时不能确定位置, 都会留下重定位标记, 等在链接器填这些地址. 

当调用 `printf("Hello World");` 时, 会生成
```asm
leaq offset(%rip), rid
call printf
```
实际上这个 `offset` 就是 `"Hello World"` 相对偏移量, 只是编译器不知道在哪里, 就会暂时保留, 同样编译器也不知道 `printf` 在哪里. 所以都会留下标识, 也叫做桩, 等待链接器去填写. 类似printf这样的在.so中的函数, 链接器回去查找 PLT 表去确定它的位置 .

**映射段(memory mapping segment)**: 该区域 内核将文件内容直接映射到内存. 任何应用都可以请求该区域. 文件进行IO操作时内存映射方便且高效, 所以他常常用于加载动态库, 还可以创建匿名映射, 不对应文件, 而是应用程序. 在Linux中, 如果使用malloc申请一块过大的内存, 则C库函数便会创建这种内存映射, 而不是使用堆内存. 过大是指超过 `M_MMAP_THRESHOLD` 字节, 默认为128KB, 可以通过 `mallopt()` 来调整. 


# 堆栈中的变量
## 栈中变量
由于栈的变量是由OS管理的, 这个过程是对于程序员隐藏的(透明的), 所以开发者并不会了解发生了什么. 同时, 栈内空间是相对比较小的. 
`int a[4]={1,2,3,4};` 这里的数组就是分配在栈空间, 你并不需要管理这个数组. 需要使用这个数组完成你需要的功能即可. 
同理 `char c='a';`这个字符所存在的空间也是栈空间. 
OS会在这个变量生命周期结束时, 自动释放这块内存. 变量的生命和其定义的位置息息相关
```
int main(){
	...
	int a;
	...
	for(int b = 0; b < 10; ++b){
		...
	}
	return 0;
}
```
上述变量`a`, 其生命周期就是从它开始被声明到函数结束, 但这个函数 又是`main`函数, `main`函数是程序的入口, 所有`a`会伴随着程序的结束而消亡. 但是变量`b`只能存活在for循环中. 

## 堆中变量
与栈不一样的是, OS并不会管理这块内存. 这块内存的申请和释放都是由C语言的开发者完成的. 
OS提供申请和释放的系统调用, C语言将这些系统调用封装为几个函数: `malloc`, `realloc`, `calloc`, `free`
### 申请
申请时, 函数会返回一块堆中连续内存. 由于堆内存不由OS管理, 所以如果多次申请会使得内存不连续, 产生很多碎片, 这并不是我们希望看到的. 所以申请内存时尽可能不要太频繁. 不然不仅仅会效率低下, 当申请内存过大时, 很可能出现性能断崖式下降, 这可能是由于OS内为了维护虚拟内存而频繁的换进换出. 
#### malloc
`void * malloc(size_t size);` 
这个函数接受的参数是需要的字节数, 返回的是一个`void *` 指针. 
1. 对于参数: 一般不会直接写一个数字, 而是根据变量和变量的数量而决定的. 例如　`malloc(n * sizeof(type))` : 需要n个类型为type大小的字节数. 如果写0返回NULL, 如果内存不够也是NULL.
2. 对于返回值: C语言中, void* 是一个万能指针, 它可以转换成任意需要的指针类型. 而我们接受一块堆内存的方式就是使用指针去接受, 所以这里需要使用类型转换, 把`void*` 转换成需要的指针类型例如 :  `char * str = (char * )malloc(15 * sizeof(char))`;
3. 对于返回的内存: 返回的内存是没有被初始化的, 其值是随机的. 所以当拿到这个未知的内存时, 应该将其初始化. 

#### calloc
`void * calloc(size_t count, size_t size);`
这个函数它会分配count个size大小的内存, 并且自动初始化内存为0. 不同于malloc, calloc还有一个隐藏的功能, 即在calloc内部会将 count 和 size 相乘, 如果发生溢出就会设置ENOMEM, 返回NULL. 这也就意味着, `calloc(n*sizeof(int),1);`和`calloc(n,sizeof(int))`是不等价的. 这也同时意味着malloc是一个不安全的函数, 因为其内部没有检测溢出(overflow)

#### realloc
`void * realloc(void * memblock, size_t newsize);`
不同于以上malloc和calloc, realloc会将ptr内存大小增加或减小到newsize
- 如果当前连续内存块足够 realloc的话, 只是将p1所指向的空间扩大, 并返回p1的指针地址
- 如果当前连续内存块不够长度, 再找一个足够长的地方, 分配一块新的内存p2, 并将p1指向的内容Copy到p2, 并释放p1指向的旧内存, 然后返回p2. 

#### aligned_alloc
`void * aligned_alloc( size_t alignment, size_t size);`
分配 size 字节未初始化的存储空间, 按照 alignment 指定对齐.  size 参数必须是 alignment 的整数倍. 
1. aligned_alloc 是线程安全的
2. 成功时, 返回指针
3. 失败时, 返回空指针. 
4. 传递不是 alignment 整数倍的 size , 或传递实现不支持的 alignment, 会令函数失败并返回空指针；


### 内存操作
#### strcpy
`char * strcpy(char * strDestination, char * strSource);`
其功能是将`strSource`复制到`strDestination`中. 以`\0`作为结束标志. 虽然`\0`是C语言中字符串数组结尾的标志, 但是在C语言中字符其实于整数无异. 
#### memcpy
`void * memcopy(void * dest, const void * src, size_t count);`
将 `src` 所指向的内存区域复制到 `count` 个字节到 `dest` 所指的区域. 实际上就是内存到内存的复制, 而且其效率大于 `strcpy`
[注意]  不同于 `strcpy`, `memcoy` 不是遇到`\0`就结束, 而是必然拷贝n个字节. 
1. 如果 `dest` 或者 `src` 是无效的, 则 `count` 返回 0
2. `src` 和 `dest` 是不可以重叠的
#### memmove
`void * memmove(void * dest, const void * src, size_t count);`
这个函数是 `memcpy` 更安全的版本, 其内部处理了 `src` 和 `dest` 重叠的情况, 所以效率会降低. 

#### memset
`void * memset(void * dest, int c, size_t count);`
将c复制到 `dest` 所指内存的前 `count` 个字符中, 这个函数会进行一个转换: (unsigned char)c

### 内存释放
通过申请得到的内存必须要使用free释放, 其实使用realloc去缩小为0也是可以的
`void free(void * ptr);`
1. `free()` 是线程安全的
2. 传入空指针, `free()` 什么都不做
3. 不要释放非动态内存
4. 不要再释放后访问已经释放的内存
5. 内存释放后, 也需要把原指向内存首地址的指针设置为 `NULL`

<div class="page-break" style="page-break-before: always;"></div>

# 内存对齐机制
内存对齐存在于 struct 和 union 等复合结构中
#### 规则
1. 对于struct和union来说, 其第一个数据成员要放在offset=0的地方. 如果第一个数据成员为某个复合结构的子成员, 则要根据子成员的类型存放在对应的整数倍的地址上
2. 结构体成员按自身长度自然对齐（所谓自然对齐, 指的是该成员的起始位置的内存地址必须是它自身长度的整数倍）. 如果结构体作为成员, 则要找到这个结构体中的最大元素, 然后从这个最大成员长度的整数倍地址开始存储
3. 结构体的总大小为结构体的 有效对齐值 的整数倍
	所谓有效对齐值
	1. 当未明确指定时, 以结构体中最长成员的长度为其有效对齐值
	2. 当用`#pragma pack(n)`指定时, 以n和结构体中最长成员的长度中较小者为其有效对齐值
	3. 当用`__attribute__ ((__packed__))`指定长度时, 强制按照此值为结构体的有效对齐值

#### `_Alignas()`
修改声明对象对齐要求的说明符, 有两个重载:(定义于`<stdalign.h>`) 
- `_Alignas(expression)`
- `_Alignas(type)`

[注意]
1. `_Alignas` 只能在声明不是位域(结构体或者联合体称为位域), 且不拥有寄存器存储类的对象时使用. 
2. 不能用于函数参数声明, 亦不能用于 `typedef`
3. 用于声明时, 设置被声明对象的对齐要求为: 
	1. 表达式的结果, 除非是0. 若是0, 则无意义
	2. 类型的对齐要求, 设置`_Alignas(type)`
4. 多个 `_Alignas` 说明符出现于同一个声明中时, 使用最严格者
```c
#include <stdalign.h>
#include <stdio.h>
//  每一个 struct sse_t 类型的对象会在 16 字节边界对齐
// （注意: 需要支持 DR 444 ）
struct sse_t{
  alignas(16) float sse_data[4];
};
// 这种 struct data 的每一个对象都会在 128 字节边界对齐
struct data {
  char x;
  alignas(128) char cacheline[128]; // 过对齐的 char 数组对象, 
                                    // 不是过对齐的 char 对象的数组
};
int main(void){
    printf("sizeof(data) = %zu (1 byte + 127 bytes padding + 128-byte array)\n",
           sizeof(struct data));
    printf("alignment of sse_t is %zu\n", alignof(struct sse_t));
    alignas(2048) struct data d; // 此 struct data 的实例会更严格地对齐
}
``` 

# 常见的内存管理问题
## 内存越界
所谓内存越界, 即你访问到申请空间之外 的情况. 
1. 对野指针解引用
2. 数组下标越界
3. 忽略了C风格字符串结尾的'\\0'
4. 试图访问已经释放的空间

## 内存泄露
指程序中己动态分配的堆內存由于某种原因程序未释放或无法释放, 造成系统內存的浪费, 导致程序运行速度减慢甚至系统崩溃等严重后果. 
1. 指针之间的复制, 导致一块内存的首地址丢失无法释放
2. 错误内存释放（可能只释放一部分）
3. 在函数中返回动态内存, 没有释放
说到底, 申请和释放没有对应. 

### 智能指针
所谓智能指针, 就是可以自动地释放动态分配地资源. 这个机制C语言语法没有原生地支持. 
**依靠编译器特有的指令**
例如: gcc 扩展: `__attribute__((cleanup(xxx)))`
```c
#define autofree __attribut__((cleanuo(_free_)))

__attribute__((always_inlines))
inline void _free_(void * ptr){
	free((void *) ptr);
}
```
cleanup修饰一个变量在该变量作用域结束后, 自动调用一个指定的方法. 这个是gcc支持的方法, 也就是说只有gcc可以这么写. 
![C语言内存管理01.png](../images/C语言内存管理01.png)
我们可以看到右边的汇编代码, 在return之后调用了free
如果你想在C语言上实现RAII的思想, 需要封装编译器扩展来实现. 关于智能指针可以参考C++的相关内容.

<div class="page-break" style="page-break-before: always;"></div>

# 内存池
[Bilibili-用户态内存分配器](https://www.bilibili.com/video/BV1HT4y1d7PN/?spm_id_from=333.337.search-card.all.click&vd_source=75cdf78dd1707c1077825f0501243c43)
所谓内存池, 其本质思路是 **由内存池进行管理一段内存, 用户程序的内存均由内存池管理**. 相当于实现用户程序的特化 malloc.
但是对于现代的malloc来说, 其本身也是一种内存池, 是由glic, glic++, CRT 来维护的内存池算法, 其目的是为了减少系统调用, 具体参考 [[glibc的malloc]]
每一个用户程序都是特化的, 按照每一个自身程序的特点来进行内存分配往往是内存池设计的核心.

以下说明内存池分配过程中一些常用的操作:
内存对齐检查的宏, 区别 `alignment` 一定是 >0 且是 2的幂次, 其核心操作为: `((alignment) > 0) && (((alignment) & ((alignment) - 1)) == 0)` 
这里 所有2的整数幂, 一定是只有一个位(bit) 是1其余全是0, 如果想与必然为0:
Eg: 十进制32 →  二进制10000; 十进制31 →  二进制 01111;
```C
#ifdef NDEBUG
    #define CHECK_ALIGNMENT(alignment) ((void)0)
#else /* 检查是否为2的幂且大于0 */
    #define CHECK_ALIGNMENT(alignment) do {                                  \
        assert(((alignment) > 0) && (((alignment) & ((alignment) - 1)) == 0) \
            && "Alignment must be a power of 2 and greater than 0");         \
        OS_EXTRA_CHECK_ALIGNMENT(alignment);                                 \
    } while(0)
#endif
```
至于 `OS_EXTRA_CHECK_ALIGNMENT` 只是为了兼容操作系统系统调用的对齐而写的, 如果需要直接从 系统调用中申请内存, 才需要考虑这个宏. 如下
```C
#ifdef _WIN32
    #define OS_EXTRA_CHECK_ALIGNMENT(alignment) do{                                 \
        SYSTEM_INFO sys_info;                                                       \
        GetSystemInfo(&sys_info);                                                   \
        assert((alignment) >= (sys_info.dwAllocationGranularity)                    \
                && "Alignment must be >= system allocation granularity on Windows");\
        printf(                                                                     \
            "Alignment is %zu, and System allocation granularity is %zu",           \
            static_cast<std::size_t>(alignment),                                    \
            static_cast<std::size_t>(sys_info.dwAllocationGranularity)              \
        );                                                                          \
    }while(0)
#else
    #include <unistd.h>
    #define OS_EXTRA_CHECK_ALIGNMENT(alignment) do {                                \
        std::size_t page_size = static_cast<std::size_t>(sysconf(_SC_PAGESIZE));    \
        assert(                                                                     \
            (alignment) >= page_size &&                                             \
            "Alignment must be >= system page size on POSIX systems"                \
        );                                                                          \
        printf("Alignment = %zu, System page size = %zu\n",                         \
            static_cast<size_t>(alignment), page_size);                             \
    }while(0)
#endif

```
如果需要直接从 系统调用 中申请内容, 而不使用 `malloc`, 则需要知道不同操作系统关于内存分配的系统调用

### container_of 操作
`container_of` 是 Linux 下的一个操作: 已知某个变量, 通过这个变量找到包含它的结构体变量.

在内存回收时, Free 接 受到的参数往往是 `void* addr;` 但是, 内存分配器管理的往往都是一个内存块, 
```C
struct MemBlock{
	void* addr;
	// ... 
};
```
其内部包含有 `void* addr` 此时就可以使用 `container_of` 来知道属于哪个 MemBlock 对象

```C
/**
 * container_of - cast a member of a structure out to the containing structure
 * @ptr:	the pointer to the member.
 * @type:	the type of the container struct this is embedded in.
 * @member:	the name of the member within the struct.
 *
 */
#define container_of(ptr, type, member) { \
	void* __mptr = (void*)(ptr);            \
	BUILD_BUG_ON_MSG(!__same_type(*(ptr), (type *)0)→ member)&& \
		!__same_type(*(ptr), void), \
		"pointer type mismatch in container_of()");\
	((type*)(__mptr - offsetof(type, member)));\
}
```
这里的 第第二行 `BUILD_BUG_ON_MSG()` 是一个类型检查宏:
```C
#define BUILD_BUG_ON_MSG(cond, msg) compiletime_assert(!(cond), msg);
```

`compiletime_assert` 是一个宏, 相当于断言: 如果 `cond == false`, 则终止编译, 并报错. 而 `__same_type(a, b)` 是一封装了编译器(gcc)的内建函数
```C
#define __same_type(a, b) __builtin_types_compatible_p(typeof(a), typeof(b))
```
`__builtin_types_compatible_p` 当 `typeof(a) == typeof(b)` 时, 返回 true.

最后的 `((type*)(__mptr - offsetof(type, member)));` 是核心操作, 其中 
```C
#define offsetof(type, member) ((size_t)&((type *)0)→ member)
```
变量的地(`__mptr`)减去偏移地址(`offsetof`), 得到宿主结构体的地址
![[offsetof.excalidraw]]

最后简化之后:
```C
#define container_of(ptr, type, member) { \
    (type *)( (char *)ptr - ((size_t)&((type  *)0)->member )); \
}
```
但是如果在C++ 中想复刻这个操作, 保证结构类型必须是标准布局类(standard-layout), 不然 [reinterpret_cast](https://www.en.cppreference.com/w/cpp/language/reinterpret_cast.html) 不能保证安全转换, 是未定义行为
```Cpp
// @function: 给定 void* addr 从而推算出其所属的成员变量
// @usage: Block<64>* block = container_of<Block<64>>(addr, offsetof(Block<64>, mem));
template<typename T, typename U>
static T* container_of(U* ptr, size_t offset){
    return reinterpret_cast<T*>(
        reinterpret_cast<char*>(ptr) - offset
    );

}
// @function: 给定 void* addr 从而推算出其所属的成员变量
// @usage: Block<64>* block = container_of<Block<64>>(addr, &Block<64>::mem);
template<typename T, typename U>
static T* container_of(U* ptr, U T::*member){
    size_t offset = reinterpret_cast<std::ptrdiff_t>(
        &(reinterpret_cast<T const volatile*>(0)->*member)
    );
    return contain_of<T, U>(ptr, offset);
}
```

