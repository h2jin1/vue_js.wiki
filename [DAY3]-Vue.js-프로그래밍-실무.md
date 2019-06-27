## Helper

### 1. mapState  
**computed 속성 vs watch 속성**
* computed : computed 속성 대신 메소드와 같은 함수를 정의할 수도 있습니다.   
차이점은 computed 속성은 종속 대상을 따라 저장(캐싱)된다는 것 입니다. computed 속성은 해당 속성이 종속된 대상이 변경될 때만 함수를 실행합니다.    

* watch : 대부분의 경우 computed 속성이 더 적합하지만 사용자가 만든 감시자가 필요한 경우가 있습니다. 그래서 Vue는 watch 옵션을 통해 데이터 변경에 반응하는 보다 일반적인 방법을 제공합니다. 이는 데이터 변경에 대한 응답으로 비동기식 또는 시간이 많이 소요되는 조작을 수행하려는 경우에 가장 유용합니다.

### 2. mapGetter

### 3. mapMutation

### 4. map Actions

## Vuetify  
UI 컴포넌트  
<https://vuetifyjs.com/ko/>
cf. Angular Material

## Vue native  
하이브리드 웹앱을 만들어주는 프레임 워크. 안드로이드용, ios용으로 다 알아서 만들어 준다.  
<https://vue-native.io/>
cf. React native(React), IONIC(Angular )

## Axios  
Axios는 현재 가장 성공적인 HTTP 클라이언트 라이브러리 중 하나입니다.   
**- Promise based**
<https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Promise>  

* vue-axios  
`npm install --save axios vue-axios`

* Express  
서버로 노드를 띄움  
`npm i`
`node server.js`  

**- cors**  
두 대의 서버 사이의 통신  
CORS는 한 도메인 또는 오리진에서 웹 페이지가 다른 도메인을 가진 리소스에 액세스할 수 있도록 허용하는 보안 메커니즘이다(도메인 간 요청). 

