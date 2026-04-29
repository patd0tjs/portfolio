<template>
  <section id="projects">
    <h3 style="margin: 8px 0 12px" class="fade-up">Featured Projects</h3>
    <div class="projects-grid">
      <article
        v-for="(project, index) in projects"
        :key="project.title"
        class="project card fade-up"
        :class="`delay-${index + 1}`"
      >
        <h5>{{ project.title }}</h5>
        <p style="margin: 0; color: var(--muted); font-size: 14px">
          {{ project.desc }}
        </p>
        <div class="tags" style="margin-top: 10px">
          <span v-for="tag in project.tags" :key="tag" class="tag">{{
            tag
          }}</span>
        </div>
        <div class="actions">
          <button class="btn small primary" @click="viewProject(project.link)">
            View
          </button>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup>
const projects = [
  {
    title: "Bethany's Events",
    desc: "A website and content management system for an event organizer and wedding planner. The CMS is not yet accessible, as the project has not been deployed for commercial use.",
    tags: ["VueJS", "Laravel", "Bootstrap", "MySQL"],
    link: "https://patd0tjs.github.io/bethanys/",
  },
  {
    title: "DGCS Finance Tool",
    desc: "A financial management system for managing student fees, transactions, and financial records at the Divine Grace Center of Studies.",
    tags: ["CodeIgniter 3", "JavaScript", "Bootstrap", "MySQL"],
    link: "https://dgcsportal.com/",
  },
  {
    title: "Tiger Apparel",
    desc: "My capstone project. An e-commerce platform with a content management system, statistics viewing and report generation.",
    tags: ["Angular", "Bootstrap", "Google Firebase"],
    link: "https://tiger-apparel-81720.web.app/",
  },
];

function viewProject(link) {
  window.open(link, "_blank");
}
</script>

<style scoped>
section#projects {
  width: 100%;
  overflow-x: hidden;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
  margin-top: 12px;
  width: 100%;
}

.project {
  padding: 18px;
  border-radius: 12px;
  background: linear-gradient(180deg, var(--glass), var(--card));
  border: 1px solid var(--border);
  transition:
    transform 0.28s cubic-bezier(0.2, 0.9, 0.2, 1),
    box-shadow 0.28s,
    background 0.3s ease,
    border-color 0.3s ease;
  display: flex;
  flex-direction: column;
}

.project:hover {
  transform: translateY(-8px);
  box-shadow: var(--shadow);
}

@media (prefers-color-scheme: light) {
  .project:hover {
    box-shadow: 0 18px 40px rgba(0, 0, 0, 0.15);
  }
}

.project h5 {
  margin: 0 0 8px;
  color: var(--text);
}

.actions {
  display: flex;
  gap: 8px;
  margin-top: auto;
}

.actions .btn {
  flex: 1;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 12px;
}

.tag {
  background: var(--glass);
  padding: 8px 10px;
  border-radius: 8px;
  font-size: 13px;
  color: var(--muted);
  border: 1px solid var(--border);
  transition:
    background 0.3s ease,
    border-color 0.3s ease,
    color 0.3s ease;
}

@media (max-width: 980px) {
  .projects-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .projects-grid {
    grid-template-columns: 1fr;
    gap: 16px;
  }

  .project {
    padding: 18px;
    width: 100%;
    max-width: 100%;
  }

  .project h5 {
    font-size: 18px;
    margin-bottom: 10px;
  }

  .project p {
    font-size: 14px;
    line-height: 1.5;
  }

  .actions {
    flex-direction: row;
    gap: 8px;
    margin-top: auto;
  }

  .actions .btn {
    flex: 1;
    min-width: 0;
  }

  h3 {
    font-size: 22px;
    margin-bottom: 16px;
  }

  .tags {
    margin-top: 12px;
  }
}
</style>
