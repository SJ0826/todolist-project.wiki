## 📄 기능 소개 
![image](https://user-images.githubusercontent.com/56298540/219873588-146b704d-438f-4a83-adf0-3aaaf3feb93b.png)

투두리스트를 구현하면서 제가 가장 많이 고민했던 부분은 전역 상태 관리입니다.

api 호출을 최대한 줄이는 것을 목표로 설정하고 코드를 작성했습니다.

## 📄 axios를 사용한 api 통신
#### [api/httpClient.ts]
* 클래스로 axios instance를 만들어 base Url를 관리합니다.
* TodoList 페이지에서는 필수적으로 localStorage에 token이 저장되어 있으므로, 요청시 자동으로 Authorization에 토큰이 담기도록 설정했습니다. 
```ts
private _handleRequest = (config: InternalAxiosRequestConfig) => {
		const accessToken = getLocalStorageToken()
		if (accessToken && config.headers) {
			config.headers.Authorization = `Bearer ${accessToken}`
			config.headers['Content-Type'] = `application/json`
		}
		return config
	}
```


## 📄 리덕스를 사용한 전역 상태 관리
#### [todoStore.ts]
* 리덕스를 통해 전역 상태 관리라는 컨셉을 이해하기 위해 툴킷을 사용하지 않고 구현했습니다.
* Todo를 생성하거나 삭제할 때마다 매번 다시 `get`요청을 하지 않기 위해 리듀서에 따로 비즈니스 로직을 작성했습니다.
* 매번 `get` 요청을 위해 api를 호출한다면 코드를 작성하는 입장에선 편하겠지만, 그만큼 네트워크 트래픽이 많이 발생해 사용자에게 불편한 사용감을 주게 됩니다.
```ts
const todoReducer = (state: TodoParam[] = initialState, action: TodoActionType) => {
	switch (action.type) {
		case GET_TODOS:
			return action.payload
		case CREATE_TODO:
			return [...state, action.payload]
		case DELETE_TODO:
			return state.filter((todo) => todo.id !== action.payload)
		case UPDATE_TODO:
			return state.map((todo) =>
				todo.id === action.payload.id ? { ...todo, todo: action.payload.todo, isCompleted: false } : todo
			)
		case DONE_TODO:
			return state.map((todo) => (todo.id === action.payload ? { ...todo, isCompleted: !todo.isCompleted } : todo))
		default:
			return state
	}
}
```

#### [components/todo/TodoItem/indes.tsx]
* `get`요청으로 다시 데이터를 불러오지 않아도 화면에 해당 변경사항이 반영됩니다.
```tsx
const onClickDeleteButton = useCallback(async () => {
		await todoApi.deleteTodoAPI(id)
		dispatch(deleteTodo(id))
	}, [id])

	const onClickCompleteEditButton = useCallback(async () => {
		const response = await todoApi.updateTodoAPI(id, editedText, false)
		dispatch(updateTodo(response.data))
		setIsEditMode(false)
	}, [id, editedText])

	const onClickDoneButton = useCallback(async () => {
		await todoApi.updateTodoAPI(id, todo, !isCompleted)
		dispatch(doneTodo(id))
	}, [id, todo, isCompleted])
```