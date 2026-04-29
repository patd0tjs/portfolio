<template>
  <div class="wrap">
    <HeaderSection :toggleTheme="toggleTheme" :isDark="isDark" />
    <HeroSection />
    <AboutSection />
    <ProjectsSection />
    <FooterSection />
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import HeaderSection from "./components/HeaderSection.vue";
import HeroSection from "./components/HeroSection.vue";
import AboutSection from "./components/AboutSection.vue";
import ProjectsSection from "./components/ProjectsSection.vue";
import FooterSection from "./components/FooterSection.vue";

const isDark = ref(true);

function toggleTheme() {
  isDark.value = !isDark.value;
  updateTheme();
}

function updateTheme() {
  const theme = isDark.value ? "dark" : "light";
  document.documentElement.className = theme;
  localStorage.setItem("theme", theme);
}

onMounted(() => {
  const savedTheme = localStorage.getItem("theme");
  if (savedTheme) {
    isDark.value = savedTheme === "dark";
  } else {
    // Default to dark, or check prefers-color-scheme
    isDark.value = window.matchMedia("(prefers-color-scheme: dark)").matches;
  }
  updateTheme();

  // Keyboard shortcut to open projects (P)
  document.addEventListener("keydown", (e) => {
    if (e.key.toLowerCase() === "p") {
      document
        .querySelector("#projects")
        .scrollIntoView({ behavior: "smooth" });
    }
  });
});
</script>

<style>
@import "./assets/style.css";
</style>
