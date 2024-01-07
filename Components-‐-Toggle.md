# `Toggle`

컨텐츠를 보여주고 숨기는 토글 버튼이 있는 컴포넌트 입니다.

> NOTE: 현재는 프로젝트에 맞게 설계되었지만, **재사용성을 더 높일 수 있는 방향으로 업데이트 할 예정**입니다.  
> 이 프로젝트에서 새로운 todo를 생성할 때 사용되고 있습니다. 

## Examples

```js
<Toggle
  hasPlaceholder={true}
  showContentButtonText="add",
  hideContentButtonText="delete",
  placeholderText="add new text"
>
  <form onSubmit={submitHandler}>
    <input type="text" />
    <button>submit</button>
  </form>
</Toggle>
```

## Props

| props | type | 설명 | default
| --- | --- | --- | --- |
| `showContentButtonText` | string | 컨텐츠 보여주는 버튼의 텍스트 | `추가` |
| `hideContentButtonText` | string | 컨텐츠 숨기는 버튼의 텍스트 | `취소` |
| `hasPlaceholder` | boolean | 컨텐츠 안 보이는 상태에서 텍스트를 보여줄지 여부 | `false` |
| `placeholderText` | boolean | 컨텐츠 안 보이는 상태에서 보여줄 텍스트 | `오늘은 할 일이 없어요` |
| `callbackFn` | void | toggle 버튼 누를 때마다 실행될 콜백 함수 |  |



