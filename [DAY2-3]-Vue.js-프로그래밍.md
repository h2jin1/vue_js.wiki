# DAY2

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
# DAY3

* 배포판 만들기  
`npm run build`

* webpack
웹팩은 프로젝트의 구조를 분석하고 자바스크립트 모듈을 비롯한 관련 리소스들을 찾은 다음 이를 브라우저에서 이용할 수 있는 번들로 묶고 패킹하는 모듈 번들러(Module bundler)다.  
<https://jusungpark.tistory.com/52>

* Modal Component  
<https://vuejs.org/v2/examples/modal.html>

* 이벤트 효과 : Enter/Leave & List Transitions  
<https://vuejs.org/v2/guide/transitions.html#List-Entering-Leaving-Transitions>

## ECMAScript
[위키피디아-ECMAScript] <https://ko.wikipedia.org/wiki/ECMA%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8>  

[깃헙예제] <https://github.com/vega2k>  

★ ES6 문법 정리 

## Vuex - 상태 관리 라이브러리  
React의 redux 에 비하면 훨씬 쉽다.  

* Flux : 단방향 데이터 흐름  
→ 단방향 데이터 흐름은 데이터 변화를 예측하기 쉽게 만든다.  

1. Store : 상태 변수를 통합 관리하는 저장소  
1. Action : 상태 변수에 대한 변경 요청  
1. Dispatcher : 변경 요청 전달  

* Vuex 개념  
State : 컴포넌트 간에 공유하는 데이터  
View : 화면 template  
Action : 데이터를 변경하는 method  

* Vuex 구조  
컴포넌트 → Actions → Mutations → State(상태)
Mutation - 동기
Action - 비동기

* Vuex 설치  
`npm install --save vuex`


-----------------------------------------------------------------------------

