<script setup lang="ts">
defineProps<{
  station?: string
  kicker?: string
}>()
</script>

<template>
  <div class="slidev-layout section andon-section">
    <div class="andon-section-frame">
      <div class="andon-section-top">
        <span><span class="amber">■</span> {{ station || 'STATION' }}</span>
        <span>{{ kicker || 'TEST THE FACTORY' }}</span>
      </div>
      <div class="andon-section-body">
        <slot />
      </div>
      <div class="andon-section-foot">
        <span>QUALITY CONTROL // ASSEMBLY LINE</span>
        <span class="amber">▶</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.andon-section {
  background: #101112 !important;
  padding: 1.5rem !important;
  display: flex;
}
.andon-section-frame {
  flex: 1;
  border: 1px solid #26292c;
  padding: 1.75rem 2.75rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}
.andon-section-top,
.andon-section-foot {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: var(--tn-font-mono);
  font-size: 0.72rem;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: #767a81;
}
.amber { color: #f59e0b; }
.andon-section-body {
  border-left: 4px solid #f59e0b;
  padding-left: 1.75rem;
  max-width: 780px;
}
.andon-section-body :deep(h1) {
  font-size: 3.35rem;
  font-weight: 800;
  line-height: 1.06;
  letter-spacing: -0.03em;
  color: #f2efe9;
  margin: 0;
}
.andon-section-body :deep(p) {
  font-size: 1.15rem;
  color: #9a9da3;
  margin-top: 0.9rem;
}
</style>
