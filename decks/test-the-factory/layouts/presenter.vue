<script setup lang="ts">
import { resolveAssetUrl } from '../../../theme/layoutHelper'

defineProps<{ presenterImage?: string }>()
</script>

<template>
  <div class="slidev-layout presenter andon-presenter">
    <div class="andon-bar">
      <span><span class="amber">00</span> // SPEAKER</span>
      <span>DETESTERS · BMW FINANCIAL SERVICES</span>
    </div>
    <div class="andon-presenter-grid">
      <div class="andon-presenter-text">
        <slot />
      </div>
      <figure v-if="presenterImage" class="andon-portrait">
        <img :src="resolveAssetUrl(presenterImage.startsWith('/') ? presenterImage : `/${presenterImage}`)" alt="Ghislain Gabriëlse" />
        <figcaption>GHISLAIN GABRIËLSE // TEST AUTOMATION</figcaption>
      </figure>
    </div>
  </div>
</template>

<style scoped>
.andon-presenter {
  display: flex;
  flex-direction: column;
}
.andon-presenter-grid {
  flex: 1;
  display: grid;
  grid-template-columns: 1fr 270px;
  gap: 3rem;
  align-items: center;
}
.andon-presenter-text :deep(h1) {
  font-size: 2.5rem;
  margin-bottom: 0.35rem;
}
.andon-presenter-text :deep(p) {
  color: #9a9da3;
  margin-bottom: 1.25rem;
}
.andon-presenter-text :deep(ul) {
  list-style: none;
  padding: 0;
  border-top: 1px solid #26292c;
}
.andon-presenter-text :deep(li) {
  padding: 0.65rem 0;
  border-bottom: 1px solid #26292c;
  font-size: 0.98rem;
}
.andon-portrait {
  border: 1px solid #2a2d30;
  background: #141618;
}
.andon-portrait img {
  width: 100%;
  height: 290px;
  object-fit: cover;
  display: block;
  filter: contrast(1.04);
}
.andon-portrait figcaption {
  padding: 0.55rem 0.75rem;
  border-top: 1px solid #26292c;
  font-family: var(--tn-font-mono);
  font-size: 0.62rem;
  letter-spacing: 0.1em;
  color: #8b8e93;
  text-transform: uppercase;
}
</style>
