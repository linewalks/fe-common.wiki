## Import Order

용어 정의
```js
import A, { B, C } from 'ZZZ'
import A, { B, C } from '@aaa/bbb/ccc'
```
- A: default
- { B, C }: destructuring
- ZZZ: module

- aaa: feature
- bbb: directory
- ccc: file

## 기본 순서
- `react → 외부 → 내부` 3가지 파트 순으로 나눔
- 이하 기준으로 1줄 개행
  - 외부
  - common
  - featureA(constants, helpers, hooks, modules)
  - featureA(common, containers, components)
  - featureB...

### react
- 항상 처음에 옴

### 외부

- default 이름 기준 오름차순 (특수문자 > 알파벳)
- destructuring 내부 모듈(B, C) 오름차순 (특수문자 > 알파벳)
- destructuring 으로만 이루어진 경우, 뒤로
  - module path 기준 오름차순

### 내부
- 최상위 `@app, @common`
- 그 이후는 feature 이름 기준 오름차순
- 같은 feature 내 directory 정렬 순서
  - constants, helpers, hooks, modules
  - common(components)
  - containers
  - components
  - 같은 기준에서는 from path 알파벳 순서


```js
// react
import React, { useEffect, useState } from 'react'
// 외부
import _ from 'lodash'
import aaa from 'aaa'
import bbb from 'bbb'
import eee, { ggg, yyy } from 'eg'
import xxx from 'xxx'
import { ttt } from 'abc/def'
import { ABC, DEF } from 'fff'
import { Button, EmptyPlaceHolder, Modal } from 'MDwalks-UI'
import { aaaaa } from 'zzz'

// 내부
// @app, @common
import HOSTNAME from '@app/config'
import { callWithToken } from '@common/helpers/utils/common'

// feature A
// constants - helpers - hooks - modules 순서
import { a, b } from '@featureA/constants/options'
import { someHelper } from '@featureA/helpers/some'
import { useSome } from '@featureA/hooks/some'
import rootReducer from '@featureA/modules/store'
import { initListResult } from '@featureA/modules/store/cohort_list/listResult'

// common(components) - containers - components 순서
import Button from '@featureA/common/Button'
import CohortListContainer from '@featureA/container/cohort_list/CohortListContainer'
import ResultChartTooltipContent from '@featureA/components/analysis/adverse_event/ResultChartTooltipContent'
import { Button } from '@featureA/components/analysis/adverse_event/ResultChartTooltipContent'

// featureB
// ...
```