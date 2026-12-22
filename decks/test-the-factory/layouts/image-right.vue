<script setup lang="ts">
import { backgroundStyle } from '../../../theme/layoutHelper'

const props = defineProps<{
  image?: string
  caption?: string
  class?: string
}>()
</script>

<template>
  <div class="andon-split">
    <div class="slidev-layout default andon-split-left" :class="props.class">
      <slot />
    </div>
    <div class="andon-split-right" :style="backgroundStyle(props.image)">
      <div v-if="caption" class="andon-split-cap">{{ caption }}</div>
    </div>
  </div>
</template>

<style scoped>
.andon-split {
  display: grid;
  grid-template-columns: 56% 44%;
  width: 100%;
  height: 100%;
  background: #101112;
}
.andon-split-left {
  border-right: 1px solid #26292c;
  padding: 2rem 2.25rem 1.75rem 2.75rem !important;
  display: flex;
  flex-direction: column;
}
.andon-split-right {
  position: relative;
  filter: contrast(1.06) brightness(0.86);
}
.andon-split-cap {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: rgba(16, 17, 18, 0.92);
  border-top: 1px solid #26292c;
  padding: 0.55rem 0.9rem;
  font-family: var(--tn-font-mono);
  font-size: 0.62rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #8b8e93;
}
</style>
