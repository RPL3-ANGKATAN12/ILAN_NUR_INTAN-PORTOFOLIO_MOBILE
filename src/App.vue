<script setup>
import { RouterView } from "vue-router";
import NavBar from "./components/NavBar.vue";
import AppFooter from "./components/AppFooter.vue";
</script>

<template>
  <div id="app">
    <NavBar />

    <main>
      <RouterView />
    </main>

    <AppFooter />
  </div>
</template>

<style scoped>
#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--color-background-soft);
}

main {
  flex: 1;
  padding: 2rem 1.5rem;
  width: min(1180px, 100%);
  margin: 0 auto;
}
</style>
