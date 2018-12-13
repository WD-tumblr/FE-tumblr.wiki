## 1. Jest & Enzyme 

1.1 Jest acts as a test runner, assertion library, and mocking library.<br>
snapshot Test도 제공 말 그대로 snapshot찍어서 이전 snapshot이랑 비교하는 테스트 <br>
1.2 Enzyme rendering a component (or multiple components), finding elements, and interacting with elements.<br>

Enzyme은 따로 설치해야 한다. 

* [jest](https://jestjs.io/)
* [enzyme](https://airbnb.io/enzyme/docs/api/)

### 특징 
둘다 리액트 앱에 특화되어 있음 Jest는 Js도 되지만 Enzyme은 React만 됨 <br>
Jest로 Components Test하려면 Snapshot <br>
Enzyme 은 React 용 테스트를 도와주는 부가적인 애여서 다른 Jest같은 Test Runner랑 결합하여야 합니다 Ex) Mocha, chai...<br>


### Setup 

`npm install --save-dev enzyme enzyme-adapter-react-16 enzyme-to-json`

package.json에 추가된다.<br>
```
"jest": {
  "snapshotSerializers": ["enzyme-to-json/serializer"]
}
```
고로 여기서 expect(toJson(rawRenderedComponent)).toMatchSnapshot();<br>
toJSON없이 .toMatchSnapshot()을 바로 써줄 수 있다 <br>

기본 Sanpshot 비교보다 좋고 snapshotSerializers를 사용해서 최소화 하고 코드 중복을 막을 수 있다. <br>
serializer가 없다면 enzyme-to-json의 Json메소드를 사용하여 개별적으로 Jest snapshot matcher에 전달해야 한다<br>
src/setupTest.js 파일을 이렇게 만들어 준다. <br>
```js
import { configure } from 'enzyme';
import Adapter from 'enzyme-adapter-react-16';


configure({ adapter: new Adapter() });


```
Cra는 pakcage.json에 setup파일 명시하지 않아도 알아서 찾아준다 <br>
"setupFiles": ["./src/setupTests.js"],<br>

### test파일
이런 파일들을 찾는다 👍 
```js
__test
.test 
.spec
```

### 본격 컴포넌트 Test Mont, Shallow, Render 

```js
import { mount, shallow, render } from ‘enzyme';
```

#### 1.Mounting

* Full Dom Rendering 자식까지 렌더되는지 Test한다. 
* DomApi와 React LifeCycle과 적용할 때 적절한 Test방법이다. 
* 실제 Dom에 붙이는 작업을 테스트하므로 테스트가 끝나고 unmount()메소드를 호출해야 상호 영향을 주지 않는다  
* props접근 가능  하위요소랑 root모두 

#### 2. Shallow 

* 자식 없이 순수 그 Components만 Rendering Test 할 때 쓰임 :D 
* 렌더링 테스트의 unit Test 비용도 가장 쌈 
* Enzyme 3 라이프사이클 메소드 접근 가능 
* root 구성요서에서 전달된 props에 접근할 수 없다. defaultProps사용 못함 
* 자식 Props는 접근 가능하다 

#### 3. Renderer 

1. 정적 HTML에 접근할 때 자식을 포함한 
2. 라이프사이클 메소드에는 접근 불가 
3. mount보다는 더 비용이 덜드나 기능이 적다.

### Reference 
* [미디엄글](https://medium.com/codeclan/testing-react-with-jest-and-enzyme-20505fec4675)
* [미디엄글2](https://codeburst.io/testing-react-events-with-jest-and-enzyme-ii-46fbe4b8b589)