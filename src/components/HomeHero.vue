<script setup>
import { RouterLink } from "vue-router";
</script>

<template>
  <section class="hero">
    <div class="hero-copy">
      <p class="eyebrow">Web Developer</p>
      <h1>Hai! Saya membangun website portofolio yang modern dan responsif.</h1>
      <p>
        Saya membantu merealisasikan identitas online Anda dengan pengalaman
        pengguna yang halus dan tampilan profesional.
      </p>
      <div class="hero-actions">
        <RouterLink to="/project" class="btn btn-primary"
          >Lihat Proyek</RouterLink
        >
        <RouterLink to="/about" class="btn btn-secondary"
          >Tentang Saya</RouterLink
        >
      </div>
    </div>

    <div class="hero-card">
      <p class="card-label">Proyek unggulan</p>
      <h2>Portofolio Digital</h2>
      <p>
        Contoh website portofolio dengan desain bersih, navigasi intuitif, dan
        pengalaman yang cocok untuk personal maupun bisnis.
      </p>
      <ul class="hero-meta">
        <li>Fast-loading</li>
        <li>Responsive</li>
        <li>Modern UI</li>
      </ul>
    </div>
  </section>
</template>

<style scoped>
.hero {
  display: grid;
  gap: 2rem;
  padding: 2rem 0;
}

@media (min-width: 900px) {
  .hero {
    grid-template-columns: 1.3fr 1fr;
    align-items: center;
  }
}

.eyebrow {
  color: #2563eb;
  text-transform: uppercase;
  letter-spacing: 0.16em;
  font-weight: 700;
  margin-bottom: 1rem;
}

.hero-copy h1 {
  font-size: clamp(2.5rem, 3vw, 3.5rem);
  line-height: 1.05;
  margin: 0 0 1.25rem;
}

.hero-copy p {
  max-width: 42rem;
  color: rgba(0, 0, 0, 0.75);
  margin-bottom: 1.75rem;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 999px;
  padding: 0.9rem 1.6rem;
  font-weight: 600;
  transition:
    transform 0.2s ease,
    background 0.2s ease;
}

.btn:hover {
  transform: translateY(-1px);
}

.btn-primary {
  background: #2563eb;
  color: white;
}

.btn-secondary {
  background: rgba(37, 99, 235, 0.1);
  color: #2563eb;
}

.hero-card {
  background: white;
  border: 1px solid var(--color-border);
  border-radius: 24px;
  padding: 2rem;
  box-shadow: 0 20px 50px rgba(15, 23, 42, 0.05);
}

.card-label {
  text-transform: uppercase;
  font-size: 0.85rem;
  letter-spacing: 0.12em;
  color: #2563eb;
  margin-bottom: 0.75rem;
}

.hero-card h2 {
  margin: 0 0 1rem;
}

.hero-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-top: 1.5rem;
  list-style: none;
  padding: 0;
}

.hero-meta li {
  background: rgba(37, 99, 235, 0.08);
  border-radius: 999px;
  padding: 0.55rem 0.95rem;
  font-size: 0.95rem;
  color: #2563eb;
}
</style>
