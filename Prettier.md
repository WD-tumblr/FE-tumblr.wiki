### [프리티어_공식홈페이지](https://prettier.io/)

`npm i -D prettier`실행 후에 
`npx prettier --write` 기본 설정 변화를 살펴보자 👍 

* [프리티어_설정테스트](https://prettier.io/playground/)

여기서 설정을 몇 가지 해보고 copy.json해서 가지고 오는 방법도 좋은 방법인 듯 하다 👍 

### vsCode Setting 

VsCode 설정파일에서 <br>
<img width="311" alt="2018-12-12 9 04 47" src="https://user-images.githubusercontent.com/25189066/49872130-7ef0f600-fe5b-11e8-88db-faee12f0ca09.png">

prettier.requireConfig": true로 해놓는다면 
Prettierrc를 프로젝트마다 읽어서 그 설정으로 진행이 되기 때문에 이 설정이 Customizing하기 좋지 않나 싶다 👍 

package.json에 script로 추가하고 실행시켜보자 
` "format": "prettier --write 'src/**/*.{js,jsx,json}'"`

### eslint && stylelint 통합 알아보기 !!! 