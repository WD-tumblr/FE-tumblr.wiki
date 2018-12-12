## Router

React Router SPA Sing Page Application핵심 라이브러리 중 하나인 React Router를 공부해봅시다 

* [ReactRouter공식사이트_doc](https://reacttraining.com/react-router/web/guides/basic-components)


## 개념공부 

3가지 타입의  Components가 있다. 
1. router Components 
2. route matching Components 
3. navigation components 

####  1. Router Components `<BrowserRouter> and <HashRouter>`

BroswerRouter: server that will handle dynamic requests 
HashRouter: used for static websites 

Both of these will create a specialized history object for you.

그래서 대부분 BrowserRouter를 사용한다 정적인 페이지 말고는 👍 
둘다 Histroy Object를 가지고 있어서 이를 기반으로 뒤로 앞으로 Rerendering도와준다 👍 

#### 2. route matching Components 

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




