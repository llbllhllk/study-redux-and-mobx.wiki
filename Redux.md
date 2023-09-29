## Redux란?

Redux는 단방향 상태관리도구이다.

state를 전역으로 관리하기 위해 context-api가 존재하게 되었고 이보다 더 많은  기능을 추가한 것이 Redux이다.

![image](https://github.com/llbllhllk/study-redux-and-mobx/assets/33623123/af5ac2df-fd6e-414d-87bb-51c86f2645ba)

## store

store는 여러 state들을 하나의 객체로 관리하는 것을 의미한다. Redux는 모든 상태를 하나의 저장소에 보관하고 이를 읽고 수정하는 method를 제공한다. 

## action

store로 데이터를 보내는 방법을 의미한다. action은 객체에 해당하고 `type`필드를 꼭 가져야한다.
보통 action creator(함수)를 통해 action을 반환하는 형태로 작성된다.

```javascript
const addPost = data => {
  return {
    type: 'ADD_POST',
    data,
  }
}

module.exports = { addPost }
```

## reducer

현재 state와 action을 받아 새로운 state(불변성 유지)를 반환하는 함수이다. 때문에 상태가 변경되는 로직은 reducer내에서 작성된다.

```javascript
const initialState = []

const ADD_POST = 'ADD_POST'

const postReducer = (prevState = initialState, action) => {
  switch (action.type) {
    case ADD_POST:
      return [...prevState, action.data]
    default:
      return prevState
    }
}

module.exports = postReducer
```

## dispatch

store의 state를 업데이트하는 method이다.

action을 dispatch하면 스토어는 해당 action을 reducer로 전달하고 state를 업데이트한다.

```javascript
import { useSelector, useDispatch } from 'react-redux'
import { logIn, logOut } from './redux/actions/user'

const user = useSelector(state => state.user)
const dispatch = useDispatch()

dispatch(logIn({ id: 1, name: 'kangbyeonghyeon' }))
dispatch(logOut())
```
