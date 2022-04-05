## useSelect와 Redux Store 업데이트로 인한 불필요한 리렌더링 개선

### 2022-04-05

### Status
Proposed

### Context
- Redux Store의 내부 상태값이 변경되면 해당 Store를 구독하고 있는 컴포넌트에 대해 상태 일치화를 위해 리렌더링이 발생
- 이러한 리렌더링의 범위를 제한하지 못하고 커스텀 훅의 재사용, props를 통한 상태값 전달 등으로 인해 불필요한 리렌더링이 발생하고 있음
- 인지하지 못한 리렌더링은 여러 사이드 이펙트를 발생시켜 웹 페이지의 안정성을 떨어뜨리고, 렌더링이 최적화되지 못한다는 문제가 있음


### Decision
#### 1. store 분리
- 하나의 상태값이 변경되는 것이 다른 상태값을 구독하는 부분에 영향을 미치지 않도록 하기 위해 분리

```javascript
// before
const state = {
    name: 'test',
    status: 'generated', // name을 구독하는 부분이 status가 업데이트 될 때 리렌더링됨
}
```

```javascript
// after
const state1 = { name: 'test' }
const state2 = { status: 'generated' }
```

<br />

#### 2. deepEqual을 적용한 useSelect 사용
- 상태를 기반으로 새롭게 생성한 객체는 원시 상태값과 비교할 수 없어 무조건 리렌더링을 통해 일치시킴
- 이를 막기 위해서는 새로 생성한 객체는 equalityFn 으로 수동 비교 로직을 설정해야함
```javascript
// 리렌더링 발생 x
const { counterCnt } = useSelector((state) => state.counterStore)

// 리렌더링 발생
const { counterCnt } = useSelector((state) => ({ counterCnt: state.counterStore.counterCnt }))
```

- equalityFn으로 주로 활용되는 redux의 `shallowEqual`은 기본적으로 object에서 1 depth 요소 비교
    - 이중 object, array 값을 전부 비교하지 않음
    - [소스코드 참고](https://github.com/reduxjs/react-redux/blob/master/src/utils/shallowEqual.ts)
- equalityFn 에 `lodash` 등을 활용한 `deepEqual`을 통해 내부 비교 구성

```javascript
// after
const { counterCnt } = useSelector(
  (state) => ({ counterCnt: state.counterStore.counterCnt }),
   _.isEqual
);
```


- [shallowEqual, deepEqual 리렌더링 비교 예제](https://codesandbox.io/s/useselector-nae-shallowequal-deepequal-rirendeoring-bigyo-jxkdp9)

<br />

#### 3. useSelector 구독 로직에 대한 리렌더링 범위 최소화
- 기본적으로 `useSelect` 를 통해 상태를 구독하는 로직은 리렌더링이 발생할 수 있음을 인지
- 만약 리렌더링이 일어나선 안되는 부분에 대해서는 `useSelect` 구독 로직을 내부 컴포넌트로 이동하여 리렌더링의 범위를 최소화할 것

```javascript
// before

const InfoPage = () => {
  ...
  // 2. 스토어 구독에 따른 리렌더링 트리거
  const { items, modalInfo } = useSideSection({ isMine }) // 내부에 FeatureDetailContainer와 관계 있는 스토어 구독 로직이 존재하는 커스텀 훅

  const sideInfo = {
    isMine: isMine ?? false,
    hasControl: true,
    dropdownObj: { items },
  }

  // 3. MainLayout이 리렌더링
  // 4. 부모 요소가 리렌더링되어 자식 요소까지 리렌더링 -> FeatureDetailContainer, AlertModal이 다시 리렌더링 (불필요한 리렌더링 발생)
  return (
    <MainLayout
      ...
      existSideSection
      sideInfo={sideInfo}
    >
      {/* 1. 내부에서 상태를 변경시켜 관련 스토어를 구독하는 부분이 리렌더링 */}
      <FeatureDetailContainer />  
      <AlertModal {...modalInfo} />
    </MainLayout>
  )
}
```

```javascript
// after

const InfoPage = () => {
  ...

  // 3. MainLayout이 리렌더링되지 않고 FeatureSideSection 만 리렌더링 (불필요한 리렌더링 최소화)
  return (
    <MainLayout
      ...
    >
      {/* 1. 리렌더링 발생 */}
      <FeatureDetailContainer />
      <FeatureSideSection />
    </MainLayout>
  )
}

// 스토어 구독 로직 분리
const FeatureSideSection = () => {
  ...
  // 2. FeatureDetailContainer 관련 스토어 구독에 따른 리렌더링 트리거
  const { items, modalInfo } = useSideSection({ isMine }) 

  const sideInfo = {
    isMine: isMine ?? false,
    hasControl: true,
    dropdownObj: { items },
  }

  return (
    <>
      <SideInformationSection {...sideInfo} />
      <AlertModal {...modalInfo} />
    </>
  )
}
```

### Consequence

### Reference
- [useSelector 구조](https://react-redux.js.org/api/hooks#useselector)
- [useSelector 최적화](https://react.vlpt.us/redux/08-optimize-useSelector.html)
- [React 에서 useSelector 최적화 하는 3가지 방법](https://blog.woolta.com/categories/1/posts/200)
- [Redux ShallowEqual Code](https://github.com/reduxjs/react-redux/blob/master/src/utils/shallowEqual.ts)