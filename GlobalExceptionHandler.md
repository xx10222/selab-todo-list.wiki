## GlobalExceptionHandler
Controller를 작성할 때 예외 상황을 고려하며 처리하는 작업이 늘어남에 따라, Spring MVC에서는 `@ExceptionHandler`와 `@ControllerAdvice`를 이용하여 처리하고 ResponseEntity를 이용하여 예외 메시지를 구성한다


### @ExceptionHandler
- `@Controller`와 `@RestController`가 적용된 Bean 내에서 발생하는 예외를 잡아서 하나의 메서드에서 처리해주는 기능을 한다
- Controller가 호출하는 Service에서 발생한 예외도 잡아낸다


### @ControllerAdvice
  