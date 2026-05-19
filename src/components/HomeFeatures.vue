<script setup>
const skills = [
  "Vue 3",
  "JavaScript",
  "HTML & CSS",
  "Responsive Design",
  "UI/UX",
  "Web Performance",
];
const projects = [
  {
    title: "Website Perusahaan",
    description:
      "Landing page profesional dengan struktur konten yang jelas dan desain responsif untuk meningkatkan kepercayaan pelanggan.",
    tags: ["Vue", "Responsive", "Marketing"],
  },
  {
    title: "Dashboard Analitik",
    description:
      "Dasbor interaktif untuk memvisualisasikan data dengan cepat dan membantu pengambilan keputusan secara real-time.",
    tags: ["Dashboard", "Data", "UX"],
  },
  {
    title: "Aplikasi Portofolio",
    description:
      "Portofolio digital yang cepat, modern, dan mudah dikustom untuk menampilkan karya terbaik Anda.",
    tags: ["Vue 3", "SPA", "Design"],
  },
];
</script>

<template>
  <section class="section intro">
    <div class="section-header">
      <h2>Kenapa memilih saya</h2>
      <p>
        Saya fokus pada hasil yang cepat, mudah digunakan, dan tampil menarik di
        setiap perangkat.
      </p>
    </div>

    <div class="cards-grid">
      <article class="info-card">
        <h3>Solusi yang jelas</h3>
        <p>
          Desain dibuat untuk membantu pengunjung memahami pesan Anda dengan
          cepat dan mudah.
        </p>
      </article>
      <article class="info-card">
        <h3>Pengalaman pengguna</h3>
        <p>
          Setiap bagian disusun agar interaksi terasa natural dan nyaman di
          layar desktop maupun seluler.
        </p>
      </article>
      <article class="info-card">
        <h3>Hasil profesional</h3>
        <p>
          Website ramping dengan fokus pada kualitas visual, performa, dan kata
          kunci merek Anda.
        </p>
      </article>
    </div>

    <section class="section skills">
      <div class="section-header">
        <h2>Keahlian Utama</h2>
      </div>
      <div class="skills-grid">
        <span v-for="skill in skills" :key="skill" class="skill-pill">{{
          skill
        }}</span>
      </div>
    </section>

    <section class="section work-preview">
      <div class="section-header">
        <h2>Proyek Pilihan</h2>
        <p>
          Contoh proyek yang menunjukkan kemampuan desain, pembangunan, dan
          fungsionalitas website.
        </p>
      </div>

      <div class="projects-grid">
        <article
          v-for="project in projects"
          :key="project.title"
          class="project-card"
        >
          <h3>{{ project.title }}</h3>
          <p>{{ project.description }}</p>
          <div class="tags">
            <span v-for="tag in project.tags" :key="tag">{{ tag }}</span>
          </div>
        </article>
      </div>
    </section>
  </section>
</template>

<style scoped>
.section {
  padding: 2rem 0;
}

.section-header h2 {
  margin-bottom: 0.5rem;
}

.section-header p {
  max-width: 40rem;
  color: rgba(0, 0, 0, 0.72);
}

.cards-grid,
.skills-grid,
.projects-grid {
  display: grid;
  gap: 1.25rem;
}

.cards-grid {
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  margin-top: 1.5rem;
}

.info-card {
  border: 1px solid var(--color-border);
  border-radius: 22px;
  padding: 1.5rem;
  background: white;
}

.info-card h3 {
  margin-bottom: 0.75rem;
}

.skills-grid {
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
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

.work-preview .projects-grid {
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  margin-top: 1.75rem;
}

.project-card {
  border: 1px solid var(--color-border);
  border-radius: 22px;
  padding: 1.5rem;
  background: white;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.project-card h3 {
  margin: 0;
}

.project-card p {
  color: rgba(0, 0, 0, 0.7);
  line-height: 1.75;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tags span {
  background: rgba(37, 99, 235, 0.1);
  color: #2563eb;
  border-radius: 999px;
  padding: 0.5rem 0.8rem;
  font-size: 0.9rem;
}
</style>
