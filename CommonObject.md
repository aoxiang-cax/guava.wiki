# 通用的对象方法

## equals
* 当一个对象的字段可能为null时，实现对象的equal方法可能会非常麻烦，因为你需要单独对null进行判断和处理，使用Object.equal方法你不在需要考虑怎么去处理null。

```
Objects.equal("a", "a"); // returns true
Objects.equal(null, "a"); // returns false
Objects.equal("a", null); // returns false
Objects.equal(null, null); // returns true
```
jdk7中的Objects类提供类类似的方法Objects.equals()

## hashcode()
不要在手写实现hash了，guava的Objects.hashCode(Object...)使得计算hash值更加简单，Objects.hashCode(field1, field2, ..., fieldn)可以创建一个顺序敏感的hash值。  
jdk中的Objects类提供了类似的方法，Objects.hash()

## toString()
一个好的toString()方法的实现在debug中是很关键的，但实现起来很麻烦，使用MoreObjects.toStringHelper()可以简单但实现一个toString方法。

```
// Returns "ClassName{x=1}"
   MoreObjects.toStringHelper(this)
       .add("x", 1)
       .toString();

   // Returns "MyObject{x=1}"
   MoreObjects.toStringHelper("MyObject")
       .add("x", 1)
       .toString();
```

## compare/compareTo
在实现比较器但时候，实现comparator或者Comparable往往把代码变得很复杂，一个典型的例子如下：

```
class Person implements Comparable<Person> {
  private String lastName;
  private String firstName;
  private int zipCode;

  public int compareTo(Person other) {
    int cmp = lastName.compareTo(other.lastName);
    if (cmp != 0) {
      return cmp;
    }
    cmp = firstName.compareTo(other.firstName);
    if (cmp != 0) {
      return cmp;
    }
    return Integer.compare(zipCode, other.zipCode);
  }
}
```
Guava中提供了ComparisonChain来使得比较器的实现变得简洁。ComparisonChain的比较是lazy的:当遇到不想等的两个字段时，后面的不会继续比较下去。

```
 public int compareTo(Foo that) {
     return ComparisonChain.start()
         .compare(this.aString, that.aString)
         .compare(this.anInt, that.anInt)
         .compare(this.anEnum, that.anEnum, Ordering.natural().nullsLast())
         .result();
   }
```
这种流式的编程风格更可读，另外一些比较的工具类可以在Ordering这个类中得到