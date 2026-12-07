<script setup>
import { computed, onMounted, onBeforeUnmount, ref } from 'vue';
import { useHead } from '@vueuse/head';
import NavBar from './components/NavBar.vue';
import HeroSection from './components/HeroSection.vue';
import AboutSection from './components/AboutSection.vue';
import ProcessSection from './components/ProcessSection.vue';
import ProjectsSection from './components/ProjectsSection.vue';
import SkillsSection from './components/SkillsSection.vue';
import TimelineSection from './components/TimelineSection.vue';
import ContactSection from './components/ContactSection.vue';
import PreLoader from './components/PreLoader.vue';

const siteUrl = 'https://rizwan-asghar-dev.github.io/portfolio/';
const profileImage = `${siteUrl}profile-pic-nobg.png`;
const cvUrl = `${siteUrl}muhammad-rizwan-developer.pdf`;
const githubUrl = 'https://github.com/rizwan-asghar-dev';
const linkedInUrl = 'https://www.linkedin.com/in/m-rizwan-php-laravel-dev/';
const description =
  'Muhammad Rizwan — Full-Stack Laravel Developer building ERP and B2B SaaS systems. 2+ years building ERP modules, B2B SaaS products, and AI-integrated web applications.';

const sectionMeta = {
  '#home': {
    title: 'Muhammad Rizwan — Full Stack Developer',
    description,
  },
  '#about': {
    title: 'About — Muhammad Rizwan',
    description: 'Engineering philosophy and approach of Muhammad Rizwan, Full-Stack Laravel Developer building ERP and B2B SaaS systems.',
  },
  '#process': {
    title: 'Process — How I Work | Muhammad Rizwan',
    description: 'My development process: Understand, Architect, Build, Maintain. A disciplined approach to shipping production-ready web applications.',
  },
  '#projects': {
    title: 'Projects — Muhammad Rizwan',
    description: 'Selected production projects: Radisson BLU Islamabad ERP, GSIMS school management, MyWorld site surveys, Interapptive news platform, and FLOW marketing analytics — built with Laravel, Vue.js, and MySQL.',
  },
  '#skills': {
    title: 'Skills — Muhammad Rizwan',
    description: 'Technical skills: Laravel, PHP, Vue.js, Inertia.js, MySQL, PostgreSQL, Stripe Integration, REST APIs, Docker, and Git.',
  },
  '#experience': {
    title: 'Experience — Muhammad Rizwan',
    description: '2+ years of professional full stack development across The Right Software and Isloo Tech.',
  },
  '#contact': {
    title: 'Contact — Muhammad Rizwan',
    description: 'Get in touch with Muhammad Rizwan for Laravel / ERP Developer roles — Laravel, Vue.js, Inertia.js, ERP, and B2B SaaS.',
  },
};

const currentHash = ref(typeof window === 'undefined' ? '#home' : window.location.hash || '#home');
const activeMeta = computed(() => sectionMeta[currentHash.value] || sectionMeta['#home']);

function updateHash() {
  currentHash.value = window.location.hash || '#home';
}

onMounted(() => {
  window.addEventListener('hashchange', updateHash);
});

onBeforeUnmount(() => {
  window.removeEventListener('hashchange', updateHash);
});

useHead(
  computed(() => ({
    title: activeMeta.value.title,
    meta: [
      { name: 'description', content: activeMeta.value.description },
      { name: 'author', content: 'Muhammad Rizwan' },
      { name: 'robots', content: 'index, follow, max-image-preview:large' },
      { name: 'googlebot', content: 'index, follow, max-image-preview:large' },
      { property: 'og:type', content: 'profile' },
      { property: 'og:site_name', content: 'Muhammad Rizwan — Full Stack Developer' },
      { property: 'og:title', content: activeMeta.value.title },
      { property: 'og:description', content: activeMeta.value.description },
      { property: 'og:url', content: siteUrl },
      { property: 'og:image', content: profileImage },
      { property: 'og:image:alt', content: 'Muhammad Rizwan — Full Stack Developer' },
      { property: 'profile:first_name', content: 'Muhammad' },
      { property: 'profile:last_name', content: 'Rizwan' },
      { name: 'twitter:card', content: 'summary_large_image' },
      { name: 'twitter:title', content: activeMeta.value.title },
      { name: 'twitter:description', content: activeMeta.value.description },
      { name: 'twitter:image', content: profileImage },
      { name: 'twitter:image:alt', content: 'Muhammad Rizwan — Full Stack Developer' },
    ],
    link: [
      { rel: 'canonical', href: siteUrl },
      { rel: 'me', href: githubUrl },
      { rel: 'me', href: linkedInUrl },
      { rel: 'author', href: linkedInUrl },
    ],
    script: [
      {
        type: 'application/ld+json',
        children: JSON.stringify({
          '@context': 'https://schema.org',
          '@type': 'Person',
          '@id': `${siteUrl}#muhammad-rizwan`,
          name: 'Muhammad Rizwan',
          givenName: 'Muhammad',
          familyName: 'Rizwan',
          jobTitle: 'Full Stack Developer',
          url: siteUrl,
          image: profileImage,
          email: 'mailto:rizwandnp266@gmail.com',
          description,
          knowsAbout: [
            'Laravel', 'PHP', 'Vue.js', 'Inertia.js',
            'REST APIs', 'MySQL', 'PostgreSQL', 'Stripe', 'Docker',
            'Enterprise Resource Planning (ERP)', 'Artificial Intelligence (AI)',
          ],
          sameAs: [githubUrl, linkedInUrl, siteUrl],
          mainEntityOfPage: siteUrl,
          hasCredential: {
            '@type': 'CreativeWork',
            name: 'Muhammad Rizwan CV',
            url: cvUrl,
          },
        }),
      },
      {
        type: 'application/ld+json',
        children: JSON.stringify({
          '@context': 'https://schema.org',
          '@type': 'WebSite',
          '@id': `${siteUrl}#website`,
          name: 'Muhammad Rizwan — Full Stack Developer',
          url: siteUrl,
          description,
          publisher: {
            '@id': `${siteUrl}#muhammad-rizwan`,
          },
        }),
      },
    ],
  })),
);
</script>

<template>
  <PreLoader />
  <a href="#home" class="skip-link">Skip to content</a>
  <NavBar />
  <main id="main-content">
    <HeroSection />
    <AboutSection />
    <ProcessSection />
    <ProjectsSection />
    <SkillsSection />
    <TimelineSection />
    <ContactSection />
  </main>
  <footer class="site-footer">
    <a href="#home" class="footer-logo">Muhammad Rizwan</a>
    <div class="footer-links">
      <a href="https://github.com/rizwan-asghar-dev" target="_blank" rel="noreferrer">GitHub</a>
      <a href="https://www.linkedin.com/in/m-rizwan-php-laravel-dev/" target="_blank" rel="noreferrer">LinkedIn</a>
    </div>
    <span class="footer-copy">&copy; 2026 Muhammad Rizwan. All rights reserved.</span>
  </footer>
</template>
