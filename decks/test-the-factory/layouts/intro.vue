<script setup lang="ts">
import { resolveAssetUrl } from '../../../theme/layoutHelper'
</script>

<template>
  <div class="slidev-layout intro andon-cover">
    <img :src="resolveAssetUrl('/img/bmw-karosseriebau.jpg')" alt="" class="andon-cover-bg" />
    <div class="andon-cover-scrim" />
    <div class="andon-cover-frame">
      <div class="andon-cover-top">
        <span><span class="amber">■</span> TEST AUTOMATION DAYS // TRACK C2</span>
        <span>QUALITY CONTROL // AI-DRIVEN SDLC</span>
      </div>
      <div class="andon-cover-body">
        <slot />
      </div>
      <div class="andon-cover-foot">
        <span>GHISLAIN GABRIËLSE</span>
        <img :src="resolveAssetUrl('/logo-white-detesters-only.svg')" alt="deTesters" class="h-7 opacity-85" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.andon-cover {
  position: relative;
  padding: 1.5rem !important;
  background: #101112;
  overflow: hidden;
}
.andon-cover-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0.3;
  filter: grayscale(85%) contrast(1.2);
}
.andon-cover-scrim {
  position: absolute;
  inset: 0;
  background: linear-gradient(90deg, rgba(16, 17, 18, 0.95) 0%, rgba(16, 17, 18, 0.76) 58%, rgba(16, 17, 18, 0.38) 100%);
}
.andon-cover-frame {
  position: relative;
  z-index: 2;
  width: 100%;
  height: 100%;
  border: 1px solid #2a2d30;
  padding: 1.75rem 2.5rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}
.andon-cover-top,
.andon-cover-foot {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: var(--tn-font-mono);
  font-size: 0.72rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #8b8e93;
}
.amber { color: #f59e0b; }
.andon-cover-body :deep(h1) {
  font-size: 3.35rem;
  font-weight: 800;
  line-height: 1.02;
  letter-spacing: -0.03em;
  color: #f2efe9;
  max-width: 720px;
  margin-bottom: 1.25rem;
}
.andon-cover-body :deep(p) {
  border-left: 3px solid #f59e0b;
  padding-left: 1rem;
  font-size: 1.15rem;
  color: #c7c5bf;
  max-width: 560px;
}
</style>
