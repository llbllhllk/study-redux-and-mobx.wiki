### immer

- redux는 새로운 state를 생성하기 위해선 불변성을 지켜야한다. 때문에 객체에 접근하려면 spread 연산자를 써야한다.
그러나 deep한 객체일 경우 너무 많은 spread 연산자로 인해 코드의 가독성이 매우 떨어지는 현상이 발생한다.
- `npm i immer`
- immer의 `produce()`를 가져오고 reudcer는 produce함수를 반환하도록 한다.
이후 prevState와 callback함수의 draft(shallow copy)를 인자로 받는다.

```javascript
const { produce } = require('immer')

const initialState = { isLoggingIn: false, data: null }

const LOG_IN_REQUEST = 'LOG_IN_REQUEST'
const LOG_IN_SUCCESS = 'LOG_IN_SUCCESS'
const LOG_IN_FAILURE = 'LOG_IN_FAILURE'
const LOG_OUT = 'LOG_OUT'
const ADD_POST = 'ADD_POST'

const userReducer = (prevState = initialState, action) => {
  return produce(prevState, draft => {
    switch (action.type) {
      case LOG_IN_REQUEST:
        draft.data = null
        draft.isLoggingIn = true
        break
      case LOG_IN_SUCCESS:
        draft.isLoggingIn = false
        draft.data = action.data
        break
      case LOG_IN_FAILURE:
        draft.isLoggingIn = false
        draft.data = null
        break
      case LOG_OUT:
        draft.data = null
        break
      default:
        break
    }
  })
}

const postReducer = (prevState = initialState, action) => {
  return produce(prevState, draft => {
    switch (action.type) {
      case ADD_POST:
        draft.push(action.data)**
        break
      default:
        break
    }
  })
}

module.exports = { postReducer, userReducer } 
```