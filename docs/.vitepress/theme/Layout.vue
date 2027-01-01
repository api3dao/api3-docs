<template>
  <DefaultTheme.Layout>
    <template #doc-before>
      <WindDownBanner />
    </template>
  </DefaultTheme.Layout>
</template>

<script setup>
import DefaultTheme from 'vitepress/theme';
import WindDownBanner from '../../_components/WindDownBanner.vue';
</script>
