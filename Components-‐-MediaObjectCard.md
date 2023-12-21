# `MediaObjectCard`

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

