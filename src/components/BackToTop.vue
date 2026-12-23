<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'
import { t } from '../i18n'

// 화면 높이의 이 배수만큼 내려가면 나타난다. 첫 화면 언저리에서는 맨 위가 가까워 필요가 없다.
const SHOW_AFTER = 1.5

const shown = ref(false)
let frame = 0

function check() {
  frame = 0
  shown.value = window.scrollY > window.innerHeight * SHOW_AFTER
}

// 스크롤 이벤트는 한 프레임에 여러 번 올 수 있어 프레임마다 한 번만 본다.
function onScroll() {
  if (frame === 0) frame = requestAnimationFrame(check)
}

function toTop() {
  const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  window.scrollTo({ top: 0, behavior: reduce ? 'auto' : 'smooth' })
}

onMounted(() => {
  window.addEventListener('scroll', onScroll, { passive: true })
  check()
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
  if (frame !== 0) cancelAnimationFrame(frame)
})
</script>

<template>
  <!-- 맨 위로 가는 떠 있는 단추. 헤더 메뉴가 접히는 폭(800px 이하, AppHeader)에서만 선다 -
       넓은 화면에는 메뉴가 있고, 좁은 화면에는 길게 내려간 뒤 돌아갈 길이 로고 하나뿐이다. -->
  <button
    type="button"
    class="to-top"
    :class="{ shown }"
    :aria-label="t.nav.top"
    :aria-hidden="shown ? undefined : 'true'"
    :tabindex="shown ? 0 : -1"
    @click="toTop"
  >
    <svg viewBox="0 0 24 24" width="22" height="22" aria-hidden="true">
      <path
        d="M12 19V5M5 12l7-7 7 7"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
      />
    </svg>
  </button>
</template>

<style scoped>
.to-top {
  display: none;
}

@media (max-width: 800px) {
  /* 헤더와 같은 반투명 흰 바탕 + 흐림이라 어느 섹션 위에서도 같은 무게로 보인다.
     44px은 손가락으로 누르기에 모자라지 않은 크기다. 라이트박스(z-index 100)보다는 아래다. */
  .to-top {
    display: flex;
    align-items: center;
    justify-content: center;
    position: fixed;
    right: 16px;
    bottom: calc(16px + env(safe-area-inset-bottom));
    z-index: 30;
    width: 44px;
    height: 44px;
    padding: 0;
    border: 1px solid var(--border);
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.72);
    -webkit-backdrop-filter: blur(8px);
    backdrop-filter: blur(8px);
    box-shadow: 0 2px 10px rgba(27, 33, 41, 0.12);
    color: var(--text);
    cursor: pointer;
    -webkit-tap-highlight-color: transparent;
    opacity: 0;
    pointer-events: none;
    transform: translateY(8px);
    transition: opacity 0.2s, transform 0.2s;
  }

  .to-top.shown {
    opacity: 1;
    pointer-events: auto;
    transform: none;
  }
}
</style>
