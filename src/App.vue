<template>
  <router-view />
</template>

<script>
export default {
  name: 'App',
};
</script>

<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; background: #efece6; -webkit-font-smoothing: antialiased; }
img { max-width: 100%; }
button { font: inherit; color: inherit; background: none; border: 0; cursor: pointer; }
section[id] { scroll-margin-top: 72px; }
</style>
