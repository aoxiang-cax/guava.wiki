# 异常传播
有时候，我们我们捕获到异常，不知道该怎么处理或者不想处理时，往往向上抛出，特别是对于RuntimeException或者Error类型的异常，这种异常我们往往并不想在try catch中处理它。  
guava提供了一些方法来简化异常的传播

```
try {
  someMethodThatCouldThrowAnything();
} catch (IKnowWhatToDoWithThisException e) {
  handle(e);
} catch (Throwable t) {
  Throwables.propagateIfInstanceOf(t, IOException.class);
  Throwables.propagateIfInstanceOf(t, SQLException.class);
  throw Throwables.propagate(t);
}
```
上面三个方法都会抛出异常，Throwables.propagate(t)显式的向编译器表明此方法可能会抛出异常，需要捕获。


| Signature| Explanation|
|---|---|
|RuntimeException propagate(Throwable)|将RuntimeException或者Error向上传播，或者将其包裹成RuntimeException|
|void propagateIfInstanceOf(Throwable, Class<X extends Exception>) throws X|如果Throwable是X类型的Exception，则抛出|
|void propagateIfPossible(Throwable)|如果参数是RuntimeException或者Error则向上抛出|
|void propagateIfPossible(Throwable, Class<X extends Throwable>) throws X|如果参数是RuntimeException或者Error或者X时，向上抛出|

## Throwables.propagate的使用
### 模拟java7多次捕获，重新抛出

