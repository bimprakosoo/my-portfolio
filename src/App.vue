<template>
  <v-app>
    <v-main>
      <router-view/>
    </v-main>
  </v-app>
</template>

<script>

export default {
  name: 'App',

  data: () => ({
    //
  }),
}
</script>

<style>
html { scroll-behavior: smooth; background: #efece6; }
section[id] { scroll-margin-top: 72px; }
</style>
