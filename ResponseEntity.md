## ResponseEntity란?
Spring Framework에서 제공하는 클래스 중 HttpEntity 클래스가 존재한다
이는 HTTP Request 또는 Response에 해당하는 HttpHeader와 HttpBody를 포함하는 클래스이다

```java
public class HttpEntity<T> {

	private final HttpHeaders headers;

	@Nullable
	private final T body;
}
```

```java
public class RequestEntity<T> extends HttpEntity<T>

public class ResponseEntity<T> extends HttpEntity<T>
```

HttpEntity 클래스를 상속받아 구현한 클래스가 RequestEntity, ResponseEntity 클래스이다
ResponseEntity는 사용자의 HttpRequest에 대한 응답 데이터를 포함하는 클래스이다
따라서 HttpStatus, HttpHeaders, HttpBody를 포함한다

ResponseEntity의 생성자를 보면 this()를 통해서 매개변수가 3개인 생성자를 호출해 결국엔 아래 보이는 매개변수가 3개인 생성자로 가게 된다

```java
public ResponseEntity(HttpStatus status) {
	this(null, null, status);
}
```

```java
public ResponseEntity(@Nullable T body, HttpStatus status) {
	this(body, null, status);
}
```









***
참고)
https://devlog-wjdrbs96.tistory.com/182