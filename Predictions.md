# Preconditions
Guava提供了一些前置条件检查工具，强烈建议静态导入。
每种方法有三种变体：
* 无参方法，异常直接被抛出，不带任何错误信息。
* 包含一个Object参数，异常被抛出时，会带上Object.toString()的内容。
* 一个String类型的参数，再加上几个Object类型参数，类似printf的用法。
  * checkNotNull checkArgument checkState有大量的重载方法，以避免一些基本类型的装箱操作和变量数组的预分配。
栗子
```
checkArgument(i >= 0, "Argument was %s but expected nonnegative", i);
checkArgument(i < j, "Expected i < j, but %s >= %s", i, j);
```

| Signature| Description|Exception thrown on failure|
|---|---|---|
|checkArgument(boolean)|检查参数是否为true|IllegalArgumentException|
|checkNotNull(T)|检查是否为非空，返回值也是T，可以直接链式调用| NullPointerException|
|checkState(boolean)|Checks some state of the object, not dependent on the method arguments. For example, an Iterator might use this to check that next has been called before any call to remove|IllegalStateException|
|checkElementIndex(int index, int size)|检查index是否合法| IndexOutOfBoundsException|
|checkPositionIndex(int index, int size)|检查index是否合法| IndexOutOfBoundsException|
|checkPositionIndexes(int start, int end, int size)|检查[start, end)是否是合法的范围| IndexOutOfBoundsException|

出于几个原因，我们更倾向于我们的Predictions而不是Apache Commons的
* 静态导入后，语义清晰
* checkNotNull 返回经过校验的参数，可以在一行中`this.field = checkNotNull(field);`来使用
* 简单，printf-style风格的异常信息，这也是我们为什么推荐checkNotNull而不是Objects.requireNonNull。

我们推荐将多个Predictions条件放在不同的行中，这样，哪一行的Predictions没过可以方便的看出来。而且应该对每个Predictions加上自己的异常信息以便于排查。