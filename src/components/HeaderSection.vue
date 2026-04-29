<template>
  <header class="fade-up">
    <div class="brand">Glenn Balanza</div>
    <nav>
      <a href="#projects" @click.prevent="scrollToSection('projects')"
        >Projects</a
      >
      <a href="#about" @click.prevent="scrollToSection('about')">About</a>
      <a href="#contact" @click.prevent="scrollToSection('contact')">Contact</a>
    </nav>
    <button
      class="theme-toggle"
      :class="{ dark: isDark }"
      @click="toggleTheme"
      :aria-label="isDark ? 'Switch to light mode' : 'Switch to dark mode'"
    >
      <span class="sun">☀️</span>
      <span class="moon">🌙</span>
      <span class="toggle-slider"></span>
    </button>
  </header>
</template>

<script setup>
defineProps({
  toggleTheme: Function,
  isDark: Boolean,
});

function scrollToSection(sectionId) {
  const element = document.getElementById(sectionId);
  if (element) {
    // Immediately make the section visible (remove any fade-up delay)
    element.style.opacity = "1";
    element.style.transform = "translateY(0)";

    // Use scrollIntoView with center alignment for better visibility
    element.scrollIntoView({
      behavior: "smooth",
      block: "center",
      inline: "nearest",
    });

    // Add a highlight animation class to the target section
    setTimeout(() => {
      element.classList.add("scroll-highlight");
      setTimeout(() => {
        element.classList.remove("scroll-highlight");
      }, 2000);
    }, 100);
  }
}
</script>

<style scoped>
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  margin-bottom: 28px;
}

.brand {
  font-weight: 700;
  color: var(--primary);
  font-size: 20px;
}

nav a {
  margin-left: 18px;
  color: var(--muted);
  text-decoration: none;
  font-weight: 600;
  font-size: 14px;
  transition:
    color 0.2s ease,
    transform 0.2s ease;
  cursor: pointer;
}

nav a:hover {
  color: var(--primary);
  transform: translateY(-1px);
}

nav a:active {
  transform: translateY(0);
}

nav {
  display: flex;
  justify-content: flex-end;
  flex-wrap: wrap;
  gap: 12px;
  margin-left: auto;
}
.theme-toggle {
  position: relative;
  width: 50px;
  height: 24px;
  background-color: var(--muted);
  border-radius: 12px;
  border: none;
  cursor: pointer;
  transition: background-color 0.3s ease;
  padding: 0;
  display: flex;
  align-items: center;
  overflow: hidden;
}

.theme-toggle:hover {
  background-color: var(--primary);
}

.theme-toggle .moon,
.theme-toggle .sun {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  font-size: 12px;
  z-index: 1;
  pointer-events: none;
}

.theme-toggle .sun {
  left: 2px;
}

.theme-toggle .moon {
  right: 2px;
}

.theme-toggle .toggle-slider {
  position: absolute;
  width: 20px;
  height: 20px;
  background-color: var(--card);
  border-radius: 50%;
  transition: transform 0.3s ease;
  left: 2px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
  z-index: 2;
}

.theme-toggle.dark .toggle-slider {
  transform: translateX(0);
}

.theme-toggle:not(.dark) .toggle-slider {
  transform: translateX(26px);
}

@media (max-width: 640px) {
  header {
    display: grid;
    grid-template-columns: 1fr auto;
    grid-template-rows: auto auto;
    align-items: center;
    row-gap: 12px;
    column-gap: 12px;
  }

  .brand {
    font-size: 18px;
    grid-column: 1;
    grid-row: 1;
  }

  .theme-toggle {
    grid-column: 2;
    grid-row: 1;
    justify-self: end;
    margin-left: 0;
  }

  nav {
    grid-column: 1 / -1;
    grid-row: 2;
    width: 100%;
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 12px;
  }

  nav a {
    margin-left: 0;
    font-size: 13px;
  }
}
</style>
