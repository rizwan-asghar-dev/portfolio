<script setup>
import { onMounted, ref } from 'vue';

const sectionRef = ref(null);

const stats = [
  ['2+', 'Years Experience'],
  ['5', 'Featured Projects'],
  ['2', 'Companies'],
  ['1', 'Degree'],
];

const entries = [
  {
    range: 'February 2025 – Present',
    role: 'Laravel Developer',
    company: 'The Right Software, Rawalpindi',
    type: 'current',
    bullets: [
      'Develop and maintain enterprise-grade Laravel applications across finance, e-commerce, and B2B SaaS domains, working directly with international clients to gather requirements and deliver scalable solutions.',
      'Integrate LLMs (DeepSeek, OpenAI, Grok) into real products — including AI-powered question generation and automated answer-sheet grading in GSIMS — and integrate Meta Marketing APIs and Tune.',
      'Built the Reports module and the LMS AI module for GSIMS completely by myself, and worked on its Finance and Profiles modules; built a site-survey app (MyWorld) with real-time location and visit tracking.',
      'Develop and maintain FLOW – ADPLAYON, a multi-tenant B2B SaaS marketing attribution and analytics platform, with conversion tracking, marketing system integrations, and fraud detection.',
      'Work with Docker and CI/CD pipelines, and use Cursor AI to accelerate development.',
    ],
    tags: ['Laravel', 'PHP', 'Vue.js', 'Inertia.js', 'MySQL', 'PostgreSQL', 'Docker', 'REST APIs'],
  },
  {
    range: 'January 2024 – January 2025',
    role: 'Laravel Developer',
    company: 'Isloo Tech, Islamabad',
    type: 'work',
    bullets: [
      'Built ERP modules, including HRM, for Radisson BLU Islamabad, with Stripe payments and Laravel Sanctum authentication.',
      'Implemented real-time event listeners using Pusher for dynamic, interactive UI updates.',
      'Designed and optimized MySQL database schemas, migrations, and seeders.',
      'Built dynamic interfaces with HTML, CSS, JavaScript, and jQuery, and integrated third-party APIs and social media authentication.',
    ],
    tags: ['Laravel', 'PHP', 'MySQL', 'Stripe', 'Laravel Sanctum', 'Pusher', 'JavaScript', 'jQuery'],
  },
  {
    range: '2020 – 2024',
    role: 'BS Computer Science',
    company: 'The Islamia University of Bahawalpur',
    type: 'education',
    bullets: [
      'BS Computer Science, 2020–2024, CGPA 3.71.',
      'Studied software engineering, relational database systems, algorithms, data structures, operating systems, and web technologies.',
    ],
    tags: ['Computer Science', 'Software Engineering', 'Databases'],
  },
];

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible');
          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.1 },
  );

  if (sectionRef.value) {
    sectionRef.value.querySelectorAll('.reveal').forEach((el) => observer.observe(el));
  }
});
</script>

<template>
  <section id="experience" class="timeline section-shell" ref="sectionRef">
    <div class="timeline-header reveal">
      <span class="section-label">Experience</span>
      <h2 class="section-heading">Where I've <em>built &amp; shipped</em></h2>
      <p class="section-subtext">
        2+ years of designing systems and delivering production applications across ERP, SaaS, and e-commerce.
      </p>
    </div>

    <div class="stats-strip reveal">
      <div v-for="[number, label] in stats" :key="label" class="stat-item">
        <span class="stat-number">{{ number }}</span>
        <span class="stat-label">{{ label }}</span>
      </div>
    </div>

    <div class="timeline-track">
      <article
        v-for="entry in entries"
        :key="entry.role + entry.range"
        class="timeline-entry reveal"
        :class="entry.type"
      >
        <span class="timeline-range">{{ entry.range }}</span>
        <span
          v-if="entry.type === 'current' || entry.type === 'education'"
          class="timeline-badge"
          :class="entry.type"
        >
          {{ entry.type === 'current' ? 'Current' : 'Education' }}
        </span>
        <h3 class="timeline-role">{{ entry.role }}</h3>
        <span class="timeline-company">{{ entry.company }}</span>
        <ul class="timeline-bullets">
          <li v-for="bullet in entry.bullets" :key="bullet">{{ bullet }}</li>
        </ul>
        <div class="timeline-tags">
          <span v-for="tag in entry.tags" :key="tag" class="timeline-tag">{{ tag }}</span>
        </div>
      </article>
    </div>
  </section>
</template>
