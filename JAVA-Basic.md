# Optional T
Null을 간접적으로 다루기 위함
- NPE 위험..
- Null Check if문 사용으로 소스가 지저분해 지는 것을 방지함.

Null을 래핑하는 느낌?


Optional<T> 생성.

```Java
String str = "Example";
Optional<String> value = Optional.of(str);
Optional<String> value2 = Optional.of("Example");
Optional<String> NullAblevalue = Optional.ofNullable(null);
```

Optional 값 가져오기
```Java
        String str1 = value.get();
        String str2 = value.orElse("");
        String str3 = value.orElseGet(String :: new);
        String str4 = value.orElseThrow(NullPointerException :: new);

        if(nullAbleValue.isPresent()){
            System.out.println(nullAbleValue.get());
        }

        nullAbleValue.ifPresent(System.out :: println);
```

ifPresnet()  -> null이 아닐때만 실행

기본형은 지원함.
OptionalInt
OptionalLong
OptionalDouble
etc...

# Stream 분할
PartitioningBy()

Stream을 2분할
groupingBy

Stream을 N분할