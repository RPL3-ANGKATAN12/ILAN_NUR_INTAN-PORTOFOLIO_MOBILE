<script setup>
import { RouterLink } from "vue-router";
</script>

<template>
  <header>
    <div class="brand">
      <img src="@/assets/logo.svg" alt="Logo" />
      <div>
        <span class="brand-title">Portfolio</span>
        <small>Web Developer</small>
      </div>
    </div>

    <nav class="menu">
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/project">Project</RouterLink>
      <RouterLink to="/about">About</RouterLink>
    </nav>
  </header>
</template>

<style scoped>
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 1.2rem 1.5rem;
  background: var(--color-background);
  border-bottom: 1px solid var(--color-border);
  position: sticky;
  top: 0;
  z-index: 10;
}

.brand {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.brand img {
  width: 44px;
  height: auto;
}

.brand-title {
  display: block;
  font-weight: 700;
}

.brand small {
  display: block;
  color: rgba(0, 0, 0, 0.6);
}

.menu {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.menu a {
  color: var(--color-text);
  text-decoration: none;
  font-weight: 600;
  padding: 0.35rem 0.6rem;
  border-radius: 0.5rem;
  transition:
    color 0.2s ease,
    background 0.2s ease;
}

.menu a.router-link-active {
  color: #2563eb;
  background: rgba(37, 99, 235, 0.08);
}
</style>
