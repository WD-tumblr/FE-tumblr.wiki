## 리액트 Tumblr 페이지
리액트를 사용하여 Tumblr 포스팅 페이지를 제작하는 프로젝트입니다

### 개발 환경
1. React CRA 2.0 (WEBPACK/BABEL/SPA)
2. 상태관리: Redux
3. 스타일라이브러리: Scss
4. Ajax통신: Axios
5. Jest
6. ESLint/Prettier/Lint-staged/ git-hook
7. 서버: Node
8. 라우팅: React/Router

### 코딩 컨벤션
- [Airbnb 리액트 스타일 가이드](https://github.com/airbnb/javascript/tree/master/react)를 따랐습니다 

### 개발 문서
#### [Backlog](https://docs.google.com/spreadsheets/d/1YXrPJlSz7JL9BFBcoZlFSgFrD3q5qbwGJsUkhtK4NTw/edit)
#### [개발환경 회의록](https://docs.google.com/document/d/1GOWr8RpcgQBiHvtyozAd1qWQXSrOvPNUdEX8WCiUIJ4/edit)
#### [Daily_Scrum](https://docs.google.com/spreadsheets/d/1PgdcMV9q_eTa-w4yh9mjGIJi-bs10fs-aDG9hupXUl0/edit#gid=0) 매일 11:00 공유하고 기록 👍
 


### Git merge 전략 
1. gitFlow를 따르고  dev를 기본개발 브랜치로 놓고 feature/modal
- [commit_prefix](http://karma-runner.github.io/3.0/dev/git-commit-msg.html)를 참고하여 진행하였습니다 
2. Confirm 코드 리뷰 후에 merge합니다 (SPRINT1 Pair로 한 PR 제외)
3. 밤 10시전까지 오늘 작업한 feature를 PR,  
리뷰어는 필요한 리뷰가 있으면 리뷰를 달아주고 다음날 아침에 수정 후 Merge  
(별다른 리뷰 사항이 없으면 바로 리뷰어가 Merge)

