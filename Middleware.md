## Middleware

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

- middleware는 고차함수로 구성되어 있으며 기본적으로 dispatch전과 dispatch후의 기능을 수행할 수 있다.

```javascript
const firstMiddleware = store => next => action => {
  // ~ dispatch
  console.log(action)

  next(action) // next = dispatch

  // dispatch ~ reducer
  console.log(action)
}
```

<br />

### redux-thunk
- redux에서 비동기 작업을 처리할 때 가장 많이 사용하는 middleware이다.
- action은 기본적으로 동기이므로 객체이고 비동기는 함수이다. <br />
action의 반환 값이 function일 경우 비동기 함수로 인지하고 action에 인자로 dispatch와 getState를 인자로 넘겨준다.
- 인자를 받은 async action creator에서 비동기 작업을 수행하도록 비동기 action을 반환한다.

```javascript
const thunkMiddleware = store => next => action => {
  if (typeof action === 'function') {
    // asynchronous = function
    return action(store.dispatch, store.getState)
  }
  // synchronous
  next(action)
}
```

```javascript
// async action creator
const logIn = data => {
  return (dispatch, getState) => {
    dispatch(logInRequest(data)) // 요청
    try {
      setTimeout(() => { // success
        dispatch(
          logInSuccess({
            userId: 1,
            nickname: 'kangbyeonghyeon',
          })
        )
      }, 2000)
    } catch (error) { // fail
      dispatch(logInFailure(error))
    }
  }
}

const logInRequest = data => {
  return {
    type: 'LOG_IN_REQUEST',
    data,
  }
}

const logInSuccess = data => {
  return {
    type: 'LOG_IN_SUCCESS',
    data,
  }
}

const logInFailure = error => {
  return {
    type: 'LOG_IN_FAILURE',
    error,
  }
}
```

<br />


### redux-devtools-extension

- action history를 통해 타임머신 기능과 디버깅을 간편하게 할 수 있는 extension이다.
- 외부에서 데이터 구조를 들여다 볼 수 있으므로 dev dependency로 설치한다.
    
    `npm i redux-devtools-extension --save-dev`
    
- devtools는 synchronous action만 확인할 수 있다.
- `composeWithDevTools`를 통해 `compose`를 대체한다.
- 안전성을 위해 개발환경과 배포환경을 고려하여 작성한다.

```javascript
const enhancer =
  process.env.NODE_ENV === 'production'**
    ? compose(applyMiddleware(firstMiddleware, thunkMiddleware))
    : composeWithDevTools**(applyMiddleware(firstMiddleware, thunkMiddleware))
```