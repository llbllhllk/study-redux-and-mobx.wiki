## Redux 폴더 구조

- state에 있는 data에 따라서 action과 reducer를 나눈다.

### actions

- action은 action creater 즉 함수이기 때문에 나누기 용이하므로 함수마다 파일을 분리 시킨다.

### reducers

- reducer는 하나의 함수안에 case가 있는 형태이므로 파일 분리가 용이하지 않다.
때문에 redux에서 제공하는 `combineReducers`를 이용해서 여러 함수를 합칠 수 있게 한다.
- type들을 상수화 시킨다.
- 만약 initialState 내부에 객체 형태로 나누었으면 reducer로 분리할 때 state의 범위 만큼 reducer를 작성해야 한다.

```javascript
const initialState = {
  user: {
    isLoggingIn: true,
    data: null
  },
  posts: []
}

// ./reducers/post
const initialState = []

const ADD_POST = 'ADD_POST'

const postReducer = (prevState = initialState, action) => {
  switch(action.type) {
    case 'ADD_POST':
    // posts의 범위가 array에 해당하므로 object를 return하는 것이 아닌 array를 return한다.
      return [...prevState, action.data] 
  }
}

// ./reducers/user
const initialState = { isLoggingIn: false, data: null }

const LOG_IN = 'LOG_IN'
const LOG_OUT = 'LOG_OUT'

const userReducer = (prevState = initialState, action) => {
  switch(action.type) {
    // user의 범위가 object에 해당하기 때문에 object를 return한다.
    case 'LOG_IN':
      return {
        ...prevState,
        data: action.data
      }
    case 'LOG_OUT':
      return {
        ...prevState,
        data: null
      }
  }	
}
```

### store.js

- reducer, action들을 combine하여 rootReducer를 구성한다.

- state들을 정의하는 initialState를 구성한다.

- middleware의 함수들을 정의하고 `applyMiddleware`를 통해 middleware들을 합치고 다른 `compose`를 통해 enhancer를 구성한다.

```javascript
const { createStore, applyMiddleware, compose } = require('redux')
const { combineReducers } = require('redux')
const userReducer = require('./reducers/user')
const postReducer = require('./reducers/post')

const initialState = {
  user: {
    isLoggingIn: true,
    data: null,
  },
  posts: [],
}

const firstMiddleware = store => next => action => {
  console.log('action 로깅', action)
  next(action) // next = dispatch
}

const thunkMiddleware = store => next => action => {
  if (typeof action === 'function') {
    return action(store.dispatch, store.getState)
  }
  next(action)
}

const enhancer = compose(applyMiddleware(firstMiddleware, thunkMiddleware))
const reducer = combineReducers({ user: userReducer, posts: postReducer })
const store = createStore(reducer, initialState, enhancer)

module.exports = store
```