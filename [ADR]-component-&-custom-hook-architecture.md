## component & custom hook architecture
### 2021-10-27
### Status
*Accepted*

### Status
### Context
- 기존 container & component(presenter) 구조의 단점 및 불편함 대두
    - 의미없는 props drilling 발생
    - container 로직 및 코드가 복잡하고 거대해짐 (혹은 container depth가 깊어짐)
    - 타인 혹은 예전 코드를 파악하거나 유지보수의 어려움
    - 새로운 기획 및 기능의 추가 시 확장의 어려움
    - redux 개발자 및 국내 react FE 시장에서 지양하는 구조가 됨

- redux와 hook의 도입과 함께 custom hook 및 순수 component 구조 논의

### Decision
- 역할(logic&presenter)이 아닌, 독립적인 기능 단위로 component를 구분 (각 component의 역할을 굳이 나눌 필요가 없음)
- 특정 로직 (혹은 state) 단위로 custom hook 활용하여 비즈니스 로직 관리 (optional)
- component가 presenter의 역할에 가까워지겠지만, 순수한 presenter 역할을 수행하기 위해 무리하게 component 혹은 custom hook을 나누는 코드는 지양
- (기능별 구분, 확장성 등을 이유로) 초창기부터 무리하게 작은 단위로 component 및 custom hook를 나누게되면 개발 및 유지보수의 불편함이 생길 가능성 존재 (ex. 아토믹 디자인)

ex)
- userInfo 관련 state 및 로직 custom hook (선택적 사용)
```js
const useUserInfo = (add, reset) => {
// 유저 정보 관련 state, 입력 및 변경 로직. …
  return {
    email,
    name,
    onSubmit,
    handleChange,
    handleReset,
    // …
  }
}
```

- Profile을 조회하거나 변경하는 component
```js
const Profilee = () => {
  const {
    email,
    name,
    onSubmit,
    handleChange,
    handleReset,
    //…
  } = useUserInfo()

  return (
    <>
      <div> {email} </div>
      <input type="text" value={name} onChange={handleChange} />
      {/* UI … */}
    </>
  )
}
```

### Consequences
- CLUE 신규 feature 단위 시범 적용

### References
- [react custom hook 만들기](https://ko.reactjs.org/docs/hooks-custom.html)
- [Dan Abramov (redux 창시자) : Presentational and Container Components](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0)
- [Dan Abramov 관련 트윗](https://twitter.com/dan_abramov/status/1056158199877943297)
