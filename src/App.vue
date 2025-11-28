<script setup lang="ts">
import HeaderApp from './components/HeaderApp.vue';

</script>

<template>
  <div class="layout">
    <HeaderApp />
  </div>
</template>

<style lang="scss" scoped>
.layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  min-width: 100%;
  background: linear-gradient(black 0%, green 100%);
}
</style>
