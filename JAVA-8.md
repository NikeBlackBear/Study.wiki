# 01. 함수형 인터페이스 (Functional Interface)
**Interface 내부에 Abstract method 한 개만 존재.**
- @FunctionalInterface : Java 내부에서 지원하는 annotation 실수로 여러개의 추상 메소드를 생성하는 것을 막아줌.
- anonymous class 와 함께 사용하기 편함.
- 함수형 프로그래밍에 응용.

>InterFace
```JAVA
@FunctionalInterface
public interface RunSomething {

    void doIt();
}
```

>Main Class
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
>**[java.lang.funcation](https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html) 패키지**
>** 자바에서 미리 정의해둔 자주 사용할만한 함수 인터페이스**
>
>- Function<T, R> 
>  - apply()
>  - compose  : A.compose(B) => B의 결과를 A의 입력 값으로 사용
>  - andThen  : A.andThen(B) => A의 결과를 B의 입력 값으로 사용
>- BiFunction<T, U, R> : (T,U)-> R
>  - apply()
>- Consumer<T> : (T)
>  - apccept()
>  - andThen
>- Supplier<T> : () -> T
>  - get()
>- Predicate<T> : (T) -> True/False
>  - test()
>  - And
>  - Or
>  - Negate
>- UnaryOperator<T> : InputType 과 OutType이 같을 경우 === Function
>- BinaryOperator<T> : 세가지의 Type이 모두 같을 경우 === BiFunction



