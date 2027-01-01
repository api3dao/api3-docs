<!--
Sticky notice shown on every curation page except the wind-down page itself.
-->

<template>
  <div v-if="show" class="wind-down-banner">
    <strong>Wind-down</strong> - API3 is winding down its curated vaults and the
    markets they supplied. See
    <a href="/curation/wind-down"
      >what depositors, borrowers and lenders need to do</a
    >.
  </div>
</template>

<script setup>
import { computed } from 'vue';
import { useRoute } from 'vitepress';

const route = useRoute();
const show = computed(
  () =>
    route.path.startsWith('/curation/') &&
    !route.path.startsWith('/curation/wind-down')
);
</script>

<style scoped>
.wind-down-banner {
  position: sticky;
  top: calc(var(--vp-nav-height) + 8px);
  z-index: 10;
  margin-bottom: 24px;
  padding: 12px 16px;
  border: 1px solid var(--vp-c-warning-1);
  border-radius: 8px;
  background-color: var(--vp-c-warning-soft);
  color: var(--vp-c-text-1);
  font-size: 14px;
  line-height: 1.5;
}

.wind-down-banner a {
  color: var(--vp-c-warning-1);
  font-weight: 500;
  text-decoration: underline;
}
</style>
