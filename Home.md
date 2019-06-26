> Vue.js 프로그래밍 실무
_2019 / 06 /24 ~ 2019 / 06 /28_
-----------------------------------------------------------------------------
### DAY 1
[자료](https://blog.naver.com/vega2k)

- Angular : TypeScript
	(.ts 확장자) -> 컴파일 필요. tsc 컴파일러
	Angular CLI 로 기본 프로젝트 세팅, 컴포넌트 추가 등의 작업을 해줌.
	React에 비해 세팅을 알아서 해줌.
- React : EcmaScript6
	(.js 확장자) -> 최신 브라우저는 ES6가 해석 가능하지만 낮은 버전 브라우저는 Babel 로 컴파일 해 줘야 함. ES5 기준으로 컴파일 해줌.
	create-react-app 으로 프로젝트 세팅. 서트 파티 라이브러리를 개발자가 많이 선택해야 함. 
	Aangular에 비해 코어만 세팅되어 있고 나머지는 개발자가 세팅해 줘야 함.
- Vue : JQuery 사용자를 배려하여 만들어짐.
	ES6 기반, Babel 컴파일러.
	Vue CLI 가 있음.
	Angular와 React의 내용 둘 다 합쳐져서 쉽게 접근 할 수 있음.

*** Key Word**	
- Vue directive
- Vue component
- Vue app
- Vuex : 상태 관리 
- Axios : 서버 사이드와 연결 ->node.js
- Vue Router

*** virtual dom**
상태관리 : vuex(vue), redux(react)

- 기존 jquery 에서 DOM에 직접 접근하는 방식을 권장하지 않음.

*** Direction**
* v-text
* v-html : 동적 태그
* v-show : boolen 타입
* v-if
* v-for
* v-bind : 생략 가능 -> 콜론만 써도 됨.
* v-model
* v-on : @로 대체 가능.

- props 를 통해 상위 컴포넌트의 값을 하위 컴포넌트로 전달. 하위 컴포넌트에서는 변수명을 카멜 케이스로 변경해서 씀.
주로 상위 컴포넌트에 상태 변수를 씀.
하위 컴포넌트에서 발생한 이벤트를 상위 상태 변수에 알려줘야 함.

** 프로젝트 생성 **
`$ npm install -g vue-cli
$ vue init webpack my-project
$ cd my-project
$ npm install
$ npm run dev`
+ http://vuejs-templates.github.io/webpack/

+ [js bin(1day)](https://jsbin.com/lugovumoce/edit?html,js,output)

-----------------------------------------------------------------------------

### DAY 2

