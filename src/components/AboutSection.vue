<template>
  <section id="about" class="card fade-up" style="margin-bottom: 20px">
    <div class="about">
      <div class="avatar">
        <!-- <svg
          width="72"
          height="72"
          viewBox="0 0 80 80"
          xmlns="http://www.w3.org/2000/svg"
        >
          <rect width="80" height="80" rx="40" fill="rgba(88,166,255,0.06)" />
          <g transform="translate(12,12)" fill="#cfe9ff">
            <circle cx="28" cy="12" r="12" />
            <rect x="6" y="30" width="44" height="26" rx="6" />
          </g>
        </svg> -->
        <img src="../assets/me.jpg" alt="Glenn Balanza" />
      </div>
      <div>
        <h3 style="margin: 0 0 6px">Hi, I'm Glenn!</h3>
        <p style="margin: 0; color: var(--muted)">
          A full-stack web developer building scalable applications and modern
          user interfaces. I specialize in frontend & backend development and
          enjoy transforming ideas into functional products.
        </p>
        <div class="stats">
          <div class="stat">
            <b>3+</b>
            <span style="font-size: 12px; color: var(--muted)"
              >Years Experience</span
            >
          </div>
          <div class="stat">
            <b>10+</b>
            <span style="font-size: 12px; color: var(--muted)"
              >Technologies</span
            >
          </div>
          <div class="stat">
            <b>15+</b>
            <span style="font-size: 12px; color: var(--muted)"
              >Completed Projects</span
            >
          </div>
        </div>
      </div>
    </div>

    <div class="skills">
      <div>
        <h4>Frontend</h4>
        <div class="tags">
          <span class="tag">HTML</span>
          <span class="tag">CSS</span>
          <span class="tag">JavaScript</span>
          <span class="tag">TypeScript</span>
          <span class="tag">Bootstrap</span>
          <span class="tag">React</span>
          <span class="tag">Angular</span>
          <span class="tag">Vue</span>
        </div>
      </div>
      <div>
        <h4>Backend</h4>
        <div class="tags">
          <span class="tag">PHP</span>
          <span class="tag">Python</span>
          <span class="tag">Laravel</span>
          <span class="tag">CodeIgniter</span>
          <span class="tag">Flask</span>
        </div>
      </div>
      <div>
        <h4>Databases & Tools</h4>
        <div class="tags">
          <span class="tag">MySQL</span>
          <span class="tag">Git</span>
          <span class="tag">Docker</span>
          <span class="tag">Linux</span>
          <span class="tag">AI</span>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about {
  display: grid;
  grid-template-columns: 120px 1fr;
  gap: 20px;
  align-items: center;
}

.avatar {
  width: 96px;
  height: 96px;
  border-radius: 999px;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(
    180deg,
    rgba(88, 166, 255, 0.06),
    rgba(0, 196, 204, 0.03)
  );
  border: 1px solid var(--border);
  transition: background 0.3s ease, border-color 0.3s ease;
}

@media (prefers-color-scheme: light) {
  .avatar {
    background: linear-gradient(
      180deg,
      rgba(37, 99, 235, 0.1),
      rgba(8, 145, 178, 0.06)
    );
  }
}

.avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center 30%;
}

.stats {
  display: flex;
  gap: 14px;
  margin-top: 14px;
}

.stat {
  background: var(--glass);
  padding: 10px 12px;
  border-radius: 10px;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  border: 1px solid var(--border);
  transition: background 0.3s ease, border-color 0.3s ease;
}

.stat b {
  font-size: 18px;
  color: var(--text);
}

.skills {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
  margin-top: 20px;
}

.skills h4 {
  margin: 0 0 8px;
  color: var(--primary);
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.tag {
  background: var(--glass);
  padding: 8px 10px;
  border-radius: 8px;
  font-size: 13px;
  color: var(--muted);
  border: 1px solid var(--border);
  transition: background 0.3s ease, border-color 0.3s ease, color 0.3s ease;
}

@media (max-width: 640px) {
  .about {
    grid-template-columns: 1fr;
    gap: 16px;
    text-align: center;
  }

  .avatar {
    margin: 0 auto;
  }

  .stats {
    flex-wrap: wrap;
    justify-content: center;
    gap: 10px;
  }

  .stat {
    flex: 1;
    min-width: 100px;
    align-items: center;
    text-align: center;
  }

  .skills {
    grid-template-columns: 1fr;
    gap: 16px;
  }

  h3 {
    font-size: 20px;
  }

  h4 {
    font-size: 16px;
  }
}
</style>
