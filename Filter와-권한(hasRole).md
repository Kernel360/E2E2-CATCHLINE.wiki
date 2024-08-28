## requestMatchers(”/members/**”).hasRole(”USER”)를 빼도 필터가 동작하는 이유

Security Config의 `.requestMatchers`(”`/members/**`”).**`hasRole`**(”`USER`”)는 필터와는 다소 다르게 동작한다. 

필터는 기본적으로 **`모든 요청`**에 대하여 동작한다.

그렇기 때문에 security config에 `.requestMatchers`(”`/members/**`”).**`hasRole`**(”`USER`”)를 **`.permitAll()`**로 바꾸면 AuthenticationFilter가 돌지 않는다는 것은 잘못된 생각이다.

```bash
.requestMatchers("/css/**", "/js/**", "/images/**", "/static/**", "/signup", "/login", "/restaurants/**", "/owner/**").permitAll()
```

Security Config에 위와 같이 적어주더라도 AuthenticationFilter는 위의 모든 url에서의 요청에서 작동한다.

그렇다면, Spring Security의 **`hasRole`**은 언제 어떻게 작동하는 것일까?

기본적으로 필터를 통과하지 못한 요청들은 권한 검사에 도달하지 못할 것이다. 

`MemberJwtAuthorizationFilter` 의 경우 JWT Token이 `null`일 경우 에러 메시지와 함께 로그인 페이지로 리다이렉트 시킨다. 

따라서 Spring Security가 권한을 검사하기 전에 이미 필터가 해당 요청을 처리한다.

**`hasRole`**은 `MemberJwtAuthorizationFilter`필터가 정상적으로 처리된 후, 작동한다.

Spring Security는 요청된 `URL`과 매핑된 권한 설정을 확인한다. 이때, 필터에서 `SecurityContext`에 저장된 인증 정보를 바탕으로 권한 검사가 이루어진다.

따라서 **`hasRole`** 은 필터를 정상적으로 거쳐 로그인을 완료한 사용자들의 권한을 확인하는 용도로 사용된다. 지금은 OWNER, MEMBER로 구분이 되어 있어 사용이 적절하지 않은 것 같다. 

**`hasRole`** 을 사용한다면 일반 사용자들의 등급을 SILVER, GOLD, PLATINUM 과 같이 나누는 용도로 사용될 수 있다.

> **필터가 먼저 동작**하여 **인증 정보**를 설정한 후, 해당 정보에 기반해 **권한 검사**가 이루어집니다.
>