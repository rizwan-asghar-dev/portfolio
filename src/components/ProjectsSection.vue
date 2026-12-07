<script setup>
import { onMounted, ref } from 'vue';
import ProjectCaseStudyModal from './ProjectCaseStudyModal.vue';

const sectionRef = ref(null);

const activeModalProject = ref(null);
const isModalOpen = ref(false);

function openCaseStudy(proj) {
  activeModalProject.value = proj;
  isModalOpen.value = true;
}

function closeCaseStudy() {
  isModalOpen.value = false;
  activeModalProject.value = null;
}

const projects = [
  {
    id: 'radisson-erp',
    title: 'Radisson BLU Islamabad – Custom ERP Platform',
    number: '01',
    category: 'ERP System',
    tagline: 'Custom ERP platform for Radisson BLU Islamabad — HRM, payments, and operations',
    url: 'https://radissonbluislamabad.com/',
    overview:
      'Radisson BLU Islamabad – Custom ERP Platform is an enterprise resource planning system built for the hotel, covering HRM and core business operations with secure payments and API authentication.',
    productWorkflow:
      'Staff and managers use the ERP to run HR and operational workflows, while Stripe handles payments and Laravel Sanctum secures API access for SPA and mobile integrations.',
    problem:
      'The hotel needed a custom ERP system that matched its own HR and operational workflows, instead of a generic off-the-shelf system.',
    solution:
      'Built a custom Laravel ERP with HRM modules, Stripe payment gateway integration, and Laravel Sanctum API authentication, with optimized MySQL schemas, migrations, and seeders.',
    myContribution:
      'Built ERP modules including HRM for Radisson BLU Islamabad, integrated Stripe payments, and implemented Laravel Sanctum authentication for SPA and mobile integrations.',
    features: [
      'HRM Module & Employee Management',
      'Stripe Payment Gateway Integration',
      'Laravel Sanctum API Authentication',
      'Optimized MySQL Database Schemas',
      'Custom Business Workflows'
    ],
    stackGrouped: {
      'Backend': ['Laravel', 'PHP'],
      'Database': ['MySQL'],
      'Integrations': ['Stripe', 'Laravel Sanctum']
    },
    stack: ['Laravel', 'PHP', 'MySQL', 'Stripe', 'Laravel Sanctum'],
    gallery: []
  },
  {
    id: 'gsims',
    title: 'GoMobile SIMS (GSIMS) — School Information Management System',
    number: '02',
    category: 'Education SaaS',
    tagline: 'School management system — Reports and LMS AI modules built end-to-end',
    url: 'https://gsims.tech/login',
    overview:
      'GoMobile SIMS (GSIMS) is a comprehensive Laravel-based school management platform covering student management, examinations, academics, and finance, with an LMS and CBA modules.',
    productWorkflow:
      'Schools manage students, examinations, academics, and finance in one platform. Teachers and staff use the Reports module for scores, report cards, broadsheets, and transcripts, and the LMS AI module for AI-powered question generation and automated answer-sheet grading.',
    problem:
      'Schools needed one system to run student management, examinations, academics, and finance — with reports and AI-assisted learning tools that actually fit how schools work.',
    solution:
      'Maintained and enhanced the Laravel platform by building new features and reports across student management, examinations, academics, and finance, and implemented AI-powered question generation and automated answer-sheet grading using DeepSeek AI, OpenAI ChatGPT, and Grok.',
    myContribution:
      'Built the Reports module and the LMS AI module completely by myself, and also worked on the Finance and Profiles modules, using Laravel, jQuery, JavaScript, and AI API implementation.',
    features: [
      'Reports Module — Scores, Report Cards, Broadsheets, Transcripts',
      'LMS AI Module — AI Question Generation & Automated Answer-Sheet Grading',
      'Student, Examination & Academic Management',
      'Finance Module',
      'AI Integration — DeepSeek, OpenAI ChatGPT, Grok'
    ],
    stackGrouped: {
      'Backend': ['Laravel', 'PHP'],
      'Frontend': ['jQuery', 'JavaScript'],
      'Database': ['MySQL'],
      'AI': ['DeepSeek', 'OpenAI', 'Grok']
    },
    stack: ['Laravel', 'jQuery', 'JavaScript', 'MySQL', 'AI Integration'],
    gallery: []
  },
  {
    id: 'myworld',
    title: 'MyWorld — Site Survey Application',
    number: '03',
    category: 'Field Force SaaS',
    tagline: 'B2B field force management and survey platform with live location tracking',
    url: 'https://myworldapp.it/login',
    overview:
      'MyWorld is a B2B field force management and survey platform for managing companies, users, destinations, schedules, and custom surveys, with location tracking and route monitoring.',
    productWorkflow:
      'Companies manage users, destinations, schedules, and custom surveys. Field teams carry out site surveys on location, and managers follow their visits and routes live, with survey and field-visit analytics.',
    problem:
      'Field force operations needed one platform to run companies, users, destinations, schedules, and surveys — with real-time visibility of where field teams are and what they surveyed.',
    solution:
      'Developed a B2B field force management and survey platform with Google Maps and Firebase integrations for location tracking and route monitoring, along with comprehensive survey and field-visit analytics.',
    myContribution:
      'Developed the survey application: B2B field force management for companies, users, destinations, schedules, and custom surveys, with Google Maps and Firebase location tracking and route monitoring.',
    features: [
      'Companies, Users, Destinations & Schedules Management',
      'Custom Surveys & Field-Visit Analytics',
      'Real-Time Location Tracking (Google Maps)',
      'Route Monitoring (Firebase)',
      'B2B Field Force Management'
    ],
    stackGrouped: {
      'Backend': ['Laravel', 'PHP'],
      'Frontend': ['Vue.js', 'JavaScript'],
      'Integrations': ['Google Maps', 'Firebase']
    },
    stack: ['Laravel', 'Vue.js', 'Google Maps', 'Firebase', 'REST APIs'],
    gallery: []
  },
  {
    id: 'interapptive',
    title: 'Interapptive — News Platform Redesign',
    number: '04',
    category: 'News Platform',
    tagline: '16-module news platform redesign — Laravel, Inertia.js, and Vue',
    url: 'https://redesign.interapptive.news/',
    overview:
      'Interapptive is a large-scale news platform redesign with 16 modules, rebuilt with a modular Laravel backend and a Vue frontend.',
    productWorkflow:
      'Editors and readers use the redesigned news platform across its 16 modules, with new features added, bugs fixed, and ongoing maintenance keeping the Laravel backend and Vue frontend working together smoothly.',
    problem:
      'A large-scale news product needed a redesign across 16 modules, with a clean, modular structure between the backend and the frontend.',
    solution:
      'Contributed to the large-scale product with 16 modules using Laravel, Inertia.js, and Vue (Composition API), developing new features, fixing bugs, and handling ongoing maintenance across backend and frontend.',
    myContribution:
      'Developed new features, fixed bugs, and handled ongoing maintenance across backend and frontend, ensuring smooth integration and modular structure between the Laravel backend and Vue frontend.',
    features: [
      '16-Module News Platform Redesign',
      'Modular Laravel Backend & Vue Frontend',
      'New Features & Ongoing Maintenance',
      'Inertia.js Integration',
      'Vue Composition API'
    ],
    stackGrouped: {
      'Backend': ['Laravel', 'PHP'],
      'Frontend': ['Vue.js', 'Inertia.js'],
      'Database': ['MySQL']
    },
    stack: ['Laravel', 'Inertia.js', 'Vue.js', 'MySQL', 'REST APIs'],
    gallery: []
  },
  {
    id: 'flow-adplayon',
    title: 'FLOW – ADPLAYON',
    number: '05',
    category: 'B2B SaaS / Marketing Analytics',
    tagline: 'Multi-tenant B2B SaaS marketing attribution and analytics platform',
    url: 'https://flow.adplayon.com/',
    overview:
      'FLOW – ADPLAYON is a multi-tenant B2B SaaS marketing attribution and analytics platform, with conversion tracking, marketing system integrations, and fraud detection.',
    productWorkflow:
      'Marketing teams track conversions, connect their marketing systems, and review attribution and analytics across tenants, while fraud detection flags suspicious activity and performance is optimized.',
    problem:
      'B2B marketers needed one multi-tenant platform to attribute conversions correctly, connect marketing systems, and detect fraud — without juggling separate tools.',
    solution:
      'Developed and maintained the multi-tenant platform by implementing conversion tracking, integrating marketing systems, building fraud detection capabilities, and optimizing platform performance.',
    myContribution:
      'Implemented conversion tracking, integrated marketing systems, built fraud detection capabilities, and optimized platform performance.',
    features: [
      'Multi-Tenant B2B SaaS Architecture',
      'Conversion Tracking & Marketing Attribution',
      'Marketing System Integrations',
      'Fraud Detection',
      'Performance Optimization'
    ],
    stackGrouped: {
      'Backend': ['Laravel', 'PHP'],
      'Database': ['MySQL', 'PostgreSQL'],
      'Features': ['Conversion Tracking', 'Fraud Detection', 'Analytics']
    },
    stack: ['Laravel', 'MySQL', 'PostgreSQL', 'REST APIs', 'Docker'],
    gallery: []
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
  <section id="projects" class="projects section-shell" ref="sectionRef">
    <div class="projects-header reveal">
      <span class="section-label">Selected Work</span>
      <h2 class="section-heading">Featured <em>case studies</em></h2>
      <p class="section-subtext">
        Production applications spanning ERP, education, field force, news, and marketing analytics — built with Laravel, Vue.js, and MySQL.
      </p>
    </div>

    <div class="project-list">
      <article
        v-for="(project, index) in projects"
        :key="project.id || project.title"
        class="project-item reveal"
        :class="{ alt: index % 2 === 1 }"
      >
        <div v-if="project.thumbnail" class="project-visual" @click="openCaseStudy(project)" role="button" tabindex="0">
          <img
            :src="project.thumbnail"
            :alt="`${project.title} — project preview`"
            loading="lazy"
            width="560"
            height="350"
          />
          <div class="project-visual-overlay">
            <span>View Full Case Study →</span>
          </div>
        </div>

        <div class="project-content">
          <div class="project-header-row">
            <span class="project-number">Project {{ project.number }}</span>
            <span class="pill pill-secondary">{{ project.category }}</span>
          </div>

          <h3 class="project-name">{{ project.title }}</h3>
          <p class="project-tagline-text">{{ project.tagline }}</p>

          <div class="project-story">
            <div>
              <span class="project-story-label">The Problem</span>
              <p class="project-story-text">{{ project.problem }}</p>
            </div>
            <div>
              <span class="project-story-label">Technical Solution</span>
              <p class="project-story-text">{{ project.solution || project.decisions }}</p>
            </div>
          </div>

          <div class="project-stack">
            <span v-for="tech in project.stack" :key="tech" class="pill pill-muted">{{ tech }}</span>
          </div>

          <div class="project-links">
            <button class="btn btn-primary btn-sm" @click="openCaseStudy(project)">
              View Case Study
            </button>
            <a
              v-if="project.url && project.url !== '#'"
              :href="project.url"
              target="_blank"
              rel="noreferrer"
              class="project-link"
              aria-label="View live website"
            >
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>
              Live Website
            </a>
            <a
              v-if="project.github"
              :href="project.github"
              target="_blank"
              rel="noreferrer"
              class="project-link"
              aria-label="View source code"
            >
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"/></svg>
              Source
            </a>
          </div>
        </div>
      </article>
    </div>

    <ProjectCaseStudyModal
      :is-open="isModalOpen"
      :project="activeModalProject"
      @close="closeCaseStudy"
    />
  </section>
</template>

<style scoped>
.project-visual {
  position: relative;
  cursor: pointer;
}

.project-visual-overlay {
  position: absolute;
  inset: 0;
  background: rgba(194, 96, 62, 0.85);
  display: grid;
  place-items: center;
  color: #fff;
  font-weight: 700;
  font-size: 0.95rem;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.project-visual:hover .project-visual-overlay {
  opacity: 1;
}

.project-header-row {
  display: flex;
  align-items: center;
  gap: 12px;
}

.project-tagline-text {
  font-size: 1.05rem;
  font-weight: 600;
  color: var(--primary);
  margin-top: -4px;
}

.btn-sm {
  min-height: 38px;
  padding: 0 16px;
  font-size: 0.85rem;
}
</style>
