<script setup lang="ts">
// 섹션 제목 앞에 서는 스티커. 앱에 붙는 스티커와 같은 모양이다 - 팔레트 색 사각형의 우하단이 접혀 있다(메모에
// 내용이 있다는 표시). 2026-12-12(v3.0.0)에 앱을 따라 흰 네모에서 접힌 모서리로 바꿨다.
//
// 값은 앱의 식(EdgeIndex/Theme/StickerFace.cs)을 24px 칸에 넣은 것이다: 접힌 변 24*0.28 + (32-24)*0.135 = 8 ·
// 안쪽 모서리 둥글기 8*0.28 = 2.24 · 그늘선 1 · 접힌 면 흰색 50% · 그늘선 검정 25%(노랑만 17% -
// 밝은 색에서는 같은 농도가 더 진해 보인다). 크기를 바꾸면 다시 계산한다.
//
// 색은 섹션 차례대로 앱 팔레트의 순서를 따른다(초록은 연한 쪽 하나만):
// 제작동기 #DE2B26 · 특징 #F76B15 · 기타기능 #F2E33C · 사용방법 #86CF2E · 다운로드 #3E63DD · FAQ #D6409F
defineProps<{ color: string }>()
</script>

<template>
  <!-- 뜻을 더하지 않는 장식이라 스크린리더에서 뺀다. -->
  <svg class="sticker" viewBox="0 0 24 24" aria-hidden="true" focusable="false">
    <!-- 종이(우하단이 45도로 잘림) · 접힌 면 안쪽 두 변의 그늘선 · 접힌 면 -->
    <path d="M0 0H24V16L16 24H0Z" :fill="color" />
    <path d="M15 24V18.24A3.24 3.24 0 0 1 18.24 15H24V16H18.24A2.24 2.24 0 0 0 16 18.24V24Z" fill="#000" :fill-opacity="color === '#F2E33C' ? 0.17 : 0.25" />
    <path d="M16 24V18.24A2.24 2.24 0 0 1 18.24 16H24Z" fill="#fff" fill-opacity="0.5" />
  </svg>
</template>

<style scoped>
/* 크기는 여기 한 곳에서만 정한다. viewBox와 같은 24라 접힌 변과 그늘선이 정수 픽셀에 선다. 제목 글자(26px)와
   나란히 서는 높이다. crispEdges는 쓰지 않는다 - 빗변과 둥근 모서리가 계단으로 깨진다. */
.sticker {
  display: block;
  width: 24px;
  height: 24px;
  flex-shrink: 0;
}
</style>
