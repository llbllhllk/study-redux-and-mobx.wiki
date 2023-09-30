# redux-toolkit
- redux에서 자주 쓰는 기능을 하나로 모은 라이브러리이다.
- `npm i @reduxjs/toolkit react-redux`
- createAction과 createReducer, devtools, thunk도 들어있고 immer도 들어있다.
- 보통 `configureStore`, `createSlice`와 `createAsyncThunk`를 가장 많이 쓴다.

<br />

## configureStore

```javascript
const store = configureStore({ reducer })
```

- configureStore만 써도 immer, devtools도 다 설정되게 됨.
- custom middleware를 작성했다면 다음과 같이 작성할 수 있다.
- custom middleware만 작성하면 기본 middle ware가 제거되므로 getDefaultMiddleware와 customMiddleware를 concat해준다.

```javascript
import { configureStore } = '@reduxjs/toolkit'

const firstMiddleware = (store) => (next) => (action) => {
  console.log(action)
  next(action)
}

const store = configureStore({ reducer: reducer, middleware: (getDefaultMiddleware) => 
  getDefaultMiddleware().concat(firstMiddleware)
})
```

<br />

## slice(createSlice)

- reducer와 action을 하나로 묶어놓은 것을 의미한다.
- slice안에 reducer와 action을 동시에 만들기 때문에 action을 만들 필요가 없다.
- `reducers`에는 동기적 action, `extraReducers`에는 비동기적 action을 작성한다.
- Promise states인 `pending`, `fullfiled`, `rejected` 로 action을 작성한다.

```javascript
import { createSlice } from '@reduxjs/toolkik'
import { logIn } from '../actions/user'

const userSlice = createSlice({
  name: 'user',
  initialState,
  reducers: {},
  extraReducers: {
    [logIn.pending](state, action) {
      state.isLoggingIn = true
    },
    [logIn.fulfilled](state, action) {
      state.isLoggingIn = false
      state.data = action.payload // action의 data는 payload 객체에 할당되어있다.
    },
    [logIn.rejected](state, action) {
      state.isLoggingIn = false
      state.data = null
    },
  }
})
```

- 더 낫은 type추론을 위해 builder 사용을 권장한다.
- `addMatcher` 를 통해 공통되는 type에 reducer처리가 가능하다.

```javascript
import { createSlice } from '@reduxjs/toolkik'
import { logIn } from '../actions/user'

const userSlice = createSlice({
  name: 'user',
  initialState,
  reducers: {},
  extraReducers: builder =>
    builder
      .addCase(addPost.pending, (state, action) => {})
      .addCase(addPost.fulfilled, (state, action) => {
        state.data.push(action.payload)
      })
      .addCase(addPost.rejected, (state, action) => {})
			.addMatcher(
        action => action.type.includes('/pending'),
        (state, action) => {
          state.isLoggingIn = true
        }
      ),
})
```

<br />


## async thunk(createAsyncThunk)

```javascript
import { createAsyncThunk } from '@reduxjs/toolkit'

export const logIn = createAsyncThunk('user/logIn', async (data, thunkAPI) => {
  // action.payload
  return await delay(500, {
    title: '새 게시글',
  })
})
```

- async thunk에서의 await은 에러 핸들링을 하지않는다.
이로 인해 error가 발생하지 않으므로 rejected상태로 도달하지 못하기 때문이다.


<br />


## dispatch

- 동기 action은 action에서 불러오고 비동기는 slice의 action에서 불러온다.

```jsx
import { useDispatch, useSelector } from 'react-redux'
import { logIn } from './redux/actions/user'
import userSlice from './redux/reducers/userSlice'
import { addPost } from './redux/actions/post'

const user = useSelector(state => state.user)
const dispatch = useDispatch()

const onClick = useCallback(() => {
  const data = { id: 'kangbyeongheyon', password: '1234' }
  dispatch(logIn(data)) // 비동기 action
}, [])

const onLogOut = useCallback(() => {
  dispatch(userSlice.actions.logOut()) // 동기 action
}, [])

const onAddPost = useCallback(() => {
  dispatch(addPost())
}, [])
```