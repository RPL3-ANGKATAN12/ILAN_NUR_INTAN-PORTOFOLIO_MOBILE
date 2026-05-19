<script setup>
import { RouterLink } from "vue-router";

const skills = [
  "Vue 3",
  "JavaScript",
  "HTML",
  "CSS",
  "Responsive Design",
  "Web Performance",
];
const experience = [
  {
    year: "2024 - Sekarang",
    title: "Front-end Developer",
    company: "Freelance / Personal Project",
    detail:
      "Membangun aplikasi web modern, portofolio, dan dashboard untuk klien dengan Vue 3 dan Vite.",
  },
  {
    year: "2022 - 2024",
    title: "Web Developer",
    company: "Studio Digital",
    detail:
      "Mengembangkan website bisnis dan landing page dengan fokus pada UX, aksesibilitas, dan performa.",
  },
];
</script>

<template>
  <section class="about-page">
    <div class="about-hero">
      <div>
        <p class="eyebrow">Tentang Saya</p>
        <h1>
          Saya adalah developer web yang fokus pada pengalaman pengguna dan
          desain bersih.
        </h1>
        <p>
          Saya suka menciptakan website yang tidak hanya terlihat bagus tetapi
          juga bekerja lancar di semua perangkat.
        </p>
      </div>
      <div class="about-card">
        <p class="card-label">Info Kontak</p>
        <h2>Halo, saya siap membantu proyek Anda.</h2>
        <p>
          Hubungi saya untuk membuat website portofolio, landing page, atau
          aplikasi web yang profesional.
        </p>
        <a href="mailto:halo@domain.com" class="btn btn-primary">Email Saya</a>
      </div>
    </div>

    <section class="section skills-section">
      <div class="section-header">
        <h2>Keahlian Teknologi</h2>
        <p>
          Tools dan bahasa yang saya gunakan untuk membangun website cepat dan
          menarik.
        </p>
      </div>
      <div class="skills-grid">
        <span v-for="skill in skills" :key="skill" class="skill-pill">{{
          skill
        }}</span>
      </div>
    </section>

    <section class="section experience-section">
      <div class="section-header">
        <h2>Pengalaman</h2>
        <p>
          Ringkasan peran dan proyek yang sudah dikerjakan dalam beberapa tahun
          terakhir.
        </p>
      </div>
      <div class="timeline">
        <article
          v-for="item in experience"
          :key="item.title"
          class="timeline-item"
        >
          <span class="timeline-year">{{ item.year }}</span>
          <div>
            <h3>{{ item.title }}</h3>
            <p class="company">{{ item.company }}</p>
            <p>{{ item.detail }}</p>
          </div>
        </article>
      </div>
    </section>

    <section class="section final-cta">
      <h2>Siap bekerja sama?</h2>
      <p>
        Jika Anda ingin membuat website portofolio atau memperkuat kehadiran
        online, saya siap membantu.
      </p>
      <RouterLink to="/project" class="btn btn-secondary"
        >Lihat Proyek</RouterLink
      >
    </section>
  </section>
</template>

<style scoped>
.about-page {
  padding: 2rem 0;
  display: grid;
  gap: 2rem;
}

.about-hero {
  display: grid;
  gap: 1.5rem;
}

@media (min-width: 900px) {
  .about-hero {
    grid-template-columns: 1.4fr 1fr;
    align-items: start;
  }
}

.eyebrow {
  color: #2563eb;
  text-transform: uppercase;
  letter-spacing: 0.16em;
  font-weight: 700;
  margin-bottom: 1rem;
}

.about-hero h1 {
  margin: 0 0 1rem;
  font-size: clamp(2rem, 3vw, 3rem);
  line-height: 1.05;
}

.about-hero p {
  color: rgba(0, 0, 0, 0.72);
  max-width: 46rem;
}

.about-card {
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

.about-card h2 {
  margin: 0 0 1rem;
}

.about-card p {
  line-height: 1.75;
  color: rgba(0, 0, 0, 0.72);
  margin-bottom: 1.5rem;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 1rem;
  margin-top: 1.5rem;
}

.skill-pill {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.85rem 1rem;
  border-radius: 999px;
  background: rgba(37, 99, 235, 0.1);
  color: #2563eb;
  font-weight: 600;
}

.timeline {
  display: grid;
  gap: 1rem;
  margin-top: 1.5rem;
}

.timeline-item {
  display: grid;
  gap: 0.75rem;
  padding: 1.5rem;
  border: 1px solid var(--color-border);
  border-radius: 20px;
  background: white;
}

.timeline-year {
  display: inline-flex;
  padding: 0.55rem 0.95rem;
  background: rgba(37, 99, 235, 0.08);
  border-radius: 999px;
  font-size: 0.9rem;
  color: #2563eb;
  font-weight: 600;
}

.timeline-item h3 {
  margin: 0;
}

.company {
  color: rgba(0, 0, 0, 0.68);
  margin-bottom: 0.75rem;
}

.final-cta {
  background: rgba(37, 99, 235, 0.08);
  border-radius: 24px;
  padding: 2rem;
  display: grid;
  gap: 1rem;
}

.final-cta h2 {
  margin: 0;
}

.final-cta p {
  margin: 0;
  color: rgba(0, 0, 0, 0.72);
  max-width: 60rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 999px;
  padding: 0.9rem 1.6rem;
  font-weight: 600;
  text-decoration: none;
}

.btn-primary {
  background: #2563eb;
  color: white;
}

.btn-secondary {
  background: rgba(37, 99, 235, 0.1);
  color: #2563eb;
}

.btn:hover {
  filter: brightness(0.95);
}
</style>
