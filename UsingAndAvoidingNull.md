# UsingAndAvoidingNull
对Null对使用不当可能会造成很多错误，通过学习google对代码库，我们可以发现，95%的集合中是不应该包含任何null值的，对于null值对处理尽可能对快速失败，而不是默默接受，对开发者来说是有帮助的。
而且，null值的返回是歧义的，比如map.get(key)的返回值为null时，我们不知道是集合中没有这个key而返回null或者是集合中key的value就是null。所以尽量使用其他返回来使语义变得清晰。
## 一些case
* 如果你想使用null值作为map对value，不如直接另外维护一个null值或者非null值的集合。如果你使用一个包含null值的稀疏的list，不如直接转为维护一个map<Integer,V>.
## Optional
很多时候，使用null值往往是代表一种不存在，Optional<T>是一种用不为空的Optional<T>来取代可能为null的T的方法，Optional<T>要么包含非空的T，要么什么都不包含，不会出现null值的情况。

```
Optional<Integer> possible = Optional.of(5);
possible.isPresent(); // returns true
possible.get(); // returns 5
```
一些常见的Optional的用法。

### 构造Optional

|method|description|
|----|---|
|Optional.of(T)|给定一个非空T构造optional，如果T为null直接快速失败|
|Optional.absent()|返回一个empty的Optional|
|Optional.fromNullable(T)|将一个可能为null的T转换为Optional类型|

### 查询方法
都是非静态方法

|method|description|
|---|---|
|boolean isPresent()|当Optional不包含null值时返回true。|
|T get()|返回Optional<T>包含的T类型，T一定是非空的，否则抛出IllegalStateException异常|
|T or(T)|返回Optional<T>包含的T类型，如果Optional是empty的，返回指定的default|
|T orNull()|返回Optional<T>包含的T类型，如果Optional是empty的，返回null，fromNullable的反向操作|
|Set<T> asSet()|返回Optional中包含的T对象的Set，如果Optional是empty，返回empty的set。|

### 重点是什么？
使用Optional包裹一下，不仅仅是给null值一个可读的名字，更重要的是，会让你强制去思考你所使用的对象是否可能为null，因为你要用T的时候，需要先从Optional中去拆出来。  
当一个函数的返回值可能为null时，这一点显得尤为重要，如果不使用Optional，别人在调用你函数的返回值时，大概率会忘记检查返回值是否非空，而使用Optional包裹返回值时，就强迫调用你函数的人去检查这个返回值是否为null。
