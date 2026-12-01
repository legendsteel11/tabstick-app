<script setup lang="ts">
import { computed } from 'vue'
import { t, lang, type Lang } from '../i18n'

// 히어로는 GIF에서 mp4로 옮겼다(2026-08-25). 같은 33초 영상이 GIF로는 7.8MB(그마저 1280으로
// 줄인 것)인데 mp4로는 1.4MB이고 1920 그대로다. 화면이 내내 바뀌는 영상이라 GIF가 압축할
// 여지가 없다. 첫 화면에서 받는 파일이라 이 차이가 그대로 체감된다.
//
// ▶ **일본어 영상은 아직 없어 영문판을 빌려 쓴다.** 한글 화면을 내보내면 일본어 사용자는
// 첫 화면에서 아무것도 읽을 수 없는데, 영문이면 적어도 무슨 화면인지 짚어 볼 수 있다
// (스크린샷 카드에서 쓰는 규칙과 같다). 일본어로 찍으면 표에 한 줄만 더하면 된다.
const HERO: Partial<Record<Lang, string>> = {
  ko: '/screenshots/hero.mp4',
  en: '/screenshots/hero-en.mp4',
}

const heroSrc = computed(() => HERO[lang.value] ?? '/screenshots/hero-en.mp4')

// 앱 언어 이름(2026-10-11). 각 언어를 **그 언어 글자로** 적는다 - 언어 선택 목록의 관례라 자기 언어를 한눈에 찾는다.
// 차례는 페이지마다 i18n의 hero.appLangs가 정한다. 이름마다 lang을 다는 이유는 둘이다: 한국어 페이지에서 日本語가
// 한국어 글꼴의 한자 모양으로 그려지지 않게, 그리고 스크린리더가 각 이름을 그 언어 발음으로 읽게.
const APP_LANG_NAMES: Record<string, string> = { ko: '한국어', en: 'English', ja: '日本語', pl: 'Polski' }

// 이름 앞의 국기(2026-12-01). 언어 줄이 한눈에 들어오고, 자기 언어를 글자보다 먼저 찾는다.
// ⚠ 국기 이모지는 쓰지 않는다 - Windows의 Chrome·Edge는 국기 이모지를 그리지 못해 "KR" 같은 두 글자로 나온다(방문자 대부분이 Windows).
//   그래서 public/flags의 SVG(flag-icons, MIT - 같은 폴더의 LICENSE.txt)를 그림으로 넣는다.
// ▣ 영어는 미국 국기다 - 앱 영문이 미국식 철자(color)다.
// ▣ 국기만 두고 이름을 빼는 안도 견줘 봤다(2026-12-01) - 그러면 줄이 언어가 아니라 나라 목록으로 읽히고(English 자리가 미국 국기뿐),
//   이름과 함께 두는 쪽으로 정했다.
const FLAGS: Record<string, string> = { ko: 'kr', en: 'us', ja: 'jp', pl: 'pl' }
</script>

<template>
  <section id="top" class="hero">
    <div class="container">
      <div class="copy">
        <!-- 아이콘·한 줄 소개·제목을 한 상자(lead)로 묶는다(2026-08-22). -->
        <div class="lead">
          <img src="/icon.png" alt="" width="56" height="56" class="icon" />
          <p class="eyebrow">{{ t.hero.eyebrow }}</p>
          <!-- 제목 오른쪽 위에 ™처럼 걸려 있던 Beta 표시는 2026-07-26에 뗐다. -->
          <div class="title-row">
            <h1 class="title">{{ t.hero.title }}</h1>
          </div>
        </div>
        <p class="tagline">{{ t.hero.tagline }}</p>

        <!-- 받을지 정하기 전에 알고 싶은 셋. 단점·해명을 앞세우지 않는다는 규칙과 부딪히지
             않는다 - 이건 망설일 이유가 아니라 **받을 이유**다. 다만 문구는 긍정형으로 쓴다:
             "데이터를 전송하지 않습니다"가 아니라 "메모는 내 PC에만". 없는 것을 말하면
             묻지 않은 사람에게 질문을 심는다(2026-07-26에 그 자리에서 한 번 겪었다). -->
        <!-- slash: 칩 사이를 점 대신 `/` 글자로 가른다. 일문 칩 안에 이미 가운뎃점(法人・官公庁)이
             있어 사이까지 점이면 네 덩어리로 읽힌다 - 언어가 정한다(i18n의 badgeSlash). -->
        <ul class="badges" :class="{ slash: t.hero.badgeSlash }">
          <li v-for="b in t.hero.badges" :key="b">{{ b }}</li>
        </ul>

        <!-- 앱이 쓰는 언어. 배지보다 한 단 작고 흐리게 둔다 - 찾는 사람에게만 눈에 들어오면 된다. -->
        <p class="langs">
          <template v-for="(code, i) in t.hero.appLangs" :key="code">
            <span v-if="i > 0" class="sep" aria-hidden="true">·</span>
            <span class="lang" :lang="code">
              <!-- 이름이 곁에 있어 국기는 꾸밈이다 - alt를 비워 스크린리더가 이름을 두 번 읽지 않게 한다. -->
              <img class="flag" :src="`/flags/${FLAGS[code]}.svg`" alt="" width="16" height="12" />
              <span class="name">{{ APP_LANG_NAMES[code] }}</span>
            </span>
          </template>
        </p>
      </div>
      <div class="shot">
        <!-- autoplay는 muted가 있어야 걸리고, playsinline이 없으면 모바일 사파리가 전체
             화면으로 띄운다. 소리는 인코딩할 때 아예 뺐다. -->
        <video
          :src="heroSrc"
          autoplay
          loop
          muted
          playsinline
          aria-label="TabStick index notes attached to browser windows, with the color palette"
        />
      </div>
    </div>
  </section>
