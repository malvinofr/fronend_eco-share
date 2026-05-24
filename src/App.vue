<script setup>
import { RouterView } from 'vue-router'
</script>

<template>
  <div class="app-container">
    <RouterView />
  </div>
</template>

<style>
/* Base styles in main.css */
.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
</style>
