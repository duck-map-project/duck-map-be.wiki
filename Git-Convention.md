# 목차
[1. Git](https://github.com/duck-map-project/duck-map-be/wiki/_new#1-git) <br>
- [1.1. Rules](https://github.com/duck-map-project/duck-map-be/wiki/_new#11-rules) <br>
  - [1.1.1. Git Flow](https://github.com/duck-map-project/duck-map-be/wiki/_new#111-git-flow) <br>
  - [1.1.2. Etc.](https://github.com/duck-map-project/duck-map-be/wiki/_new#112-etc) <br>
- [1.2. Branch](https://github.com/duck-map-project/duck-map-be/wiki/_new#12-branch) <br>
  - [1.2.1. Branch Naming Rule](https://github.com/duck-map-project/duck-map-be/wiki/_new#121-branch-naming-rule) <br>
- [1.3. Issue](https://github.com/duck-map-project/duck-map-be/wiki/_new#13-issue) <br>
- [1.4. Commit](https://github.com/duck-map-project/duck-map-be/wiki/_new#14-commit) <br>
  - [1.4.1. Commit Message Convention](https://github.com/duck-map-project/duck-map-be/wiki/_new#141-commit-message-convention) <br>
  - [1.4.2. 예시](https://github.com/duck-map-project/duck-map-be/wiki/_new#142-%EC%98%88%EC%8B%9C) <br>
- [1.5. Pull Request](https://github.com/duck-map-project/duck-map-be/wiki/_new#15-pull-request) <br>
- [1.6. Code Review](https://github.com/duck-map-project/duck-map-be/wiki/_new#16-code-review) <br>
- [1.7. Label](https://github.com/duck-map-project/duck-map-be/wiki/_new#17-label) <br>
- [1.8. Project](https://github.com/duck-map-project/duck-map-be/wiki/_new#18-project) <br>
- [1.9. WIKI](https://github.com/duck-map-project/duck-map-be/wiki/_new#19-wiki) <br>

# 1. Git

## 1.1. Rules

### 1.1.1. Git Flow

Git Flow 전략을 변형하여 이용한다. 작업 시작 시 선행되어야 할 작업은 아래와 같다.
```
1. Issue 생성
2. duck-map-be-Issue번호로 branch를 생성한다.
 > IntelliJ를 이용하면 편리한 생성이 가능하다.
3. Add - Commit - Push - Pull Request 의 과정을 거친다.
4. Pull Request가 작성 후 작성자 이외의 다른 팀원이 Code Review를 한다.
5. Code Review가 완료되면 Pull Request 작성자가 해당 Issue가 속한 feature branch로 merge 한다.
 > ex) feature/repository-member, feature/service-member
6. 해당 feature branch에서 모든 작업이 완료되었다면 main branch로 merge 한다.
7. merge 완료한 branch는 삭제한다.
```

### 1.1.2. Etc.

협업 시 준수해야 할 규칙은 다음과 같다.
```
1. 자신이 담당한 부분 이외에 다른 팀원이 담당한 부분을 수정할 때에는 Discord를 통해 변경 사항을 전달한다.
2. 본인의 Pull Request는 본인이 Merge한다.
3. 빠른 협업 속도를 위해 Pull Request가 올라온 이후 빠른 시간 내에 Code Review를 수행한다.
4. Code Review가 늦어진다면 Comment로 팀원을 태그하거나 Discord를 통해 알려준다.
5. Commit, Push, Merge, Pull Request 등 모든 작업은 앱이 정상적으로 실행되는 지 확인 후 수행한다.
```


## 1.2. Branch

Branch의 Naming Rule은 1.2.1을 따른다. Branch는 가능한 한 작업단위, 기능단위로 생성하며 이는 Issue를 기반으로 한다. 단, 같은 범위의 기능이라면 같은 브랜치를 사용한다. 예를 들면, 회원가입 기능 구현 시 아이디 중복 체크, 비밀번호 확인 등은 회원가입 하나로 구분한다.

### 1.2.1. Branch Naming Rule

Branch를 생성하기 전 Issue를 먼저 작성한다. Issue 작성 후 생성되는 번호로 Branch의 이름을 결정한다. duck-map-be-<Issue_Number>의 양식을 따른다.


## 1.3. Issue

작업 시작 전 Issue 생성이 선행되어야 한다. Issue는 작업 단위, 기능 단위로 생성하며 생성 후 표시되는 Issue Number를 참조하여 Branch Name과 Commit Message를 작성한다.

Issue 제목에는 기능의 대표적인 설명을 적고, 내용에는 설명, To-do 및 ETC를 작성한다. (Custom Template 사용)

이슈 생성 시 Github 오른편의 Assignee, Label 를 적용한다. Assignee는 해당 이슈의 담당자, Label에는 enhancement, bug, suggestion 등의 Label을 추가한다. suggestion Label을 추가하는 경우 제안할 내용과 Assignee에 담당자 외의 팀원도 추가한다. 제안을 받아들이는 경우 Label을 변경하고 Assignee는 해당 이슈의 담당자만 남겨 놓는다.


## 1.4. Commit

Commit Message Convention은 1.4.1.을 따른다.

### 1.4.1. Commit Message Convention
```
<타입> : <제목> 형식으로 작성하며 제목은 최대 50글자 정도로만 입력
제목을 아랫줄에 작성, 제목 끝에 마침표 금지, 무엇을 했는지 명확하게 작성
본문(추가 설명)을 아랫줄에 작성

#Feat: 새로운 기능을 추가할 경우
#Fix: 버그를 고친 경우
#DesignCSS: 등 사용자 UI 디자인 변경
#!BREAKING: CHANGE|커다란 API 변경의 경우
#!HOTFIX: 급하게 치명적인 버그를 고쳐야하는 경우
#Style: 코드 포맷 변경, 세미콜론 누락, 코드 수정이 없는 경우
#Refactor: 프로덕션 코드 리팩토링
#Comment: 필요한 주석 추가 및 변경
#Docs: 문서를 수정한 경우
#Test: 테스트 추가, 테스트 리팩토링(프로덕션 코드 변경 X)
#Chore: 빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X)
#Rename: 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
#Remove: 파일을 삭제하는 작업만 수행한 경우
```

### 1.4.2. 예시

```
//이슈 345번, 회원 가입시 닉네임 중복 체크 로직을 추가함
Feat: #345 - 회원 가입시 닉네임 중복 체크 로직을 추가

//이슈번호 없이 급하게 버그를 고쳐야함, 잘못 작성된 url 수정
!HOTFIX: 잘못 작성된 url을 ~~~로 수정
```

## 1.5. Pull Request

- feature, main으로 merge할 때에는 Pull Request와 다른 팀원의 Code Review가 필요하다. 
- Pull Request의 내용에는 변경된 사항에 대한 설명이 작성되어야 한다. (Custom Template 사용)


## 1.6. Code Review

Merge를 위해 Pull Request에 대한 팀원들의 Code Review를 수행한다. Code Review는 변경 사항에 대해 궁금한 점, 코드 가독성(변수명, 함수명 등)에 대한 조언 등을 작성한다. Code Review는 존댓말로 하며, 일방적인 시비나 비난은 금지한다. Pull Request 작성자는 Code Review에 대해 성실히 답변한다.


