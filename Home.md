* 在这里记录我秋招的点点滴滴吧，我会将我平时遇到的问题及总结不定时在这更新，希望能给大家带来帮助，也希望能共同进步。
# Python
## 1.迭代器与生成器的区别
首先认识一下什么叫可迭代对象：若一个类想要成为可迭代对象，即里面的元素能够一个一个取，
内部一定实现了__iter__方法

### 迭代器：遵循迭代器协议，类必须有__iter__,__next__方法

迭代器有效性：任何插入操作都将损坏Dict,Set迭代器,
             迭代器一旦耗尽，便不再可以使用，即使继续往容器中增加元素也不行
             尾插入操作不会损坏指向当前元素的List迭代器
             尾插入操作会损坏List尾迭代器，即List变长后，迭代器的终点也随之变化，即原先的尾迭代器将不再适用
               
for循环就是基于迭代器协议提供了一个统一的可以遍历所有对象的方法，
即在遍历之前，先调用对象的__iter__方法将其转换成一个迭代器，
然后使用迭代器协议去实现循环访问

### 生成器：
--是Python特有的一组特殊语法，主要目的是提供一个基于函数而不是类的迭代器定义方式

--生成器函数：常规函数定义，但是使用yield语句而不是return语句返回结果。yield语句一次返回一个结果，在每个结果中间，挂起函数的状态，以便下次重它离开的地方继续执行

--生成器表达式：类似于列表推导，但是，生成器返回按需产生结果的一个对象，而不是一次构建一个结果列表

--本质：迭代器

--特点：惰性运算，开发者自定义

--使用生成器的优点：延迟计算，一次返回一个结果。也就是说，它不会一次生成所有的结果，这对于大数据量处理，将会非常有用。

相关面试题：
--
````def demo():````
    ````for i in range(4):````
        ````yield i````

````g=demo()````

````g1=(i for i in g)````
````g2=(i for i in g1)````

````print(list(g1))#[0,1,2,3]   此时print(g1)是生成器对象，用list调用生成器next方法取值````
````print(list(g2))#[]  由于g1值被取完了，所以为空````


````--````
````def add(n,i):````
    ````return n+i````

````def test():````
    ````for i in range(4):````
        ````yield i````

````g=test()````
````for n in [1,10]:````
    ````g=(add(n,i) for i in g)````

````print(list(g))#[20, 21, 22, 23]    n = 10：g = (add(n,i) for i in (add(n,i) for i in test()))````

### 闭包跟装饰器

--什么是闭包

def f(name):
    def g():
        print(name)
    return g
这个函数内含还有一个函数，并且这个内嵌函数使用了外部函数的变量，外部函数返回值是内部函数的引用，这种函数被称为闭包。
跟普通函数不同的是，内嵌函数g()用了外部变量name，使外部变量生命周期被延长了。
变量生命周期被延长是因为闭包会使用python中一个魔法属性__closure__，它负责把外部变量生命周期延长
--装饰器
实质上是闭包的实现
--多个装饰器执行顺序
由外到内，逐层返回

### 重载
--函数重载主要是为了解决两个问题：
    可变参数类型和可变参数个数
    对于可变参数类型，python能接受任意类型的变量
    对于可变参数个数，python可以用缺省参数解决
    所以python不需要重载
  

  
    
### 单下划线和双下滑线的区别
1、前后都有双下划线-特殊变量
变量名类似__xxx__的，也就是以双下划线开头，并且以双下划线结尾的，是特殊变量，特殊变量是可以直接访问的，不是private变量，所以，不能用__name__、__score__这样的变量名
2、前面双下划线-私有变量
在Python中，实例的变量名如果以__开头，就变成了一个私有变量（private），只有内部可以访问，外部不能访问，连子类对象都不能访问。
双下划线开头的实例变量是不是一定不能从外部访问呢？其实也不是。不能直接访问__name是因为Python解释器对外把__name变量改成了_${classname}__name，所以，仍然可以通过_${classname}__name来访问__name变量。但是强烈建议你不要这么干，因为不同版本的Python解释器可能会把__name改成不同的变量名
3、前面单下划线-口头私有变量
以一个下划线开头的实例变量名，比如_name，这样的实例变量外部是可以访问的，不能通过import导入，但是，
按照约定俗成的规定，当你看到这样的变量时，意思就是，“虽然我可以被访问，但是，请把我视为私有变量，不要随意访问”。 



### @property的作用
既能检查参数是否符合要求，又能用类似属性的方法访问类的变量
class Student(object):

    @property
    def birth(self):
        return self._birth

    @birth.setter
    def birth(self, value):
        self._birth = value

    @property
    def age(self):
        return 2014 - self._birth
    # 若没有定义setter方法，就是只读属性




  
   
