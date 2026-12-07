<script setup>
import { onMounted, ref } from 'vue';

const sectionRef = ref(null);

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.querySelectorAll('.reveal').forEach((el) => el.classList.add('is-visible'));
          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.15 },
  );
  if (sectionRef.value) observer.observe(sectionRef.value);
});
</script>

<template>
  <section id="about" class="about section-shell" ref="sectionRef">
    <div class="about-grid">
      <div class="reveal">
        <span class="section-label">About</span>
        <h2 class="section-heading">How I think about <em>building software</em></h2>
      </div>

      <div class="about-text reveal reveal-delay-1">
        <p>
          As a full-stack Laravel developer, I build ERP and B2B SaaS systems that businesses
          rely on every day. I take complex business requirements — finance, HR, school
          management, field surveys, marketing analytics — and turn them into reliable,
          maintainable software with clean database design, secure APIs, and clear workflows.
        </p>
        <p>
          My technical foundation centers around <strong>Laravel and PHP</strong> on the backend, complemented by <strong>Vue.js and Inertia.js</strong> on the frontend, with <strong>MySQL and PostgreSQL</strong> powering data layers. I build ERP modules including HRM, integrate Stripe payments and Laravel Sanctum authentication, and integrate LLMs (DeepSeek, OpenAI, Grok) into real products — including the Reports and LMS AI modules for a school management system, a site-survey app, and a 16-module news platform redesign.
        </p>
      </div>

      <div class="about-highlight reveal reveal-delay-2">
        I don't ship throwaway prototypes. I build reliable production platforms that businesses can run on.
      </div>
    </div>
  </section>
</template>
