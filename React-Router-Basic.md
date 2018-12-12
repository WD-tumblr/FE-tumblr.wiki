## Router

React Router SPA Sing Page Application핵심 라이브러리 중 하나인 React Router를 공부해봅시다 

* [ReactRouter공식사이트_doc](https://reacttraining.com/react-router/web/guides/basic-components)


## 개념공부 

3가지 타입의  Components가 있다. 
<br>
### 1. router Components 
### 2. route matching Components 
### 3. navigation components 

<br>
####  1. Router Components `<BrowserRouter> and <HashRouter>`

BroswerRouter: server that will handle dynamic requests 
HashRouter: used for static websites 

Both of these will create a specialized history object for you.

대부분 BrowserRouter를 사용한다 정적인 페이지 말고는 👍 
둘다 Histroy Object를 가지고 있고 이를 기반으로 뒤로 앞으로 Rerendering도와준다 👍 

<br>

#### 2. route matching Components 

<br>

1. Route 
path에 match되면 render하는 컴포넌트이다 👍 
```js

<Route exact path="/" component={Home}/>  // renders <Home/>
<Route strict path="/contact/" component={Contact}/>  // renders null
<Route  path="/about" render={()=><div>About</div>}/>
<Route component={Always}/>  // renders <Always/>


```

*참고 
path
exact path  '/' 이거랑 정확히 일치할 때  exact를 안 하고 /about를 하게 되면 
/ /about 모두 포함하여 두가지 Elements가 Render된다 

strict path /about/ 뒤에 /것 까지 체크해서 엄격 검사 👍 

render로 jsx template를 render 해줄 수도 있다 😀
<br>


2. Switch 
말 그대로 가지고 있는 RouteGroup을 Switching해주는 Component이다 👍 

```js
<Switch>
  <Route  component={Home} />
  <Route  component={About} />
  <Route path="/contact" component={Contact} />
  {/* when none of the above match, <NoMatch> will be rendered */}
  <Route component={NoMatch} />
</Switch>

```


#### 3. Navigation Components 

* Link 
* NavLink : Page 이동에 특화된?

링크처럼 `<a href=`${path}`>`처럼  링크는 to Attribute로 path matching한다 😀
```js
const Links = () => (
  // eslint-disable-next-line no-unused-expressions
  <nav className="links">
    <NavLink to="/">DashBoard</NavLink>
    <NavLink to="/explore">Explore</NavLink>
    <NavLink to="/InBox">InBox</NavLink>
  </nav>
);

```

### 설치 

`npm install --save react-router-dom`


### 기본 사용 

RootElment인 App에 BrowserRouter를 씌워서 SPA 예제를 만들어 보았습니다 👍 

```js
import { BrowserRouter as Router, Route, Switch, NavLink } from 'react-router-dom';
//BrowserRouter as Router   BrowserRouter를 Router로 Naming 
const Links = () => (
 
  <nav className="links">
    <NavLink to="/">DashBoard</NavLink>
    <NavLink to="/explore">Explore</NavLink>
    <NavLink to="/InBox">InBox</NavLink>
  </nav>
);

const App = () => (
  <Router>
    <div>
      <Links />
      <Switch>
        <Route exact path="/" component={DashBoard} />
        <Route path="/explore" component={Explore} />
        <Route path="/inBox" component={InBox} />
      </Switch>
    </div>
  </Router>
);

```
React 개발 도구로 살펴보면 

Routes에는 Props에는 
* components 
* computedMatch
* location
* path
State
match object : {
isExact (boolean)
params 
path 
url 
}
* Context = router ->{history, route}

개발자도구로 한 번 살펴보시면 ReactRouter를 이해하기 더 용이하실 겁니다 👍 

<img width="605" alt="2018-12-13 1 20 00" src="https://user-images.githubusercontent.com/25189066/49883101-50801480-fe75-11e8-878b-78296f45cd72.png">
<img width="215" alt="2018-12-13 1 20 10" src="https://user-images.githubusercontent.com/25189066/49883097-4e1dba80-fe75-11e8-97ab-ca380819f835.png">