</template>

<style scoped>
/* 아이콘~제목 묶음. 폭이 안 내용(제목)에 맞고 `.copy`의 가운데 정렬(text-align:center)로 중앙에 선다. */
.lead {
  display: inline-block;
  position: relative;
}

.title-row {
  display: inline-block;
  position: relative;
}

.hero {
  padding-top: 56px;
  background:
    radial-gradient(ellipse 900px 460px at 50% 0%, var(--accent-bg), transparent 62%),
    var(--bg);
}

.copy {
  text-align: center;
  max-width: 760px;
  /* 설명 문단을 뺀 뒤 태그라인과 이미지가 붙지 않게 아래 여백을 준다. */
  margin: 0 auto 52px;
}

.icon {
  margin: 0 auto 20px;
  border-radius: 12px;
}

.eyebrow {
  color: var(--accent-strong);
  font-size: 16px;
  font-weight: 600;
  letter-spacing: 0.04em;
  /* 12 → 4(2026-08-22). 한 줄 소개와 제목이 한 묶음으로 읽히게 붙인다. */
  margin-bottom: 4px;
}

h1 {
  font-size: 48px;
  letter-spacing: -0.02em;
  margin-bottom: 16px;
  /* 제목 상자를 글자 폭에 딱 맞춰(inline-block) .copy의 가운데 정렬로 중앙에 세운다. */
  display: inline-block;
  position: relative;
}

.tagline {
  font-size: 23px;
  color: var(--text-strong);
  line-height: 1.5;
  margin-bottom: 16px;
  font-weight: 500;

  /* 줄을 고르게 나눈다. 일본어는 글자 사이 어디서나 끊기므로, 그냥 두면 마지막 한두 글자만
     다음 줄로 떨어져 문장이 어색해진다(`り。` 한 덩이가 홀로 내려왔다). 이 자리는 문장이
     짧고 가운데 정렬이라 균형이 곧 인상이다.
     ▣ 브라우저가 이 값을 모르면 예전처럼 흐르므로 잃는 것은 없다. */
  text-wrap: balance;
}

/* 성격 표시지 약속 목록이 아니다. 크게 박으면 그쪽이 첫인상이 되고, 나중에 Pro가 생겨
   "무료"를 고칠 때도 자국이 크게 남는다. 태그라인보다 작고 흐리게 두어, 읽히되 앞서지
   않게 한다. 가운데 정렬은 .copy가 이미 하고 있으므로 목록만 inline-flex로 모은다. */
.badges {
  display: inline-flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 8px 18px;
  list-style: none;
  margin: 0;
  padding: 0;
}

.badges li {
  font-size: 14.5px;
  color: var(--text-soft);
  display: flex;
  align-items: center;
  gap: 7px;
}

/* 항목 사이의 점. 글자 앞이 아니라 **앞 항목과의 사이**에 서야 첫 항목 왼쪽이 비지 않는다. */
.badges li + li::before {
  content: '';
  width: 3px;
  height: 3px;
  border-radius: 50%;
  background: var(--text-soft);
  opacity: 0.55;
  margin-right: 11px;
}

/* 점 대신 `/` 글자. 일문 칩 안의 가운뎃점과 겹치지 않게(2026-08-27, 원어민 검수). */
.badges.slash li + li::before {
  content: '/';
  width: auto;
  height: auto;
  border-radius: 0;
  background: none;
  color: var(--text-soft);
  opacity: 0.55;
}

/* 배지 줄 아래의 언어 줄. 배지(14.5px)보다 작고 흐리게 - 받을 이유가 아니라 "내 언어가 있나"를 찾는 사람용이다. */
.langs {
  margin: 10px 0 0;
  font-size: 13.5px;
  color: var(--text-soft);
}

/* 흐림은 글자에만 준다(2026-12-01) - 줄 전체에 걸면 국기 색도 바래 보인다. 값은 예전 줄 전체(0.85)·점(0.85×0.6)과 같다. */
.langs .name {
  opacity: 0.85;
}

.langs .sep {
  margin: 0 7px;
  opacity: 0.51;
}

.langs .lang {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  vertical-align: middle;
}

/* 흰 바탕 국기(한국·일본·폴란드)가 밝은 배경에 묻히지 않게 아주 옅은 테두리를 두른다. */
.langs .flag {
  display: block;
  width: 16px;
  height: 12px;
  border-radius: 2px;
  box-shadow: 0 0 0 1px rgba(27, 33, 41, 0.14);
}

/* 800에서 올렸다(2026-08-25). GIF 시절에는 1280으로 줄인 것을 쓰느라 크게 벌리면 흐려졌는데,
   mp4로 옮기면서 1920 그대로 들어와 여유가 생겼다. 컨테이너가 1100이라 그 아래로 둔다. */
.shot {
  position: relative;
  width: 100%;
  max-width: 960px;
  margin: 0 auto;
}

.shot img,
.shot video {
  width: 100%;
  display: block;
  border-radius: 12px;
  border: 1px solid var(--border);
  box-shadow: 0 30px 70px -28px rgba(27, 33, 41, 0.35);
}

/* 히어로 이미지 하단에 겹쳐 있던 "미리보기 GIF" 안내는 2026-07-26에 뺐다 - 첫 화면에서
   먼저 단서를 다는 글이었다. .shot의 position:relative는 남겨 둔다(다른 겹침에 쓸 자리). */

@media (max-width: 720px) {
  h1 {
    font-size: 38px;
  }

  .tagline {
    font-size: 20px;
  }
}
</style>
