# 함수형 인터페이스 (Functional Interface)
> Interface 내부에 Abstract method 한 개만 존재.
- @FunctionalInterface : Java 내부에서 지원하는 annotation 실수로 여러개의 추상 메소드를 생성하는 것을 막아줌.

InterFace
```JAVA
@FunctionalInterface
public interface RunSomething {

    void doIt();
}
```

Class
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


