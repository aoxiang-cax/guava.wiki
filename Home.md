# User Guide
Guava项目包含了很多google的java项目所依赖的一些核心库：集合，缓存，基本类型，并发库，通用注解，字符串处理，输入输出等，每一个都在被google的开发者所使用。
通过JavaDoc来学习并不是一个有效的学习方式，因此，这里提供来一个较为可读的文档来说明那些Guava中主要的特性。
* 基本工具：让你更方便愉快的使用java语言
  * [null的使用和避免](UsingAndAvoidingNull)：null是有歧义的，我们有时不知道返回值是空还是压根没有返回，因此在guava中，对空的处理是fast-fail的，尽可能的早把问题抛出，而不是盲目的接受null值并向下传递。
  * 前置条件[Predoctions](Predictions)：更简单的对程序里的前置条件进行判断
  * [通用对象方法](CommonObject)：简单的实现Object的方法，如hashCode(),toString()等。
  * [Ordering](ordering)：流畅的Comparator类。
  * Throwables：简化异常(Exception)和错误(Error)的传播和检查
* 集合(Collections):对JDK集合的扩展，这是guava中最成熟和受欢迎的部分。
  * 不可变集合，用于防御性变成，常量集合和效率提高。
  * 新集合类型：jdk中未提供的集合类型，如：多集，多映射，表，双向映射等。
  * 强大的集合工具：java.util.Collections没提供的操作。
  * 扩展工具：使得如实现迭代器，集合装饰器等操作变得简单。
* 图：对图这种数据结构建模的库，主要功能包括：
  * 图：无权图
  * 有权图
  * 网络：一个边是不同对象的图
  * 支持可变和不可变，有向和无向图和一些其他属性
* 缓存：本地缓存，支持多种过期行为
* 函数式编程：使用guava函数式风格的编程可以有效的简化代码
* 并发库：强大简单的抽象，使得正确的编写并发代码更容易
  * ListenableFuture：Futures,结束后会执行回调。
  * Service：处理复杂的状态
* Strings: 有用的String的工具类，提供来一些如splitting joining padding 等有用的方法
* 基本类型：对如int char等基本类型的操作，提供了一些jdk中没有的方法
* ranges：用于处理连续或者离散的可比较类型的ranges。
* I/O：简化I/O操作
* [Hashing](Hashing):提供比Object.hashCode()更复杂的hash实现，包括布隆过滤器
* 事件总线：在组件之间进行发布-订阅通信，不要求各组件之间彼此显式注册
* [Math](Math): 提供jdk中没提供的一些数学方法
* 反射：实现java反射功能