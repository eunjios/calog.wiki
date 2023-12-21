# `Callout`

컨텐츠를 강조하는 카드 컴포넌트 입니다. 

## Examples

```js
<Callout backgroundColor="#f4f4f4">
  <p>some text...</p>
</Callout>
```

## Props

| props | type | 설명 | default
| --- | --- | --- | --- |
| `hasToggle` | boolean | 열고 닫을 수 있을 토글 버튼 유무 | `false` |
| `toggleColor` | string | 토글 아이콘 색상 | `#aeaeae` |
| `backgroundColor` | string | 배경 색상 | `white` |
| `border` | string | 테두리 스타일 | `1.6px solid #f4f4f4`


# `HoverBlurCard`

마우스 hover 시 배경 이미지 블러 효과와 텍스트가 나타나는 카드입니다.

## Examples

```js
<HoverBlurCard imgSrc="/images/background.jpg" imgAlt="background">
  <h2>title</h2>
  <p>description</p>
</HoverBlurCard>
```

## Props

| props | type | 설명 | default
| --- | --- | --- | --- |
| `imgSrc` | string (required) |  이미지 경로 |  |
| `imgAlt` | string | 이미지 대체 텍스트 | `카드 이미지` |
| `href` | string | 카드 클릭시 이동할 링크 |  |

# `HoverBlurCard`

이미지와 텍스트를 함께 배치하는 카드입니다. 왼쪽에 이미지, 오른쪽에 텍스트가 배치됩니다.

## Examples

```js
<MediaObjectCard type="avatar" imgSrc="/images/avatar.jpg" imgAlt="user avatar">
  <h2>{user.name}</h2>
  <p>{user.message}</p>
</MediaObjectCard>
```

## Props

| props | type | 설명 | default
| --- | --- | --- | --- |
| `imgSrc` | string (required) |  이미지 경로 |  |
| `imgAlt` | string (required) | 이미지 대체 텍스트 |  |
| `type` | `'avatar' \| 'post'` (required) | 이미지 텍스트 배치 스타일 타입 |  |


