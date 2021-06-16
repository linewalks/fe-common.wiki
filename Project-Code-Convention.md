# Project Code Convention

## styled & inline
 - (clsx를 제외한) `style 속성이 3개 이상` 시 styled component로 구현한다. 
 - 3개 이하 경우에도 목적에 따라 styled component를 활용할 수 있다.

## Constant naming
 - `PAGE_LENGTH`와 같이 대문자 스네이크 케이스를 사용한다.

## Component key naming
 - `component__index`와 같이 component 이름과 index를 활용한다. (언더바 2개)
 - 해당 key가 중복되는 경우 `component__index__name`와 같이 특정 구분값을 추가한다.