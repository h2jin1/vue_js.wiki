# Vue.js 프로그래밍  

> DAY 1  _2019/06/24  
[자료] <https://blog.naver.com/vega2k>

## Angular, React, Vue 차이점
1. Angular : TypeScript
	(.ts 확장자) -> 컴파일 필요. tsc 컴파일러
	Angular CLI 로 기본 프로젝트 세팅, 컴포넌트 추가 등의 작업을 해줌.
	React에 비해 세팅을 알아서 해줌.
1. React : EcmaScript6
	(.js 확장자) -> 최신 브라우저는 ES6가 해석 가능하지만 낮은 버전 브라우저는 Babel 로 컴파일 해 줘야 함. ES5 기준으로 컴파일 해줌.
	create-react-app 으로 프로젝트 세팅. 서트 파티 라이브러리를 개발자가 많이 선택해야 함. 
	Aangular에 비해 코어만 세팅되어 있고 나머지는 개발자가 세팅해 줘야 함.
1. Vue : JQuery 사용자를 배려하여 만들어짐.
	ES6 기반, Babel 컴파일러.
	Vue CLI 가 있음.
	Angular와 React의 내용 둘 다 합쳐져서 쉽게 접근 할 수 있음.


## Key Word	
1. Vue directive
1. Vue componen 
1. Vue app
1. Vuex : 상태 관리 
1. Axios : 서버 사이드와 연결 ->node.js
1. Vue Router


* virtual dom
상태관리 : vuex(vue), redux(react)  
기존 jquery 에서 DOM에 직접 접근하는 방식을 권장하지 않음.


## Direction
1. v-text
1. v-html : 동적 태그
1. v-show : boolen 타입
1. v-if
1. v-for
1. v-bind : 생략 가능 -> 콜론만 써도 됨.
1. v-model`  
1. v-on : @로 대체 가능.

- props 를 통해 상위 컴포넌트의 값을 하위 컴포넌트로 전달. 하위 컴포넌트에서는 변수명을 카멜 케이스로 변경해서 씀.
주로 상위 컴포넌트에 상태 변수를 씀.
하위 컴포넌트에서 발생한 이벤트를 상위 상태 변수에 알려줘야 함.


## 프로젝트 생성
`$ npm install -g vue-cli`  
`$ vue init webpack my-project`  
`$ cd my-project`  
`$ npm install`  
`$ npm run dev`  

+ <http://vuejs-templates.github.io/webpack/>

+ [js bin(1day)]<https://jsbin.com/lugovumoce/edit?html,js,output>

-----------------------------------------------------------------------------

> DAY 2 _2019/06/25  

* v-on
하위 컴포넌트에서 이벤트가 발생하면 상위 컴포넌트의 상태 변수가 리스닝 하고 있다가 상태 변수를 변경함.
→ 이것도 좀 불편해서  vuex 가 나옴.

* component 
Tip> sca =>Scaffold 선택하면 자동으로 vue 기본 태그 생성
<template>, <script>, <style> 세 가지를 합쳐서  component 라고 부른다.

* remix
로컬 스토리지, 세션 스토리지
개발자 도구에서 Application 탭에 LocalStorage에 저장됨.

* javascript : slice / splice 차이점  
배열의 원본에 영향을 안주고 자르는 것이 slice, 자른 뒤에 원본에서도 삭제하는 것이 splice

+ [js bin(2day)]<https://jsbin.com/xalaqanove/edit?html,js,console,output>

-----------------------------------------------------------------------------

> DAY 3 _2019/06/26  

* 배포판 만들기  
`npm run build`

* webpack
웹팩은 프로젝트의 구조를 분석하고 자바스크립트 모듈을 비롯한 관련 리소스들을 찾은 다음 이를 브라우저에서 이용할 수 있는 번들로 묶고 패킹하는 모듈 번들러(Module bundler)다.

* Modal Component  
<https://vuejs.org/v2/examples/modal.html>

* 이벤트 효과 : Enter/Leave & List Transitions  
<https://vuejs.org/v2/guide/transitions.html#List-Entering-Leaving-Transitions>

## ECMAScript
[위키피디아-ECMAScript] <https://ko.wikipedia.org/wiki/ECMA%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8>

1. const : 상수
1. let : 변수 var와 같음. scop가 있음.
`const value = 30;`  
`value = 40;`  
Uncaught TypeError: Assignment to constant variable.
`var b = 30;`  
`var b = 40;`  
`let a = 20;`  
`let a = 20;`  
Uncaught SyntaxError: Identifier 'a' has already been declared

1. Hoisting  
const로 지정한 값 변경 불가능 하지만, 객체나 배열의 내부는 변경할 수 있다.  
`const obj = {};`  
`obj.value = 40`  
`console.log(obj);`  
`const arr = [];`  
`arr.push(20);`  
`console.log(arr);`  

1. let keyword : 변수의 scope  
var 는 함수 바깥에서도 쓸 수 있다.
`var sum = 0;`  
`for(var i = 1; i <= 5; i++) {`  
`sum = sum + i;`  
`}`  
`console.log(sum); //15`  
`console.log(i); //6`  