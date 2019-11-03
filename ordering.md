# 概述
Ordering是guava的流式比较类，可以用来构建复杂的比较器用于对象集合中的比较。本质上讲，Ordering类不过是特殊的Comparator接口的实现，Ordering实现了一些依赖于Comparator的方法，Ordering提供了链式的方法来增强现有的比较器。
# 构造
由静态方法构造

|method|description|
|---|---|
|natural|使用两个对象的自然顺序比较|
|usingToString()|使用两个对象的字符串表示形式的字典序比较，字符串由toString得来|

使用Compatror对象得到Ordering对象更简单 Ordering.from(Comparator).
最常用构造Ordering实例的方法是直接实现Ordering的抽象类

```
Ordering<String> byLengthOrdering = new Ordering<String>() {
  public int compare(String left, String right) {
    return Ints.compare(left.length(), right.length());
  }
};
```

# 链式操作
通过一个给定的Ordering可以转换为一些其他类型的Ordering对象。

|method|description|
|---|---|
|reverse()|返回一个反序的Ordering|
|nullsFirst()|返回一个Ordering实例，将null放在非null之前，其他的按照原有逻辑排序|
|compound(Comparator)|返回一个使用特定Conparator类型的Ordering|
|lexicographical()|返回一个Ordering，根据字典序对可迭代对象排序|
|onResultOf(Function)|返回一个Ordering对象，对待排序对象先执行Function结果再排序|

比如想对一个对象Foo排序

```
class Foo {
  @Nullable String sortedBy;
  int notSortedBy;
}
```

```
Ordering<Foo> ordering = Ordering.natural().nullsFirst().onResultOf(new Function<Foo, String>() {
  public String apply(Foo foo) {
    return foo.sortedBy;
  }
});
```
Ordering的链式调用是从右往左执行的，对于一个Foo对象，先执行apply方法，将null值挪到前面。

## 应用
|Method|Description|
|---|---|
|greatestOf(Iterable iterable, int k)|返回topK最大的|
|isOrdered(Iterable)|检验Iterable是否是非降序排列的|
|sortedCopy(Iterable)|返回Iterable的经排序的List|
|min(E, E)|返回两个值中较小的一个，若相等，返回前一个|
|min(E, E, E, E...)|返回多个值中最小的，如果有多个最小值，返回第一个|
|min(Iterable)|返回Iterable最小的Element，如果Iterable为empty，抛出NoSuchElementException异常|
