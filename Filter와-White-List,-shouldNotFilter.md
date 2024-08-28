## 필터 → /restaurants는 통과, /restaurants/{restaurant-id}/waitings[reservation]은 통과하면 안될 때

### 1. 화이트 리스트 설정에서 /restaurants는 제외

```java
private static final List<String> WHITELIST_URLS = Arrays.asList(
	"/login",
	"/logout",
	"/signup",
	"/static",
	"/css",
	"/js",
	"/owner"
);
```

### 2. 인증이 필요한 /restaurants 하위 경로를 블랙 리스트에 추가

```java
private static final List<String> BLACKLIST_URLS = Arrays.asList(
	"/reviews/create",
	"/scraps",
	"/waiting",
	"/reservation"
);
```

### 3. shouldNotFilter에서는 white list를 처리

```java
@Override
protected boolean shouldNotFilter(HttpServletRequest request) throws ServletException {
	String requestURI = request.getRequestURI();
	return WHITELIST_URLS.stream().anyMatch(requestURI::startsWith);
}
```

### 4. doFilterInternal 내부에서 /restaurants로 시작하면서 블랙 리스트에 해당되지 않는 URI는 필터 통과

```java

if (requestURI.startsWith("/restaurants") && !isBlacklisted(requestURI)) {
		chain.doFilter(request, response);
		return;
}
```

## OncePerRequestFilter의 **shouldNotFilter**

BasicAuthenticationFilter는 OncePerRequestFilter를 상속받는다. OncePerRequestFilter는 아래와 같은 메서드를 재정의하여 사용할 수 있다. 

```java
*protected boolean* shouldNotFilter(*HttpServletRequest* request) *throws* ServletException {    
			*return false*;
}
```

아래와 같은 화이트리스트가 있다고 가정하자.

```java
private static final List<String> WHITELIST_URLS = Arrays.asList(
            "/owner/login",
            "/owner/signup",
            "/templates",
            "/static",
            "/css",
            "/js"
);
```

기존에는 아래와 같은 메서드를 만들어 WHITELIST_URLS로 시작하는 경로는 모두 필터를 통과시켰다. 

```java
private boolean isWhitelisted(String requestURI) {
		return WHITELIST_URLS.stream().anyMatch(url ->  requestURI.startsWith(url));
}
```

doFilterInternal 메서드 안에는 아래와 같이 isWhitelisted를 동작시켜 검증하는 코드가 존재했다. 

```java
if (isWhitelisted(requestURI)) {
		chain.doFilter(request, response);
		return;
}
```

shouldNotFilter 메서드는 `true`를 반환할 경우 필터가 적용되지 않으며, `false`를 반환할 경우 필터가 적용된다. 

```java
@Override
protected boolean shouldNotFilter(HttpServletRequest request) throws ServletException {
		String requestURI = request.getRequestURI();
    return WHITELIST_URLS.stream().anyMatch(requestURI::startsWith);
}
```