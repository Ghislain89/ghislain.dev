<template>
  <div class="slidev-layout statement andon-statement">
    <div class="andon-statement-inner">
      <div class="andon-statement-rule" />
      <slot />
    </div>
  </div>
</template>

<style scoped>
.andon-statement {
  background: #101112 !important;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 3rem 4.5rem !important;
}
.andon-statement-inner {
  max-width: 800px;
  text-align: left;
}
.andon-statement-rule {
  width: 3.5rem;
  height: 4px;
  background: #f59e0b;
  margin-bottom: 1.75rem;
}
.andon-statement-inner :deep(h1) {
  font-size: 3.1rem;
  font-weight: 800;
  line-height: 1.12;
  letter-spacing: -0.03em;
  color: #f2efe9;
}
.andon-statement-inner :deep(em) {
  color: #f59e0b;
  font-style: normal;
}
</style>
