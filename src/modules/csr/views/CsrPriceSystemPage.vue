<script setup>
/**
 * ASM 가격체계 정의서 — 창고기준원가(WH Price) 중심 흐름 (2026-11-30 서종환, v1.0).
 *
 * 자료실 정적 문서입니다(DB 미사용, 로그인 없이 열림). 본문은 단일 HTML 파일
 * public/csr/html/ASM_가격체계_v1.0_261130.html 을 <iframe> 으로 띄웁니다.
 * 이 파일은 한국어・인도네시아어・영어 3개 언어를 담고, ?lang=ko|id|en 으로 첫 언어를 정합니다.
 * 헤더 언어 토글(ko/id)이 바뀌면 iframe 을 다시 불러 같은 언어로 맞춥니다.
 *
 * 2026-11-30 : 종전 「ASM 가격 분류 체계 (제안안, 2026-11-11)」 Vue 본문을 이 정의서로 교체
 * (근거 메일 : [ASM] 가격 분류 체계 제안 및 견적 원가 WH Price 적용 검토 요청 (CSR 122), 11-13・11-24 회신).
 * 개정 시 새 파일명(문서명_v버전_YYMMDD)으로 올리고 아래 DOC_FILE 만 바꾸십시오.
 */
import { computed } from 'vue'
import DefaultLayout from '@/layouts/DefaultLayout.vue'
import { useCsrLang } from '../composables/useCsrLang'

const { lang, tp: t } = useCsrLang()

const DOC_FILE = 'ASM_가격체계_v1.0_261130.html'
const docUrl = computed(
  () => `${import.meta.env.BASE_URL}csr/html/${encodeURIComponent(DOC_FILE)}?lang=${lang.value === 'id' ? 'id' : 'ko'}`,
)
const TITLE = ['ASM 가격체계 정의서 : 창고기준원가(WH Price) 중심 흐름', 'Struktur Harga ASM : Alur Berbasis Harga Gudang (WH Price)']
const META = ['기준일 2026-11-30 · v1.0 · 한국어・인도네시아어・영어', 'Per 2026-11-30 · v1.0 · Korea・Indonesia・English']
</script>

<template>
  <DefaultLayout>
    <section class="guide">
      <div class="head">
        <div class="page-titles">
          <h1 class="page-title">Price Structure</h1>
          <p class="page-sub mb-0">{{ t(TITLE) }}</p>
          <p class="meta mb-0">{{ t(META) }}</p>
        </div>
        <div class="actions">
          <a class="btn btn-sm btn-outline-secondary" :href="docUrl" target="_blank" rel="noopener">
            {{ t(['새 창', 'Tab baru']) }} ↗
          </a>
          <router-link to="/csr" class="btn btn-sm btn-link">
            {{ t(['개선요청 목록', 'Daftar permintaan']) }}
          </router-link>
        </div>
      </div>

      <div class="asm-panel stage">
        <iframe :key="docUrl" :src="docUrl" class="sheet" :title="t(TITLE)"></iframe>
      </div>
    </section>
  </DefaultLayout>
</template>

<style scoped>
.guide {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
}
.actions {
  display: flex;
  gap: 8px;
  align-items: center;
}
.meta {
  color: var(--asm-fg-muted);
  font-size: 13px;
}
.stage {
  padding: 0;
  overflow: hidden;
}
.sheet {
  display: block;
  width: 100%;
  height: calc(100vh - var(--asm-header-offset) - 160px);
  min-height: 560px;
  border: 0;
  background: var(--asm-card);
}
</style>
