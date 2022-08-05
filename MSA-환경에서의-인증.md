# MSA

## Netflix 와 MSA
* 2007년 심각한 데이터베이스 손상으로 서비스 장애를 겪은 넷플릭스는 신뢰성 높고 수평확장이 가능한 클라우드 시스템으로 이전할 필요성을 느꼈다.
* 단순한 플랫폼 이전이 아닌 고가용성, 유연한 스케일링, 빠르고 쉬운 배포를 위해 MSA 를 선택했다.
* 노하우와 문제해결 방법을 공유하기 위해 MSA 전환기술을 오픈소스를 공개했다.
* 넷플릭스 OSS (Open Source Software) 는 많은 사람들에게 좋은 선택지가 되었다.

![amazon_and_netflix](https://jennifersoft.com/en/wp-content/uploads/sites/3/2022/04/image02.png)

## Monolithic

![monolithic](https://techblog.woowahan.com/wp-content/uploads/2022/03/Untitled.png)
* DB 장애 시 모든 서비스 이용 불가.

## Monolithic And Micro Service
![monolithic_and_micro](https://velog.velcdn.com/images/syleemk/post/35f748b5-4b42-4606-a7af-0d980b8ba084/image.png)
* 몇 가지 서비스가 독립함으로 써 한 가지 서비스에 장애 발생 시 어느정도 대처가능

## Micro Service
![micro_service](https://techblog.woowahan.com/wp-content/uploads/2022/03/Untitled-4.png)
* 복잡해짐

# JWT

## JWT 란?

* JWT 는 JSON Web Token 의 약자로 클라이언트와 서버 사이에서 통신 시 인증과인가를 담당하는 문자열이다.
*  JSON 데이터 구조를 사용하는 서명 표준이다. ([RFC7515](https://datatracker.ietf.org/doc/html/rfc7515))
*  URL에대해 안전한 문자열로 구성되어 있기 때문에 HTTP 어디든 위치할 수 있다.

![image](https://user-images.githubusercontent.com/38150034/183003713-71f8c836-7eaa-466b-9bc2-bc149f8d122d.png)

## JWT 구조
![image.png](https://user-images.githubusercontent.com/38150034/182404898-a349407f-ee52-49a3-ab1a-bd0bb755841f.png)

## JWT Header
* JWT 를 검증하는데 필요한 정보를 가진 JSON 객체이다.
* alg: 서명 시 사용하는 알고리즘
* kid: 서명 시 사용하는 키를 식별하는 값
* 해당 JSON 을 BASE64 URL-Safe 로 인코딩한다.

## JWT Payload
* JWT 의 내용 (body).
* 속성들은 Claim 이라고 한다.
* 클라이언트의 정보, 발급일시, 만료일시 등이 포함되어있다.
* 해당 JSON 을 BASE64 URL-Safe 로 인코딩한다.

## JWT Signature
* **Header** 와 **Payload** 를 합쳐 서명한 값이다.
* 서명은 헤더의 **alg** 속성에 정의된 알고리즘과 비밀키를 이용하여 생성하고 BASE64 를 이용하여 인코딩한다.

## Algorithm - BASE64 URL
* 프로그램 마다 문자표현 방식이 다를 수 있다. 따라서 안전하게 BASE64 란 문자열을 사용하여 인코딩하여 통신한다.

## Algorithm - HS256
* HMAC (Hash-based Message Authentication Code) SHA-256
* 대칭키 암호화 기법
* 하나의 키만 있기 때문에 관리가 쉽다.

## Algorithm - RS256
* RSA SHA-256
* 비대칭 키 암호화 기법
* 공개키 / 비밀키를 사용한다.
* 서버에서 비밀키를 이용하여 서명 뒤 공개키로 JWT 이용자가 검증.

## Refresh Token
* Access Token(JWT)를 통한 인증 방식의 문제는 만일 제 3자에게 탈취당할 경우 보안에 취약하다는 점이다.
* 유효기간이 짧을 경우, 사용자가 자주 로그인 해야 한다는 불편함이 있음. 
* 유효기간이 짧음에도 긴 로그인을 유지하는 방법이 Refresh Token.
* JWT와 똑같지만, JWT 보다 유효기간이 길어 사용자가 알지 못하도록 Refresh Token을 이용해 JWT 갱신.


# 프로젝트 구조
![image](https://user-images.githubusercontent.com/38150034/183003762-c53eeff3-1207-4ceb-b1ef-fb3500f3d0fc.png)


## 역할

### Client
* 사용자가 보는 화면. 서버에 정보를 요청함.
### Gateway
* 사용자가 요청한 정보에 따라 경로 설정
### Auth
* 클라이언트에게 JWT 발급 및 갱신
### Shop 
* 쇼핑몰 서버

## 많이 고민한 부분
* 무엇을 고민했나
![image](https://user-images.githubusercontent.com/38150034/183003786-79fd3a05-7dab-4efc-b5b0-a42e8eb2c4d8.png)
* 처음 Gateway 에서 JWT를 파싱하여 만료된 토큰에 대해 갱신을 요청했다.
* 하지만 Gateway 의 역할을 벗어난 것 같아 이 기능을 삭제했다.
* Gateway는 간단한 검증과 라우팅만.

## 가장 많이 고민한 부분
* 무엇을 더 고민했나
![image](https://user-images.githubusercontent.com/38150034/183003812-1f3679c4-6dec-4c26-a89b-e3c0efc3fe74.png)
* JWT 가 만료되었다면 갱신은 어떻게?
* JWT 토큰 관리는 어떻게?

* -> AOP, Interceptor, Redis 를 이용하여 해결

# ON7 의 인증 로직
## UsernamePasswordAuthenticationFilter (로그인)
### 로그인 시도
```java
@Override
public Authentication attemptAuthentication(HttpServletRequest request,
                                            HttpServletResponse response)
    throws AuthenticationException {
    try {
        log.info("start login");

        LoginRequest loginRequest =
            mapper.readValue(request.getInputStream(), LoginRequest.class);

        UsernamePasswordAuthenticationToken token =
            new UsernamePasswordAuthenticationToken(loginRequest.getEmail(),
                loginRequest.getPassword());

        return getAuthenticationManager().authenticate(token);

    } catch (IOException e) {
        log.error("잘못된 로그인 요청");
        throw new InvalidLoginRequestException("잘못된 로그인 요청입니다");
    }
}
```

### 성공
```java
@Override
protected void successfulAuthentication(HttpServletRequest request,
                                        HttpServletResponse response,
                                        FilterChain chain, Authentication authResult)
    throws IOException, ServletException {

    TokenResponse tokenResponse = tokenUtils.saveRefreshToken(redisTemplate, authResult);

    response.addHeader(HttpHeaders.AUTHORIZATION, TokenUtils.BEARER + tokenResponse.getJwt());
    response.addHeader(TokenUtils.JWT_EXPIRE, tokenResponse.getExpiredDate().toString());
}
```

### 실패
```java
@Override
protected void unsuccessfulAuthentication(HttpServletRequest request,
                                          HttpServletResponse response,
                                          AuthenticationException failed)
    throws IOException, ServletException {

    log.error("로그인 실패", failed);
    getFailureHandler().onAuthenticationFailure(request, response, failed);
}
```

## SecurityConfig
```java
http.addFilter(getJwtAuthenticationFilter());
```

## 로그아웃
```java
public void logout(final String token) {
    String uuid = tokenUtils.getUuidFromToken(token);

    redisTemplate.opsForHash().delete(uuid, TokenUtils.REFRESH_TOKEN);

    long tokenExpireTime = tokenUtils.getExpireDate(token) - System.currentTimeMillis();
    redisTemplate.opsForValue().set(token, true, tokenExpireTime, TimeUnit.MILLISECONDS);
}
```
1. 유효한 JWT 의 Refresh Token 을 Redis 에서 삭제한다.
2. 유효한 JWT  를 Redis 에 블랙리스트로 등록하여 Gateway 에서 요청마다 체크한다.
    ```java
    if (Objects.nonNull(redisTemplate.opsForValue().get(jwt))) {
        log.info("로그아웃된 사용자");
        return chain.filter(exchange);
    }
    ```

 # 인증에서의 AOP
 
 ## JWT 는 디코딩이 필요하다
 ```java
 // Auth Server
 
 @GetMapping("/a")
 public ResponseEntity<?> methodA(HttpServeltRequest request) {
    String jwt = request.getHeader(HttpHeaders.AUTHORIZATION);
    if (Objects.isNull) {
        ...
    }
    ...
}

 @GetMapping("/b")
 public ResponseEntity<?> methodB(HttpServeltRequest request) {
    String jwt = request.getHeader(HttpHeaders.AUTHORIZATION);
    if (Objects.isNull) {
        ...
    }
    ...
}
 ```
 
* Http Header 에 있나 없나 확인 && JWT 도 파싱이 필요하다.
* 매 요청마다 검증을 해야함
* 중복을 없애기 위해 필요한 기술이 AOP (Aspect Orient Programing)

## AOP 적용 후 Controller
  ```java
 @GetMapping("/a")
 public ResponseEntity<?> methodA(@Token String token) {
    service.somethingA(token);
    ...
}

 @GetMapping("/b")
 public ResponseEntity<?> methodB(@Token String token) {
    service.somethingB(token);
    ...
}
 ```
 
 * JWT 검증은 AOP 로 분리, `@Token` 이 붙은 파라미터를 `Controller` 에서 요청 시 전달.

## Client Server
1.  ON7 클라이언트 서버에는 JWT 와 JWT의 만료날짜를 함께 Redis 에 보관하고 있다. 로그인 시 저장한 Refresh Token 을 이용하기 위해 AOP 를 이용해 만료된 JWT 를 Auth Server 로 전송하여 JWT 를 갱신했다.
```java
@Before("within(com.nhnacademy.marketgg.client.repository.impl.*)"
        + " && !@target(com.nhnacademy.marketgg.client.annotation.NoAuth)")
public void tokenRefresh() {
    log.info("Jwt Aspect");

    ...

}
```

## Client Server
2. 사용자 정보가 필요할 때 매번 요청 로직을 작성하기보다 컨트롤러에서 요청하여 손쉽게 주입받는다.
```java
@GetMapping("/some/info")
public ModelAndView some(MemberInfo memberInfo) {
    ...
}
```

![image](https://user-images.githubusercontent.com/38150034/183003837-74805fb3-559b-4061-bb59-c213772dff99.png)
> 변경 전 / 변경 후

## Shop Server
1. Shop Server 에서 Controller 의 메소드 레벨에 `@RoleCheck` 어노테이션을 통해 권한을 관리할 수 있다.
* Default 값은 로그인 여부를 체크한다.
* `@RoleCheck(accessLevel = Role.ROLE_ADMIN)`
* `@RoleCheck(accessLevel = Role.ROLE_USER)` 
* 세부 권한을 체크할 수 있다.
* 현재는 `USER` 권한과 `Login` 권한이 같다. 
```java
@RoleCheck
@GetMapping("/authorization")
public ResponseEntity<?> forLoginUserMethod(...) {
    ...
}

@RoleCheck(accessLevel = Role.Role_ADMIN)
@GetMapping("/admin")
public ResponseEntity<?> forAdminMethod(...) {
    ...
}

@RoleCheck(accessLevel = Role.Role_USER)
@GetMapping("/user")
public ResponseEntity<?> forUserMethod(...) {
    ...
}
```

## Shop Server
2. 인증서버의 사용자 정보를 `Controller` 클래스에서 받을 수 있다.
```java
@Around("execution(* com.nhnacademy.marketgg.server.controller.*.*(.., com.nhnacademy.marketgg.server.dto.AuthInfo, ..))")
public Object authInject(ProceedingJoinPoint pjp) throws Throwable { 
    ...
}

@GetMapping("/member")
public ResponseEntity<?> findMemberInfo(AuthInfo authInfo) {
    ...
}
```

3. 현재 로그인한 Shop Server 의 사용자 정보가 필요하다면 주입받을 수 있다.
```java
@Around("execution(* com.nhnacademy.marketgg.server.controller.*.*(.., com.nhnacademy.marketgg.server.dto.MemberInfo, ..))")
public Object getMemberInfo(ProceedingJoinPoint pjp) throws Throwable {
    ...
}

@GetMapping("/who-am-i")
public ResponseEntity<?> myData(MemberInfo member) {
    ...
}
```

## Shop Server
4. 그래도 내가 직접 조작해보고 싶다.
Gateway 에서 처리한 Http Header 를 파싱하면 된다.
아래 코드는 Gateway Filter 이다.
```java
@Override
public GatewayFilter apply(Config config) {

    return (exchange, chain) -> {
        HttpHeaders headers = exchange.getRequest().getHeaders();

        if (!headers.containsKey(HttpHeaders.AUTHORIZATION)) {
            return chain.filter(exchange);
        }

        String authorizationHeader
            = Objects.requireNonNull(headers.get(HttpHeaders.AUTHORIZATION)).get(0);

        String jwt = authorizationHeader.substring(HEADER_BEARER);

        if (Objects.nonNull(redisTemplate.opsForValue().get(jwt))) {
            log.info("로그아웃된 사용자");
            return chain.filter(exchange);
        }

        Optional<String> token
            = Optional.ofNullable(JwtUtils.parseToken(jwt, key));

        if (token.isEmpty()) {
            return chain.filter(exchange);
        }

        log.info("JWT = {}", jwt);

        exchange.getRequest()
                .mutate()
                .header("AUTH-ID", JwtUtils.getUuid(jwt, key))
                .header("WWW-Authenticate", JwtUtils.getRoles(jwt, key))
                .build();

        return chain.filter(exchange);
    };
}
```

마지막 부분을 보면 `AUTH-ID`, `WWW-Authenticate` 라는 헤더에 각각 UUID, 사용자의 권한을 입력했다.
AUTH-ID 는 커스텀 헤더이고, `WWW-Authenticate` 는 [RFC 7235](https://datatracker.ietf.org/doc/html/rfc7235#section-4.1) 표준 Http Header 이다.
잘 활용했으면 좋겠다.

## Client Server 의 중복 (Interceptor)
* Shop Server 에 인증이 필요한 요청을 보낼 때는 **JWT** 를 함께 보내야 한다. 하지만 매 요청마다 Header 를 생성하여 `RestTemplate` 에 추가하여 요청을 보내는 것은 매우 번거롭다. 
* 위 설명에서는 중복 제거에는 `AOP` 가 좋다고 했지만 현재 상황은 Method 시작, 끝이 아닌 Method 중간에서 `RestTemplate` 을 이용하여 요청을 보내기에 `AOP` 를 사용하기 적절하지 않다.
* 그래서 찾은 것이 `RestTemplate Interceptor`
```java
public class JwtRefreshInterceptor implements ClientHttpRequestInterceptor {

    private final RedisTemplate<String, JwtInfo> redisTemplate;

    @Override
    public ClientHttpResponse intercept(HttpRequest httpRequest, byte[] body,
                                        ClientHttpRequestExecution execution) throws IOException {

        /* 토큰을 찾아서 Http Header 에 추가한다. */

    }

}
```
`RestTemplate` 에 해당 `Interceptor` 를 등록해 놓으면, `RestTemplate` 을 이용한 요청마다 이 `Interceptor` 를 지나쳐간다. 이 때 **JWT** 를 Http Header 에 넣어서 요청을 진행하면 중복 코드를 방지할 수 있다.

# 참고 자료
* [[우아콘2020] 배달의민족 마이크로서비스 여행기](https://youtu.be/BnS6343GTkY)
    * [[우아콘2020] 배달의민족 마이크로서비스 여행기 정리](https://velog.io/@syleemk/배민-마이크로-서비스-여행기-정리)
* [넷플릭스로 알아보는 MSA](https://www.samsungsds.com/kr/insights/msa_and_netflix.html)
* [Velog1](https://velog.io/@tlatldms/Spring-boot-Spring-security-Jwt-1-fvk5hlol8u)
* [JWT를 소개합니다.](https://meetup.toast.com/posts/239)
* [Base64 왜 사용하는 걸까요?](https://okky.kr/article/276104)
* [JWT algorithm: HS256, RS256](https://medium.com/jongho-developer/jwt-algorithm-hs256-rs256-1ab9f833c486)
* [스프링부트 시큐리티 & JWT 강의](https://www.inflearn.com/course/스프링부트-시큐리티)
* [jwt.io](jwt.io)