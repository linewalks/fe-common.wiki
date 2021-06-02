# Project Code Convention

## 1. import 순서
 - `react → 외부 → 내부` 3가지 파트 순으로 나눈다.
 - 각 파트별 `import 이름 오름차순(특수문자 > 알파벳)`으로 정렬한다.
 - `destructuring`으로만 이루어진 경우, `각 파트 마지막`에 온다.
 - optional: 내부 파트는 `common -> module(redux) -> container -> component`
 - ex)
```js
// 외부
import React, { useState, useEffect } from 'react'
import _ from 'lodash'
import axios from 'axios'
import fontStyle from 'MDwalks-UI/src/assets/styles/font.module.sass'
import MockAdapter from 'axios-mock-adapter'
import Router from 'next/router'
import { act } from 'react-dom/test-utils'
import { Bar, Rectangle } from 'recharts'
import { Button, EmptyPlaceHolder, Modal } from 'MDwalks-UI'
import { createStore } from 'redux'
import { mount, shallow } from 'enzyme'
import { Provider } from 'react-redux'
import { RouterContext } from 'next-server/dist/lib/router-context'

// 내부
// common
import HOSTNAME from '@app/config'
import { callWithToken } from '@common/helpers/utils/common'

//module
import rootReducer from '@modules/store'
import { initListResult } from '@modules/store/cohort_list/listResult'

// container
import CohortListContainer from '@container/cohort_list/CohortListContainer'

// component
import ResultChartTooltipContent from '@components/analysis/adverse_event/ResultChartTooltipContent'

```

## 2. styled & inline
 - (clsx를 제외한) `style 속성이 3개 이상` 시 styled component로 구현한다. 
 - 3개 이하 경우에도 목적에 따라 styled component를 활용할 수 있다.

## 3. Constant naming
 - `PAGE_LENGTH`와 같이 대문자 스네이크 케이스를 사용한다.

## 4. Component key naming
 - `component__index`와 같이 component 이름과 index를 활용한다. (언더바 2개)
 - 해당 key가 중복되는 경우 `component__index__name`와 같이 특정 구분값을 추가한다.