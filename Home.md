# Chapter 14. 람다와 스트림 - 1. 람다식(Lambda expression)

## 1.1 람다식이란?

- **람다식은 간단히 말해서 메소드를 하나의 식(expression) 으로 표현한 것**이다.
- 람다식은 함수를 간략하면서도 명확한 식으로 표현할 수 있게 해준다.
- 메소드를 람다식으로 표현하면 메소드의 이름과 반환값이 없어지므로 람다식을 익명 함수라고도 한다.

```java
int[] arr = new int[5];
Arrays.setAll(arr, (i) -> (int)(Math.random()*5)+1);
```

위 코드에서 사용된 람다식을 메소드로 표현하면 다음과 같다.

```java
int method() {
    return (int) (Math.random() * 5) + 1;
}
```

모든 메소드는 객체를 생성해야만 호출할 수 있었으나 람다식은 오직 람다식 자체만으로도 이 메소드의 역할을 대신할 수 있다. 게다가 람다식은 메소드의 매개변수로 전달하는 것이 가능하고 메소드의 결과로 반환할 수도 있다. 람다식으로 인해 메소드를 변수처럼 다루는 것이 가능해진 것이다.

<br>

## 1.2 람다식 작성하기

람다식은 익명 함수답게 메소드에서 이름과 반환타입을 제거하고 매개변수 선언부와 몸통 사이에 '→' 를 추가한다.

```java
// 메소드
반환타입 메소드이름(매개변수 선언) {
    문장들
}

// 람다식
(매개변수 선언) -> {
    문장들
}
```

예를 들어 두 값 중에서 큰 값을 반환하는 메소드 max를 람다식으로 변환하면 다음과 같다.

```java
// 메소드
int max(int a, int b) {
    return a > b ? a : b;
}

// 람다식
(int a, int b) -> {
    return a > b ? a : b;
}
```

반환 값이 있는 메소드의 경우 return문 대신 '식(expression)' 으로 대신 할 수 있다. 식의 연산 결과가 자동적으로 반환값이 된다. 이 때는 문장(statement)이 아닌 식이므로 끝에 세미콜론을 붙이지 않는다.

```java
(int a, int b) -> a > b ? a : b

// 중괄호, return, 세미콜론 제거
(int a, int b) -> a > b ? a : b
```

람다식에 선언된 매개변수의 타입은 추론이 가능한 경우 생략할 수 있다. 람다식에 반환 타입이 없는 이유도 항상 추론이 가능하기 때문이다. 두 매개변수 중 어느 하나의 타입만 생략하는 것은 허용되지 않으니 주의해야 한다.

```java
(int a, int b) -> a > b ? a : b

// 타입 추론이 가능하게 변경
(a, b) -> a > b ? a : b
```

매개변수가 하나뿐인 경우에는 괄호('()')를 생략할 수 있다. 단, 매개변수의 타입이 있으면 괄호를 생략할 수 없다.

```java
(a) -> a * a
(int a) -> a * a

// 괄호 생략
a -> a * a        // OK
int a -> a * a    // ERROR
```

괄호('{}') 안의 문장이 하나일 때는 괄호를 생략할 수 있다. 이 때 문장의 끝에 세미콜론을 붙이지 않아야 한다.

```java
(String name, int i) -> {
    System.out.println(name + "=" + i)~~;~~
}

// 괄호, 세미콜론 제거
(String name, int i) -> 
    System.out.println(name + "=" + i)
```

그러나 괄호('{}') 안의 문장이 return문일 경우 괄호를 생략할 수 없다.

```java
(int a, int b) -> { return a > b ? a : b; }  // OK
(int a, int b) -> return a > b ? a : b       // ERROR
```

<br>

### 예제 - 메소드를 람다식으로 변환해보자.

```java
// Case 1
int max(int a, int b) {
    return a > b ? a : b;
}

// Case 1 - 람다식으로 변환
(int a, int b) -> { return a > b ? a : b }
(int a, int b) -> a > b ? a : b
(a, b) -> a > b ? a : b

// Case 2
void printVar(String name, int i) {
    System.out.println(name + "=" + i);
}

// Case 2 - 람다식으로 변환
(String name, int i) -> { System.out.println(name + "=" + i); }
(name, i) -> { System.out.println(name + "=" + i) }
(name, i) -> System.out.println(name + "=" + i)

// Case 3
int square(int x ) {
    return x * x;
}

// Case 3 - 람다식으로 변환
(int x) -> x * x;
(x) -> x * x
x -> x * x

// Case 4
int roll() {
    return (int) (Math.random() * 6);
}

// Case 4 - 람다식으로 변환
() -> { return (int) (Math.random() * 6); }
() -> (int) (Math.random() * 6)

// Case 5.
int sumArr(int[] arr) {
    int sum = 0;
    for (int i : arr)
        sum += i;
    return sum;
}

// Case 5 - 람다식으로 변환
(int[] arr) -> {
    int sum = 0;
    for (int i : arr)
        sum += i;
    return sum;
}
```

<br>

## 참고 자료
- 자바의 정석 3판