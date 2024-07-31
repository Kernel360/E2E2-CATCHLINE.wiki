## 브랜치 전략

### 1. 원본 Repository의 브랜치

#### 메인 브랜치
- 언제든지 빌드하고 배포하는게 가능해야 합니다. 테스트가 실패하면 안되고, 코드의 커밋에 신중해야 합니다. 
- 고려할 수 있는 요소들
   - 이 브랜치는 제품으로 내보낼 수 있는가?
   - 이 브랜치는 빌드 실패를 허용하는가?
   - 이 브랜치는 테스트 실패를 허용하는가?
   - 이 브랜치는 임시로 운영하는가? 유지하지 않고 수시로 삭제하는가?

- 메인 브랜치에 머지하는 주기: 

https://docs.github.com/en/get-started/using-github/github-flow

<br>

#### 개발 전용 브랜치
- fork한 리포지토리에서 개발 브랜치로 pull request를 날린다.


### 2. local에서 생성할 브랜치
#### 브랜치 이름 전략

- 하이푼(-)을 사용한다.
- 예시) `feature-user-member`

#### 브랜치 생성, pull request 단위

- Entity, Repository 추가시 pr
- Service, Dto 추가시 pr
- Controller 추가시 pr





