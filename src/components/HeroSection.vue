<script setup>
import { onMounted } from 'vue';
import gsap from 'gsap';

const base = import.meta.env.BASE_URL;

function scrollToWork() {
  document.getElementById('projects')?.scrollIntoView({ behavior: 'smooth' });
}

function scrollToContact() {
  document.getElementById('contact')?.scrollIntoView({ behavior: 'smooth' });
}

onMounted(() => {
  const tl = gsap.timeline({ defaults: { ease: 'power3.out' } });

  tl.fromTo(
    '.hero-name',
    { clipPath: 'inset(0 100% 0 0)', opacity: 0 },
    { clipPath: 'inset(0 0% 0 0)', opacity: 1, duration: 0.8 },
  )
    .from('.hero-tagline', { opacity: 0, y: 20, duration: 0.5 }, '-=0.3')
    .from('.hero-meta', { opacity: 0, y: 16, duration: 0.4 }, '-=0.2')
    .from('.hero-actions .btn', { opacity: 0, y: 16, duration: 0.4, stagger: 0.1 }, '-=0.1')
    .from('.hero-photo-wrapper', { opacity: 0, scale: 0.92, duration: 0.8 }, '-=0.5')
    .from('.hero-badge-float', { opacity: 0, y: 20, duration: 0.5 }, '-=0.3');
});
</script>

<template>
  <section id="home" class="hero section-shell">
    <div class="hero-content">
      <h1 class="hero-name">Muhammad<br />Rizwan</h1>
      <p class="hero-tagline">
        Full-Stack Laravel Developer building ERP and B2B SaaS systems — ERP modules,
        school management, site-survey apps, and AI-integrated products with Laravel,
        Vue.js, Inertia.js, and Docker.
      </p>
      <div class="hero-meta">
        <span>Full-Stack Laravel Developer</span>
        <span class="hero-meta-dot"></span>
        <span>2+ Years Experience</span>
        <span class="hero-meta-dot"></span>
        <span>ERP &amp; B2B SaaS</span>
      </div>
      <div class="hero-actions">
        <button class="btn btn-primary" @click="scrollToWork">See My Work</button>
        <a class="btn btn-outline" :href="`${base}muhammad-rizwan-developer.pdf`" download="Muhammad-Rizwan-CV.pdf">Download CV</a>
        <button class="btn btn-outline" @click="scrollToContact">Get in Touch</button>
      </div>
    </div>

    <div class="hero-photo">
      <div class="hero-photo-wrapper">
        <div class="hero-photo-bg-glow"></div>
        <figure class="hero-photo-frame">
          <img
            :src="`${base}profile-pic-nobg.png`"
            alt="Muhammad Rizwan — Full-Stack Laravel Developer"
            width="360"
            height="450"
            loading="eager"
            fetchpriority="high"
          />
        </figure>
        <div class="hero-badge-float">
          <span class="hero-badge-dot"></span>
          <span class="hero-badge-text">Available for Laravel / ERP Roles</span>
        </div>
      </div>
    </div>
  </section>
</template>