### 新式类&经典类
--新式类
    创建时继承内置object对象，经典类是直接声明的，python3里全部都是新式类
--内置object对象
1. __new__，__init__方法
这两个方法是用来创建object的子类对象，静态方法__new__()用来创建类的实例，然后再调用
__init__()来初始化实例。
 
2. __delattr__, __getattribute__, __setattr__方法
对象使用这些方法来处理属性的访问
 
3. __hash__, __repr__, __str__方法
print(someobj)会调用someobj.__str__()， 如果__str__没有定义，则会调用someobj.__repr__()，
 
 
 
### __str__()和__repr__()的区别：

默认的实现是没有任何作用的
__repr__的目标是对象信息唯一性
__str__的目标是对象信息的可读性
容器对象的__str__一般使用的是对象元素的__repr__
如果重新定义了__repr__，而没有定义__str__，则默认调用__str__时，调用的是__repr__
也就是说好的编程习惯是每一个类都需要重写一个__repr__方法，用于提供对象的可读信息，
而重写__str__方法是可选的。实现__str__方法，一般是需要更加好看的打印效果，比如你要制作
一个报表的时候等。
可以允许object的子类重载这些方法，或者添加新的方法。


### __new__，__init__方法

--__new__用来创建类的实例
    利用__new__实现单例模式：
    class Singleton(object):
        _singletons = {}
        def __new__(cls):
            if not cls._singletons.has_key(cls):            #若还没有任何实例
                cls._singletons[cls] = object.__new__(cls)  #生成一个实例
            return cls._singletons[cls]                             #返回这个实例

### __slots__
python有个强大的功能，就是可以给实例动态绑定方法和属性，但是我们如果想要限制实例的属性该怎么办？
定义一个__slots__变量，只允许绑定name的对象：
                        class Student(object):
                            __slots__ = ('name')
但是这个方法对子类无效，除非子类自己定义一个__slots__



### MRO(Method Resolution Order， 方法解析顺序)
--经典类，从左到右，深度优先
--新式类，从左到右，广度优先


### 单例模式的几种实现方式
--装饰器版本：
借助装饰器，开辟一个独立的命名空间，存放一个instance字典，在每次实例化的时候，会查看命名空间里有没有类实例，如果没有就创建，返回这个实例
    def singleton(cls):
        instances = {}
        def getinstance(*args, **kw):
            if cls not in instances:
                instances[cls] = cls(*args, **kw)
            return instances[cls]
        return getinstance

    @singleton
    class MyClass:
      ...

--使用__new__方法:
这里运用了反射，只要是继承了单例类的类，第一次实例化的时候都会调用父类（即Singleton）的构造方法（__new__),
然而可以看到在Singleton的new方法里，又调用了自己的父类即object的new方法并返回了一个类实例，作为单例。
其主要的思想就是类的实例化可以有任意次，但是父类只有一个且父类包含的方法和变量不会随着子类的实例化进行重置，这里可以通过dir()查看实例化子类前后方法的变化，
可以看出多出了个_instance属性
但是这里有个问题就是多线程中无法保证数据的安全，解决方法是加锁
    class Singleton(object):
        def __new__(cls, *args, **kw):
            if not hasattr(cls, '_instance'):
                orig = super(Singleton, cls)
                cls._instance = orig.__new__(cls, *args, **kw)
            return cls._instance

    class MyClass(Singleton):
        a = 1
    改进版：
        import threading
        class Singleton(object):
            _instance_lock = threading.Lock()   # 加锁
            def __new__(cls, *args, **kw):
                if not hasattr(cls, '_instance'):       # 这里进行判断是为了优化创建单例模式后，重复取锁，直接返回类实例即可
                    with _instance_lock:
                        if not hasattr(cls, '_instance'):
                            orig = super(Singleton, cls)
                            cls._instance = orig.__new__(cls, *args, **kw)
                return cls._instance


--共享属性
创建实例时把所有实例的__dict__指向同一个字典,这样它们具有相同的属性和方法.

    class Borg(object):
        _state = {}
        def __new__(cls, *args, **kw):
            ob = super(Borg, cls).__new__(cls, *args, **kw)
            ob.__dict__ = cls._state
            return ob

    class MyClass2(Borg):
        a = 1

--import方法
    作为python的模块是天然的单例模式

    # mysingleton.py
    class My_Singleton(object):
        def foo(self):
            pass

    my_singleton = My_Singleton()

    # to use
    from mysingleton import my_singleton

    my_singleton.foo()


