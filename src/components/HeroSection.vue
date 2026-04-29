<template>
  <section class="hero">
    <div class="fade-up delay-1">
      <h1>
        Full Stack Developer — crafting efficient, scalable & user‑focused
        applications
      </h1>
      <p class="lead">
        3 Years of Experience • PHP • JavaScript • TypeScript • Python
      </p>
      <div class="cta">
        <button class="btn primary" @click="scrollToProjects">
          View My Projects
        </button>
        <button class="btn ghost" @click="downloadResume">
          Download Resume
        </button>
      </div>
    </div>
    <div class="hero-illus card" aria-hidden="true" title="Banner">
      <img :src="bannerImage" alt="Banner" class="banner-img" />
    </div>
  </section>
</template>

<script setup>
import bannerImage from "../assets/banner.png";
import resumePdf from "../assets/balanza_resume.pdf";

function scrollToProjects() {
  const projectsSection = document.querySelector("#projects");
  if (projectsSection) {
    projectsSection.scrollIntoView({ behavior: "smooth" });
    // Add highlight animation
    projectsSection.classList.add("scroll-highlight");
    // Remove the class after animation completes (2s)
    setTimeout(() => {
      projectsSection.classList.remove("scroll-highlight");
    }, 2000);
  }
}

function downloadResume() {
  const a = document.createElement("a");
  a.href = resumePdf;
  a.download = "balanza_resume.pdf";
  document.body.appendChild(a);
  a.click();
  a.remove();
}
</script>

<style scoped>
.hero {
  display: grid;
  grid-template-columns: 1fr 420px;
  gap: 32px;
  align-items: center;
  margin-bottom: 36px;
  background: linear-gradient(
    135deg,
    rgba(88, 166, 255, 0.03),
    rgba(0, 196, 204, 0.02)
  );
  padding: 48px 32px;
  border-radius: var(--radius);
  border: 1px solid rgba(255, 255, 255, 0.03);
}

h1 {
  font-size: 44px;
  line-height: 1.02;
  margin: 0 0 12px;
  font-weight: 800;
  letter-spacing: -0.02em;
}

.lead {
  margin: 0 0 18px;
  color: var(--muted);
  max-width: 58ch;
}

.cta {
  display: flex;
  gap: 12px;
}

.hero-illus {
  background: linear-gradient(
    180deg,
    rgba(255, 255, 255, 0.02),
    rgba(255, 255, 255, 0.01)
  );
  border-radius: 18px;
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: var(--shadow);
  border: 1px solid rgba(255, 255, 255, 0.02);
  min-height: 300px;
  overflow: hidden;
  position: relative;
  z-index: 1;
  opacity: 0;
  transform: translateY(18px);
  animation: fadeUp 0.8s ease forwards;
  animation-delay: 0.24s;
}

.banner-img {
  position: relative;
  z-index: 2;
  display: block;
  width: 100%;
  height: auto;
  object-fit: contain;
  object-position: center;
  animation: float 5.2s ease-in-out infinite;
  animation-delay: 1s;
}

@keyframes fadeUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes float {
  0% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-8px);
  }
  100% {
    transform: translateY(0);
  }
}

@media (max-width: 980px) {
  .hero {
    padding: 32px 24px;
  }

  .hero-illus {
    padding: 0;
    max-width: 100%;
    margin-right: 24px; /* use margin instead of padding for tablet spacing */
  }
}

@media (max-width: 640px) {
  .hero {
    padding: 24px 16px;
    gap: 24px;
    grid-template-columns: 1fr;
  }

  h1 {
    font-size: 28px;
    line-height: 1.1;
  }

  .lead {
    font-size: 14px;
    margin-bottom: 16px;
  }

  .cta {
    flex-direction: column;
    gap: 10px;
  }

  .cta .btn {
    width: 100%;
  }

  .hero-illus {
    padding: 0;
    display: none;
  }
}
</style>
