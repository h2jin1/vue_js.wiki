### 배포  
배포한 파일을 node 서버의 public 폴더에 가져다 놓는다.  
'npm run build'
dist 안의 css, js, favicon.ico, index.html 을 public 폴더로 옮기면 끝.  

### 모듈화  
App의 규모가 커져서 1개의 store로는 관리하기 힘들 때 modules 속성 사용  

## vue-router  
웹페이지 갂의 이동 방법을 말합니다. Routing은 현대 웹 앱 형태 중 하나인 싱글 페이지. 애플리케이션(SPA, Single Page Application)에서 주로 사용한다.  

**프로젝트 생성**  
`vue create vue-router-app`  
`cd vue-router-app`  
`npm install --save vue-router`  
`vue add router`  


### 라우터 링크 스타일  
* router-link-active: 경로 앞부붂만 일치해서 추가되는 클래스  
* router-link-exact-active: 모든 경로가 일치해야만 추가되는 클래스    

### 데이터 가져오기
서버로 부터 데이터를 가져오는 기능 즉, Data Fetching 이라고 부르는데 각 화면별로 라우팅이 일어나는 시점에 데이터를 불러와야 한다. 

