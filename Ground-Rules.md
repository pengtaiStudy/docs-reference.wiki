# Ground Rules
### index
1) semantic commit messages
2) pull request process

---
# Semantic Commit Messages

## Basic Rule

- 커밋 메시지는 알아보기 쉽게 작성 (한/영).
- 다만, Commit Header는 영어로 작성.

## Convention

{commit header}: {commit title} (#{issue number})

## Commit Header

- feat: 신규 기능 구현 : 사용자를 위한 신 기능; 새로운 빌드 관련 기능은 미포함
- fix: 버그나 에러 수정 : 사용자 버그 수정; 빌드 관련 버그 픽스 미포함
- refactor: 리팩토링 : Production Code ( 비즈니스 로직 ?)의 수정사항; 변수의 이름 변경 포함.
- style: 코드 스타일 수정 : formatting, 잊어버린 세미 콜론 등; Production Code의 코드 변경이 없는 경우.
- docs: 문서 작업 : 문서의 변경점
- test: 테스트 코드 : 빠진 테스트의 추가, 테스트의 리팩터링; Production Code의 변경 없음
- chore: 그외 기타 : updating grunt tasks etc; Production Code의 변경 없음

## 커밋 메시지 자주 쓰는 동사

- 추가(Add)
- 수정(Update)
- 삭제(Delete)

## 예시

- refactor: Delete plus function from practice/prac03/index.js (#11)
- style: Add practice/background.js (#13)
- fix: Add meta property to index.html (#22)
- docs: Update README.md (#27)
- feat: Connect weather API (#31)

## 참고 링크

- [gist.github.com](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)
- [seesparkbox.com](https://seesparkbox.com/foundry/semantic_commit_messages)
- [conventionalcommits.org](https://www.conventionalcommits.org/en/v1.0.0/)
- [karma-runner](http://karma-runner.github.io/1.0/dev/git-commit-msg.html)

---

# pull request process



## Basic Rule

- 작업물은 본인 이름의 branch에서 작업한다.
- local -> upstream (aka origin)의 본인 branch로 push 한다.
- master <- 본인 branch 로 pull request를 넣는다.
- assignee 는 자기자신을, reviewer에는 팀원을 추가한다.
- review절차가 완료되면 merge를 본인이 한 후 팀원에게 노티한다.



## Process Example

origin/master v1.0 & local/john, local/jerome, local/grace v1.0 --- pull ---> local/john v1.1 --- push ---> origin/john v1.1 --- pull request ---> origin/master v1.0 --- PR approve & merge ---> origin/master v1.1 --- notify to team-mates & pull ---> local/jerome, local/grace v1.1