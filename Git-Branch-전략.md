## 브랜치 전략


### 원본 Repository의 브랜치

- - -

#### 1. 메인 브랜치
- 언제든지 빌드하고 배포하는게 가능해야 한다. 테스트가 실패하면 안되고, 코드의 커밋에 신중해야 한다. 
- 고려할 수 있는 요소들
   - 이 브랜치는 제품으로 내보낼 수 있는가?
   - 이 브랜치는 빌드 실패를 허용하는가?
   - 이 브랜치는 테스트 실패를 허용하는가?
   - 이 브랜치는 임시로 운영하는가? 유지하지 않고 수시로 삭제하는가?

- 메인 브랜치에 머지하는 주기: 

https://docs.github.com/en/get-started/using-github/github-flow

<br>


#### 2. 개발 전용 브랜치
- fork한 리포지토리의 local 브랜치에서 개발 브랜치로 pull request를 날린다.


<br>

### local에서 생성할 브랜치

- - -

#### 1. 브랜치 이름 전략

- 하이푼(-)을 사용한다.
- 예시) `feature-member-entity`

#### 2. 브랜치 생성, pull request 단위

- Entity, Repository 추가시 pr `feature-member-entity`
- Service, Dto 추가시 pr `feature-member-service`
- Controller 추가시 pr `feature-member-controller`


<br>

## Git 사용법

### 초기 세팅

- - -

1. 원본 Repository의 develop 브랜치를 개발에 사용한다.
2. 팀원들이 각각 이를 Fork
    - main 브랜치만 Fork 체크박스 해제
3. Fork한 개인 리포지토리에서 `git clone` 
4. `git status`로 현재 브랜치 확인해보기
    - 처음에는 아마 `main` 브랜치일 것이다.
5. main 브랜치에는 개발 중인 코드가 없으니, develop 브랜치로 체크아웃한다.
6. 본인이 작업할 브랜치를 생성하고 checkout한다.
    - naming : `feat-comment-entity`
    - `main`에서 checkout ❌  `develop`에서 checkout ⭕ 
    - 예시) `git checkout -b feat-comment-entity`
7. Intellij에서 열 때 build.gradle 파일을 open


- - -

### pull request 하는 방법

1. local에서 작업한 내용을 git add, git commit 한다.
2. sync fork
    - 해당 작업을 통해 개인 리포지토리의 모든 브랜치(develop 포함)가 최신 상태로 변경된다.
    - 다만, local에 있는 develop 브랜치까지 자동으로 최신 상태로 변경되지는 않는다.
3. pull
    - 개발 중인 `feature-member-entity` 브랜치에서 수행
    - `git pull origin develop`
        - 개인 리포지토리의 `develop` 브랜치에서 로컬의 현재 작업 중인 브랜치(`feature-member-entity`)로 pull해온다.
    - merge vs rebase
        - merge 방법을 정해줘야 함. 
        - `git pull --rebase origin develop`

4. fetch + merge   
    - https://www.atlassian.com/git/tutorials/merging-vs-rebasing
    - 개발 중인 `feature-member-entity` 브랜치에서 수행
    - `git fetch origin develop`
        - 개인 리포지토리에 있는 최신 변경본이 local에 가져와진다.
        - 단, merge 전까지는 코드가 덮어씌워지지는 않는다.
    - `git merge origin/develop`
        - local에 반영된다.

5. 만약 충돌이 발생하면 충돌을 해결한다
    - 층돌이 발생한 파일을 수정한다.
    - 이후 git add, commit하면 이전에 pull 했던게 자동으로 들어온다.

6. 실행이 되는지까지 확인하고나서, push한다. 이때는, 개인 리포지토리의 원하는 브랜치로 push한다.
    - 예) `git push origin feature-member-entity`
    - 🌟 뒤에 내 브랜치명을 적어야 한다.
    - ❌ `develop` 쓰는게 아님

7. 개인 리포지토리에서 원본 리포지토리의 `develop` 브랜치로 pull request 날린다. 이때 default가 `main`으로 되어 있는데, ⭐ 반드시 `develop` 브랜치로 변경한다!

8. ⭐ 다른 팀원이 merge한다.

- - -

### pull request 취소하는 방법(merge 이전)

1. close pull request → branch 삭제
    - 이렇게 하면 local repository에 있는 내가 작업 중이던 branch가 삭제 된다.
2. local에서 다시 commit → push
3. pull request
4. merge


- - -

### pull 받고 새로운 기능 구현 시작할 때

1. 현재 브랜치인 `feature-member-entity`가 최신 상태라고 가정하자
2. `develop` 브랜치로 checkout한다.
3. `develop` 브랜치에 `feature-member-entity`를 merge한다.
    - `git merge feature-member-entity`
4. 두 브랜치가 같아진다.
5. 새로운 브랜치로 갈아탄다.
    - `git checkout -b feature-member-service`
