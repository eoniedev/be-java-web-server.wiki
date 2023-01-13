Welcome to the be-java-web-server wiki!
## Socket 통신
### Socket
특정 ip, 포트번호와 결합하는 링크 끝 단

서버, 클라이언트 소켓이 각각 있음

1. 서버 소켓 생성 후 포트 바인딩
2. 클라이언트의 연결 기다림
3. 클라이언트 요청 오면 클라이언트 소켓 만들고 통신 inputStream읽기
4. outputStream으로 데이터 내보내기
5. 끝나면 연결 닫기


### InputStream, OutputStream
byte단위로 읽는 스트림이기때문에 InputStreamReader, OutputStreamReader를 사용해서 상위 레벨로 읽어낼 수 있다. 

- BufferedReader in = new BufferedReader(new InputStreamReader(clientSocket.getInputStream())); 
- BufferedWriter out = new BufferedWriter(new OutputStreamWriter(clientSocket.getOutputStream()));

다음과 같이 활용가능함

### Closeable
try catch 시에 괄호 안에 인스턴스 생성하면 끝날때 자동 해제 시키는 인터페이스