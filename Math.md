# 内容
* 基本的数学函数被分为几个类，IntMath，LongMath，DoubleMath，BigInteger等，一些和math关联较小的方法可以在如com.google.common.primitives包中找到，如Ints等。
* math包提供了一些统计计算方法如均值，中位数等，
* 线性转换，包括double类型的值的转换如，y=mx+b，米和英尺之间的转换，开尔文和华氏度之间的转换等
# 例子
```
int logFloor = LongMath.log2(n, FLOOR);

int mustNotOverflow = IntMath.checkedMultiply(x, y);

long quotient = LongMath.divide(knownMultipleOfThree, 3, RoundingMode.UNNECESSARY); // fail fast on non-multiple of 3

BigInteger nearestInteger = DoubleMath.roundToBigInteger(d, RoundingMode.HALF_EVEN);

BigInteger sideLength = BigIntegerMath.sqrt(area, CEILING);
```
# 为什么使用这些
* 这些方法对一些异常溢出情况做了详细的测试。
* 方法的效率较高，在一些case上，较Apache Commons MathUtil包较高
* 可读性高
# Integral 类型的Math工具包
* integral类型包括 int long 和bigInteger。对应的Math包下的工具类为IntMath,LongMath,和BigIntegerMath。
## 包含校验的方法
对IntMath和LongMath的一些方法进行校验，当溢出时，会快速失败，而不是默默忽视并返回一个错误的结果。

|IntMath|LongMath|
|---|---|
|IntMath.checkedAdd|LongMath.checkedAdd|
|IntMath.checkedSubtract|LongMath.checkedSubtract|
|IntMath.checkedMultiply|LongMath.checkedMultiply|
|IntMath.checkedPow|LongMath.checkedPow|

```
IntMath.checkedAdd(Integer.MAX_VALUE, Integer.MAX_VALUE); // throws ArithmeticException
```
## Real-valued 方法
IntMath LongMath和bigIntegerMath不仅包含一些处理整数的方法，还有一些将结果取整为整数的方法，方法接收一个枚举类型的RoudingMode，和JDK中的一样，包含一下值：
* DOWN： 向0方向舍入，向绝对值小的方向舍入
* UP： 远离0舍入，向绝对值大的方向舍入。
* FLOOR： 向负无穷方向舍入
* CEILING： 向正无穷方向舍入
* UNNECESSARY： 舍入是必须的，如果没有舍入，抛出ArithmeticException异常。
* HALF_UP：四舍五入。5需要进位
* HALF_DOWN： 最近数字舍入 5是要舍的。
* HALF_EVEN：  银行家舍入，舍入到最近的偶数。
这些函数内部仅使用整数计算，sqrt的构造除外。

|Operation|IntMath|LongMath|BigIntegerMath|
|----|----|----|----|
|除法|divide(int, int, RoundingMode)|divide(long, long, RoundingMode)|divide(BigInteger, BigInteger, RoundingMode)|
|2为底的对数|log2(int, RoundingMode)|log2(long, RoundingMode)|log2(BigInteger, RoundingMode)|
|10为底的对数|log10(int, RoundingMode)|log10(long, RoundingMode)|log10(BigInteger, RoundingMode)|
|平方根|sqrt(int, RoundingMode)|sqrt(long, RoundingMode)|sqrt(BigInteger, RoundingMode)|

```
BigIntegerMath.sqrt(BigInteger.TEN.pow(99), RoundingMode.HALF_EVEN);
   // returns 31622776601683793319988935444327185337195551393252
```
## 额外的一些方法
提供了一些其他有用的方法

|Operation|IntMath|LongMath|BigIntegerMath|
|---|---|---|---|
|最大公约数|gcd(int, int)|gcd(long, long)|In JDK: BigInteger.gcd(BigInteger)|
|取余，非负，-5 mod 3 is 1|mod(int, int)|mod(long, long)|In JDK: BigInteger.mod(BigInteger)|
|指数，可能溢出|pow(int, int)|pow(long, int)|In JDK: BigInteger.pow(int)|
|二次幂检验|isPowerOfTwo(int)|isPowerOfTwo(long)|isPowerOfTwo(BigInteger)|
|阶乘，返回Max_value，如果值溢出的话|factorial(int)|factorial(int)|factorial(int)|
|二项式系数returns MAX_VALUE if too big|binomial(int, int)|binomial(int, int)|binomial(int, int)|

# 浮点型数字方法
* JDK中覆盖了大部分浮点型方法，我们在guava中加了一些有用的方法。

|Method| Description|
|---|----|
|isMathematicalInteger(double)|检验输入是否为整数|
|roundToInt(double, RoundingMode)|对一个浮点型数字进行舍入，舍入到int型，如果不能，则快速失败|
|roundToLong(double, RoundingMode)|舍入到long型，同上|
|roundToBigInteger(double, RoundingMode)|舍入到BigInteger型，同上|
|log2(double, RoundingMode)|取2为底的对数，比Math.log(double)快|


