

## 템플릿 메소드 패턴

- 어떤 작업을 처리하는 일부분을 서브 클래스로 캡슐화해 전체 일을 수행하는 구조는 바꾸지 않으면서 특정 단계에서 수행하는 내역을 바꾸는 패턴 
<img src="https://user-images.githubusercontent.com/59179386/212206807-429af8e7-98d2-4980-9389-7e7590673ef4.png" width="600" height="400" />

***


- 밑처럼 추상 메소드를 정의하고 서브 클래스에서 재정의하여 사용한다고함
```java
public abstract class AbstractClass {
    
    protected abstract void hook1();
    
    protected abstract void hook2();
    
    public void templateMethod() {
        hook1();
        hook2();
    }
    
} 

```




## assertThat 활용
### contains
배열일때 해당 값을 포함하는지 확인

***

### isEqualTo
기대값과 일치하는지 확인
하지만 객체를 비교하는 경우 참조주소값을 비교

***

### assertThatThrownBy
예외가 발생하는 케이스를 테스트
- 파라미터: 익셉션이 발생하는 메서드를 람다식으로 입력

- isInstanceOf: 예상되는 익셉션을 .class 형태로 입력
- hasMessageContaining: 익셉션 메시지에 입력되는 문자열이 포함되는지 확인
```java
public void charAt_범위_밖() throws Exception {
    // given
    String input = "abc";

    // when, then
    assertThatThrownBy(() -> input.charAt(input.length()))
            .isInstanceOf(StringIndexOutOfBoundsException.class)
            .hasMessageContaining("String index out of range")
            .hasMessageContaining(String.valueOf(input.length()));
}
```

***

### isTrue
결과값이 true인지 확인함

***

### isSameAs
두 객체의 주소값을 비교하여 일치여부 확인함

