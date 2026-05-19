<script setup>
import { RouterLink } from "vue-router";

const projects = [
  {
    title: "Website Brand Modern",
    description:
      "Landing page perusahaan dengan identitas visual yang kuat, desain responsif, dan tata letak yang menarik.",
    tags: ["Branding", "Responsive", "SEO"],
    link: "#",
  },
  {
    title: "Dashboard Interaktif",
    description:
      "Aplikasi dashboard yang merangkum data penting dengan visualisasi bersih dan sistem navigasi yang mudah.",
    tags: ["Dashboard", "Data", "UX"],
    link: "#",
  },
  {
    title: "Portofolio Pribadi",
    description:
      "Website personal untuk menampilkan karya, pengalaman, dan kontak pro secara profesional.",
    tags: ["Vue", "Vite", "Portfolio"],
    link: "#",
  },
];
</script>

<template>
  <section class="project-page">
    <div class="page-header">
      <p class="eyebrow">Project Portfolio</p>
      <h1>Proyek Terbaru</h1>
      <p>
        Setiap proyek dibuat untuk memberikan hasil berkualitas dengan fokus
        pada desain, performa, dan kemudahan penggunaan.
      </p>
    </div>

    <div class="projects-grid">
      <article
        v-for="project in projects"
        :key="project.title"
        class="project-card"
      >
        <div>
          <h2>{{ project.title }}</h2>
          <p>{{ project.description }}</p>
        </div>
        <div class="project-footer">
          <div class="tags">
            <span v-for="tag in project.tags" :key="tag">{{ tag }}</span>
          </div>
          <a :href="project.link" class="project-link">Lihat detail</a>
        </div>
      </article>
    </div>

    <div class="project-footer-cta">
      <p>
        Ingin membuat proyek serupa untuk bisnis atau brand Anda?
        <RouterLink to="/about">Mari kita bicarakan.</RouterLink>
      </p>
    </div>
  </section>
</template>

<style scoped>
.project-page {
  min-height: calc(100vh - 5rem);
  padding: 2rem 0;
}

.page-header {
  max-width: 760px;
  margin-bottom: 2rem;
}

.eyebrow {
  color: #2563eb;
  text-transform: uppercase;
  letter-spacing: 0.16em;
  font-weight: 700;
  margin-bottom: 0.9rem;
}

.page-header h1 {
  margin: 0 0 1rem;
  font-size: clamp(2.2rem, 3vw, 3rem);
}

.page-header p {
  color: rgba(0, 0, 0, 0.72);
  line-height: 1.75;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.5rem;
}

.project-card {
  background: white;
  border: 1px solid var(--color-border);
  border-radius: 24px;
  padding: 1.75rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 1.5rem;
  box-shadow: 0 16px 40px rgba(15, 23, 42, 0.05);
}

.project-card h2 {
  font-size: 1.3rem;
  margin-bottom: 0.9rem;
}

.project-card p {
  color: rgba(0, 0, 0, 0.72);
  line-height: 1.75;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 0.75rem;
}

.tags span {
  background: rgba(37, 99, 235, 0.1);
  color: #2563eb;
  border-radius: 999px;
  padding: 0.45rem 0.75rem;
  font-size: 0.9rem;
}

.project-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
}

.project-link {
  color: #2563eb;
  font-weight: 600;
}

.project-footer-cta {
  margin-top: 2rem;
  padding: 1.5rem;
  border-radius: 24px;
  background: rgba(37, 99, 235, 0.08);
}

.project-footer-cta p {
  margin: 0;
  color: rgba(0, 0, 0, 0.72);
}

.project-footer-cta a {
  color: #2563eb;
  font-weight: 600;
}
</style>
