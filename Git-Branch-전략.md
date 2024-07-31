## 브랜치 전략


### 원본 Repository의 브랜치

- - -

#### 1. 메인 브랜치
- 언제든지 빌드하고 배포하는게 가능해야 합니다. 테스트가 실패하면 안되고, 코드의 커밋에 신중해야 합니다. 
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


2. 메인 리포지토리에 푸쉬
3. 팀원들이 각각 이를 Fork
    1. main 브랜치만 Fork 체크박스 해제
4. Fork한 개인 리포지토리를 clone하여 사용. 이때 개발 중인 branch로 git checkout
5. 본인이 작업할 브랜치를 생성
    1. naming: feat_comment_entity
        1. 하이푼(-)은 불가능
6. 본인이 작업할 브랜치로 git checkout
    1. fork한 리포에서 작업 중인 branch가 main이 아니라 develop이라면, 먼저 develop으로 checkout해야 한다.
    2. 이후, 작업할 브랜치로 checkout해야 한다. 만약 main 브랜치에서 작업할 브랜치로 checkout한다면 main 브랜치에 있는 내용으로 만들어진다.
7. Intellij에서 열 때 build.gradle 파일을 open
8. 작업 내용을 git add, git commit 한다.
9. 다른 사람의 pull request가 있는 경우, 이를 pull하여 fetch→merge를 거친다.
    1. merge 충돌 발생 시 
    
    [[git pull 충돌 해결 방법](https://www.notion.so/git-pull-1e80bfe646db44a1b7d4344dc1baa762?pvs=21)](https://www.notion.so/git-pull-1e80bfe646db44a1b7d4344dc1baa762?pvs=21)
    
10. 실행이 되는지까지 완료하고나서, push한다.
11. github를 통해 들어가서 pull request 한다. 이때 branch 설정에 유의하자.

⭐pull request 날릴 때 브랜치 제대로 제대로 꼭 꼭 확인하고 날리기

- 방법은 있다. close pull request → branch 삭제
- 이렇게 하면 local repository에 있는 내가 작업 중이던 branch가 삭제 되는데, 당황하지 말고 commit → push 다시 하면 생긴다.
- 다시 push해서 pull request 날린다.
- merge한다.





