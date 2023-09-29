## Middle ware

- dispatch와 reducer사이에 동작하는 것을 Middleware라고 한다.
- 비동기를 위해 보통 `redux-thunk`, `redux-saga`를 사용한다.
- `enhancer`의 의미는 기능 증감, 즉 기존의 redux에서 기능을 덪 붙이기 위한 의미를 담고 있다.
- `compose()`는 middleware의 함수들을 합성해주는 함수이다.<br/>
reducer creator함수를 합성하기 위해 combineReducer를 사용하는 것 처럼 이와 같을 역할을 한다고 생각하면 된다.

```javascript
const { createStore, compose, applyMiddleware } = require('redux')

const enhancer = **compose**(**applyMiddleware**(), devtool)

const store = createStore(reducer, initialState, **enhancer**)

```
<br/>

- middleware는 삼단 고차함수로 구성되어 있으며 기본적으로 dispatch전과 dispatch후의 기능을 수행할 수 있다.

```javascript
const firstMiddleware = store => next => action => {
  // ~ dispatch
  console.log(action)

  next(action) // = dispatch

  // dispatch ~ reducer
  console.log(action)
}
```