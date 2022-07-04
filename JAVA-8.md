# 01. 함수형 인터페이스 (Functional Interface)
>**Interface 내부에 Abstract method 한 개만 존재.**
- @FunctionalInterface : Java 내부에서 지원하는 annotation 실수로 여러개의 추상 메소드를 생성하는 것을 막아줌.
- anonymous class 와 함께 사용하기 편함.
- 함수형 프로그래밍에 응용.

**InterFace**
```JAVA
@FunctionalInterface
public interface RunSomething {

    void doIt();
}
```

**Main Class**
```JAVA
public class Main {
    public static void main(String[] args) {
        // 익명 내부 클래스 anonymous inner class
        RunSomething runSomething1 = new RunSomething() {
            @Override
            public void doIt() {
                System.out.println("runSomething1 Start");
            }
        };
        runSomething1.doIt();

        RunSomething runSomething2 = () -> System.out.println("runSomething2 Start");
        runSomething2.doIt();
    }
}
```

# 02. JAVA에서 제공하는 함수형 인터페이스
>**[java.lang.funcation](https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html) 패키지    
>자바에서 미리 정의해둔 자주 사용할만한 함수 인터페이스**

- Function<T, R> 
  - apply()
  - compose  : A.compose(B) => B의 결과를 A의 입력 값으로 사용
  - andThen  : A.andThen(B) => A의 결과를 B의 입력 값으로 사용
- BiFunction<T, U, R> : (T,U)-> R
  - apply()
- Consumer<T> : (T)
  - apccept()
  - andThen
- Supplier<T> : () -> T
  - get()
- Predicate<T> : (T) -> True/False
  - test()
  - And
  - Or
  - Negate
- UnaryOperator<T> : InputType 과 OutType이 같을 경우 === Function
- BinaryOperator<T> : 세 가지의 Type이 모두 같을 경우 === BiFunction

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("------------Function------------");
        Function<Integer,Integer> plus10_2  = i-> i+10;
        System.out.println(plus10_2.apply(1));
        Function<Integer,Integer> multiply2 = i-> i*2;
        System.out.println(multiply2.apply(10));

        Function<Integer, Integer> multiply2AndPlus10 = plus10_2.compose(multiply2);
        System.out.println(multiply2AndPlus10.apply(10));

        Function<Integer, Integer> plus10AndMutiply = plus10_2.andThen(multiply2);
        System.out.println(plus10AndMutiply.apply(10));


        System.out.println("------------BiFunction------------");
        BiFunction<Integer,Integer,Integer> sum = (i,j) -> i+j;
        System.out.println(sum.apply(10,20));

        System.out.println("------------Consumer------------");
        Consumer<Integer> print = (i)-> System.out.println(i);
        print.accept(10);

        System.out.println("------------Supplier------------");
        Supplier<Integer> get10 = ()-> 10;
        System.out.println(get10.get());

        System.out.println("------------Predicate------------");
        Predicate<Integer> isOdd = (i)-> i%2 == 1;
        System.out.println(isOdd.test(10));
        System.out.println(isOdd.test(9));

        System.out.println("------------UnaryOperator------------");
        Function<Integer,Integer> plus10_f  = i-> i+10;
        System.out.println(plus10_f.apply(10));
        UnaryOperator<Integer> plus10_u  = i-> i+10;
        System.out.println(plus10_u.apply(10));

        System.out.println("------------BinaryOperator------------");
        BiFunction<Integer,Integer,Integer> sum_bf = (i,j) -> i+j;
        System.out.println(sum_bf.apply(10,20));
        BinaryOperator<Integer> sum_bn =  (i,j) -> i+j;
        System.out.println(sum_bn.apply(10,20));
    }
}
```
```
------------Function------------
11
20
30
40
------------BiFunction------------
30
------------Consumer------------
10
------------Supplier------------
10
------------Predicate------------
false
true
------------UnaryOperator------------
20
20
------------BinaryOperator------------
30
30
```

