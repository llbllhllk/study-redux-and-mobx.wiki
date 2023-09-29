## react-redux

- react와 redux를 연결하려면 `redux`와 `react-redux`를 설치하면된다.
- `redux`폴더 안에 `reducers`, `actions`, `store.js`를 구성한다.
- store를 전역으로 제공하기 위해 `react-redux`에서 제공하는 `<Provider />`를 통해 props로 store를 전달한다.

```javascript
import React from 'react'
import ReactDOM from 'react-dom'
import App from './App'

import { Provider } from 'react-redux'
import store from './redux/store'

ReactDOM.render(
  <Provider store={store}>**
    <App />
  </Provider>,
  document.querySelector('#root')
)
```

- `useSelector`와 `useDispatch`hook을 통해 state를 가져오거나 dispatch할 수 있다.

```javascript
import { useDispatch, useSelector } from 'react-redux'

const user = useSelector(state => state.user)
const dispatch = useDispatch()

const onClick = useCallback(() => {
   const data = { id: 'kangbyeongheyon', password: '1234' }
   dispatch(logIn(data))
}, [])

const onLogOut = useCallback(() => {
  dispatch(logOut())
}, [])
```