### python中的作用域
--  Python中一个变量的作用域总是由在代码中被赋值的地方所决定的。

    当 Python 遇到一个变量的话他会按照这样的顺序进行搜索：

    本地作用域（Local）→当前作用域被嵌入的本地作用域（Enclosing locals）→全局/模块作用域（Global）→内置作用域（Built-in）

### GIL线程全局锁
Python为了保证线程安全而采取的独立线程运行的限制,说白了就是一个核只能在同一时间运行一个线程.对于io密集型任务，python的多线程起到作用，
但对于cpu密集型任务，python的多线程几乎占不到任何优势，还有可能因为争夺资源而变慢。


--这里了解一下并行并发的区别
    并行：多个进程在同一时刻运行
    并发：多个进程在同一时间间隔运行
GIL锁并不意味着多线程是CPython的禁区，对于IO密集型任务，线程会在发生阻塞时主动释放GIL，以便
其他线程得以执行，而对于计算密集型任务采用超时策略，即当GIL被其他线程占用时，等待线程
会阻塞一段时间，如果超时后，依然无法取锁，则发出请求，设置一个全局条件变量，正在执行的线程
在解释循环内会检查该标记，然后释放锁，自身进入等待状态。
虽然GIL的存在让多线程无法并行，但依然可以实现多任务并发
对于计算密集型任务，除使用多进程架构外，还可以用C来编写多进程扩展，以绕开解释器的限制



### Python垃圾回收机制（引用计数为主，分代回收为辅）
--引用计数(可能会导致循环技术，导致内存泄漏)
在源码中，每个对象头部都有一个引用计数器，引用该对象时，技术增加，反之减小。
当计数归零时，立即调用回收函数清理并释放内存，对计数的操作，用两个宏函数实现。
但是这两个东西非常麻烦，一旦出错或者忘记调用，要么计数无法归零导致内存泄漏，
要么忘记增加计数让对象提前回收，另外，它还会引发内存管理问题，对象在传递过程中，
即便内容未被修改，可引用计数依然让其内存发生了变动，这可能会导致CPU缓存错失率提升，甚至让
写时复制（Copy-on-write）机制失效。
--标记-清除机制（此机制是解决循环引用的关键步骤）
基本思路是先按需分配，等到没有空闲内存的时候从寄存器和程序栈上的引用出发，
遍历以对象为节点、以引用为边构成的图，
把所有可以访问到的对象打上标记，然后清扫一遍内存空间，把所有没标记的对象释放。
--内存泄漏
不使用一个对象时使用: del object 来删除一个对象的引用计数就可以有效防止内存泄漏问题。
通过 Python 扩展模块 gc 来查看不能回收的对象的详细信息, 也可以通过 sys.getrefcount(obj) 来获取对象的引用计数, 并根据返回值是否为 0 来判断是否内存泄漏。
--分代技术
分代回收的整体思想是：将系统中的所有内存块根据其存活时间划分为不同的集合，
每个集合就成为一个“代”，垃圾收集频率随着“代”的存活时间的增大而减小，存活时间通常利用经过几次垃圾回收来度量。
Python默认定义了三代对象集合，索引数越大，对象存活时间越长。
举例： 当某些内存块M经过了3次垃圾收集的清洗之后还存活时，
我们就将内存块M划到一个集合A中去，而新分配的内存都划分到集合B中去。
当垃圾收集开始工作时，大多数情况都只对集合B进行垃圾回收，
而对集合A进行垃圾回收要隔相当长一段时间后才进行，
这就使得垃圾收集机制需要处理的内存少了，效率自然就提高了。在这个过程中，
集合B中的某些内存块由于存活时间长而会被转移到集合A中，
当然，集合A中实际上也存在一些垃圾，这些垃圾的回收会因为这种分代的机制而被延迟。

--内存池机制
在Python中, 大多数申请的都是小块的内存, 会执行大量的malloc和free操作。
Python引入了一个内存池机制, 用于管理对小块内存的申请和释放, 即Pymalloc机制。它将不用的内存放到内存池而不是返回给操作系统。
当申请的内存小于256字节时, PyObject_Malloc会在内存池中申请内存; 
当申请的内存大于256字节时, PyObject_Malloc的行为将蜕化为malloc的果你分配又释放了大量的整数, 用于缓存这些整数的内存就不能再分配给浮点数。
行为。
当然, 通过修改Python源代码, 我们可以改变这个默认值, 从而改变Python的默认内存管理行为。
对于Python对象, 如整数, 浮点数和List, 都有其独立的私有内存池, 对象间不共享他们的内存池。也就是说如