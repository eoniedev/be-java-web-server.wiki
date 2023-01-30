### 포트 번호에 해당하는 프로세스 아이디 확인 및 킬
```
sudo lsof -i :8080  
sudo kill -9 ${PID} 
```

## JVM
JVM은 자바 바이트코드를 실행할 수 있는 환경이자 운영체제와 독립적으로 실행가능하도록 해주는 자바 가상머신이다.

- java bytecode로 컴파일 될 수 있는 다른 언어도 실행 가능

- class loader가 클래스를 runtime data 영역에 로딩함

  → 클래스를 동적으로 로딩
## Loading

### bootstrap class loader
rt.jar에 있는 java.lang을 불러옴, native언어로 작성됨

### extension class loader 
Jdk에 포함되어있긴하지만 기본은 아닌 클래스를 로딩

### application class loader
우리가 만든 class path에 지정된 클래스를 ‘필요할때’ 로딩

## Runtime Data Area

### Method Area

코드, 메소드 정보, constant pool, static 변수 등이 저장됨

### Heap Area

객체가 저장됨

### Stack Srea

스레드 별 각각의 스택을 가지고 있음 

### PC register

멀티 스레드 환경 컨텍스트 스위칭할때 pc값을 저장하기 위해 사용됨