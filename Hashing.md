# Overview
Java内置的hash算法局限于32位hash码，而且hash算法和数据耦合，无法轻易替换hash算法，hash算法的实现质量也较差。因为他们往往依赖于其他类的质量较差的hash算法实现，包括jdk中的类。
Object.hashcode的实现较快，但容易产生hash冲突。这种hashcode策略在hashTable中很适合使用，因为即使产生hash冲突，还有二次散列函数可以重新进行散列。但是对于hashTable之外但其他用途，这种hash策略是不足的，因此有了com.google.common.hash这个类。

# Organization
一个使用的例子
```
HashFunction hf = Hashing.md5();
HashCode hc = hf.newHasher()
       .putLong(id)
       .putString(name, Charsets.UTF_8)
       .putObject(person, personFunnel)
       .hash();
```
### HashFunction
* HashFunction是一个无状态的函数，作用是将任意输入转换为一定数目的比特，秉承的原则是，相同的输入必然有着相同的输出，不同的输入尽可能有相同的输出
### Hasher
* 从HashFunction中可以得到一个有状态的Hasher，Hasher提供一个流式的添加数据进行hash的方法，返回值为最终hash值，Hasher可以接受任何基本输入，byte类型数组，byte类型数组的切片，character类型序列，一定格式编码的character类型序列，或者任何有Funnel提供的Object。
Hasher实现了PrimitiveSink接口，可以接受原始值产生的流式对象。

### Funnel
* Funnel描述怎么将一个对象分解成原始类型值，如：
```
class Person {
  final int id;
  final String firstName;
  final String lastName;
  final int birthYear;
}
```
Funnel定义为
```
Funnel<Person> personFunnel = new Funnel<Person>() {
  @Override
  public void funnel(Person person, PrimitiveSink into) {
    into
        .putInt(person.id)
        .putString(person.firstName, Charsets.UTF_8)
        .putString(person.lastName, Charsets.UTF_8)
        .putInt(birthYear);
  }
};
```
注意：putString("abc", Charsets.UTF_8).putString("def", Charsets.UTF_8)和 putString("ab", Charsets.UTF_8).putString("cdef", Charsets.UTF_8)是等价的，因为他们最终产生的byte序列是一样的，这可能会导致意外的哈希冲突。添加某种分隔符有助于消除意外的哈希冲突

### hashCode
给定Hasher的输入之后，便可以调用其hash()方法来得到其hash值，HashCode支持相等测试（比较两个对象是否相等时，先比较hashCode，hashCode不同则一定不相等，hashCode相同则需要进一步比较）HashCode还有asInt(),asLong(),asBytes()方法，另外，writeBytesTo(array, offset, maxLength)将hashcode的maxLength字节的值写入array中。

## 布隆过滤器
布隆过滤器是一个本文提供的hash方法的实现例子，而不能简单的用Object.hashCode()方法实现。布隆过滤器是一个概率数据结构，可以用来测试一个对象是不是一定不在此布隆过滤器中，或者可能存在于过滤器中。
hash库提供了一个内置的布隆过滤器的实现，你只需要定义一个Funnel来将对象转换为基本类型。可以通过create(Funnel funnel, int expectedInsertions, double falsePositiveProbability)方法来得到一个布隆过滤器，或者直接使用默认的falsePositiveProbability 3%。布隆过滤器提供来boolean mightContain(T) and void put(T)两种方法。

```
BloomFilter<Person> friends = BloomFilter.create(personFunnel, 500, 0.01);
for (Person friend : friendsList) {
  friends.put(friend);
}
// much later
if (friends.mightContain(dude)) {
  // the probability that dude reached this place if he isn't a friend is 1%
  // we might, for example, start asynchronously loading things for dude while we do a more expensive exact check
}
```
* 往往用于get某个信息消耗较大，为了尽可能的减少消耗，我们在可能存在的时候再去get。

## Hashing
Hashing包提供了一些hash函数的实现方法和HashCode上的一些方法

### Hash函数实现方法
* md5()
* murmur3_128()
* murmur3_32()
* sha1()
* sha256()
* sha512()
* goodFastHash(int bits)

### HashCode的一些方法
|Method|Description|
|---|---|
|HashCode combineOrdered(Iterable<HashCode>)|按照给定的顺序将HashCode拼接|
|HashCode combineUnordered(Iterable<HashCode>)|将HashCode无序的拼接|
|int consistentHash(HashCode, int buckets)|为HashCode分配一个一致的bucket，这样随着bucket数量的增加，重新映射的需要就最小化了|
