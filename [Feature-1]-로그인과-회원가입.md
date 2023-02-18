## 📄 기능 소개
로그인과 회원가입에 관한 기능 소개 페이지 입니다. 

상태값 변경을 통해 페이지를 두개로 나누지 않고 하나의 컴포넌트로 만들 수 있었습니다.

![image](https://user-images.githubusercontent.com/56298540/219871610-749446a1-e846-4ebf-b1d3-f7c718ebcf5a.png)
![image](https://user-images.githubusercontent.com/56298540/219871620-1a3cffd9-3f98-40d8-8c5d-a2ca6d69c151.png)

## 📄 이메일과 비밀번호 유효성 검사

#### [util/getValidaton.ts]
* `regexp` 객체를 생성해서 입력받은 `input`값에 해당하는 타입을 인덱스로 받아 유효성검사를 진행했습니다.
```js
const getValidation = (type: 'email' | 'password', value: string) => {
	const regexp = {
		email: /^[0-9a-zA-Z]([-_.]?[0-9a-zA-Z])*@[0-9a-zA-Z]([-_.]?[0-9a-zA-Z])*.[a-zA-Z]{2,3}$/i,
		password: /^.{8,30}$/,
	}
	return regexp[type].test(value)
}
```
## 📄 로그인/회원가입 API
* axios의 `interceptors`메소드를 사용해서 응답에 따른 상태코드마다 사용자에게 메세지를 보여주었습니다.
```js
private _handleResponse = (response: AxiosResponse) => {
		const responseCode = response.status

		switch (responseCode) {
			case 200:
				alert('로그인되었습니다.')
				break
			case 201:
				alert('회원가입에 성공했습니다. 로그인해주세요.')
				break
			default:
				alert('로그인/회원가입 요청이 거절되었습니다. 네트워크를 확인하거나 관리자에게 문의해주세요.')
		}
		return response
	}

```

## 📄 로그인 여부에 따른 리다이렉트 처리
* api 통신을 통해 받아온 accessToken을 localStorage에 저장합니다.
* Public Route/ Pravate Route를 구별해서 리다이렉트를 진행했습니다.
#### [routes/PublicRoute.tsx]
* PublicRoute에서는 '/'에 접근 시 토큰이 존재한다면 '/todo'로 리다이렉트됩니다.
```tsx
function PublicRoute({ children }: Props) {
	const isLogined = getLocalStorageToken()
	return isLogined ? <Navigate to="/todo" /> : children
}
```

#### [routes/PravateRoute.tsx]
* PrivateRoute에서는 '/todo'에 접근 시 토큰이 존재하지 않는다면 '/'로 리다이렉트됩니다.

```tsx
const PrivateRoute = ({ children }) => {
  const isLogined = getLocalStorageToken();
  return isLogined ? children : <Navigate to="/" />;
};
```
#### [routes/Router.tsx]
* `React.lazy()`문법을 사용해 컴포넌트를 동적으로 import함으로써 앱의 초기 로딩 비용을 감소시켰습니다.
```tsx
function Router() {
  const Auth = lazy(() => import('../pages/Auth'))
  const Todo = lazy(() => import('../pages/Todo'))

  const loading = () => {
    return <>...Loading</>
  }
  return (
    <Routes>
      <Route
        path="/"
        element={
	  <Suspense fallback={loading()}>
	    <PublicRoute>
	      <Auth />
	    </PublicRoute>
	  </Suspense>
	}
      />
    <Route
       path="/todo"
       element={
	 <Suspense fallback={loading()}>
	   <PrivateRoute>
	     <Todo />
	   </PrivateRoute>
         </Suspense>
       }
      />
      <Route path="*" element={<Navigate to="/" />} />
    </Routes>
  )
}		
```


