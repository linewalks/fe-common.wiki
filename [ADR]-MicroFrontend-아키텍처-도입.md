## MicroFrontend 아키텍처 도입

### 2021-11-24

### Status

### Context
- 프로젝트가 점차 거대해지면서 예상되는 문제점 대두
    - 프로젝트 디렉토리 구조의 거대화
    - 과도한 빌드 시간
    - 테스트 코드의 중복, 종속성 문제
    - 인원 증가에 대한 프로젝트 개발 담당 분할 및 통합 문제

- MSA 기반의 MicroFrontend 아키텍처 도입 논의

### Decision
- 독립 구성 가능한 로직과 common 컴포넌트 위주로 우선 분할

- 모듈 통합은 Webpack ModuleFederation Plugin을 통한 RunTime Integration 방식 사용
    - Webpack을 활용한 안정적인 번들러 구성
    - 중복 모듈과 단일 모듈에 대한 효율적인 관리
    - hooks의 자유로운 사용

- 모듈 사용은 Code Splitting을 통한 동적 import 기법을 활용

- NextJS(SSR) 환경에 대한 Webpack 설정 구성 필요


### Example

#### Webpack ModuleFederation Plugin을 통한 MFE 구축 예시

- module export

```javascript
module.exports = {
  devServer: {
    port: 8081,
  },
  output: {
    publicPath: 'http://localhost:8081/',
  },
  plugins: [
    new ModuleFederationPlugin({
      name: 'components',
      filename: 'remoteEntry.js',
      exposes: {
        './Button': './src/Button', // module export
      },
      shared: {
        react: { singleton: true, eager: true, requiredVersion: '17.0.2' },
        'react-dom': { singleton: true, eager: true, requiredVersion: '17.0.2' },
      },
    }),
  ],
}
```

- module integration
```javascript
module.exports = {
  devServer: {
    port: 8080,
  },
  output: {
    publicPath: 'http://localhost:8080/',
  },
  plugins: [
    new ModuleFederationPlugin({
      name: 'main',
      remotes: {
        components: 'components@http://localhost:8081/remoteEntry.js', // module access
      },
      shared: {
        react: { singleton: true, eager: true, requiredVersion: '17.0.2' },
        'react-dom': { singleton: true, eager: true, requiredVersion: '17.0.2' },
      },
    }),
  ],
}

```

- module import
```javascript
import React, { lazy, Suspense } from 'react'
import ReactDOM from 'react-dom'

const RemoteButton = lazy(() => import('components/Button')) // load module

ReactDOM.render(
  <React.StrictMode>
    <Suspense fallback={<div>로딩중...</div>}>
      <RemoteButton>Click Me</RemoteButton>
    </Suspense>
  </React.StrictMode>,
  document.getElementById('root'),
)


```

### Consequence


### Reference
- [Micro Frontends](https://martinfowler.com/articles/micro-frontends.html)
- [Code Splitting](https://ko.reactjs.org/docs/code-splitting.html)
- [동적으로 모듈 가져오기](https://ko.javascript.info/modules-dynamic-imports)
- [Webpack ModuleFederation Plugin](https://webpack.kr/concepts/module-federation/)
