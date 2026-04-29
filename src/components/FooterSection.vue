<template>
  <footer id="contact">
    <div
      class="card"
      style="
        margin-top: 28px;
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 12px;
      "
    >
      <div>
        <strong>Let's work together!</strong>
      </div>
      <div style="display: flex; gap: 8px; align-items: center">
        <button @click="sendEmail" class="btn ghost">
          pgbalanza@gmail.com
        </button>
        <button @click="openGitHub" class="btn ghost">GitHub</button>
        <button @click="openLinkedIn" class="btn ghost">LinkedIn</button>
      </div>
    </div>

    <div style="margin-top: 18px; color: var(--muted); text-align: center">
      © 2025 Glenn Balanza — All rights reserved
    </div>
  </footer>
</template>

<script setup>
function sendEmail() {
  window.open("mailto:pgbalanza@gmail.com");
}

function openGitHub() {
  window.open("https://github.com/patd0tjs", "_blank");
}

function openLinkedIn() {
  window.open(
    "https://ph.linkedin.com/in/patrickglennbalanza?trk=people_directory",
    "_blank",
  );
}
</script>

<style scoped>
footer {
  margin-top: 40px;
  padding: 24px 0;
  color: var(--muted);
  text-align: center;
}

.card .btn {
  flex: 1;
}

@media (max-width: 640px) {
  footer {
    margin-top: 32px;
    padding: 20px 0;
  }

  .card {
    flex-direction: column;
    align-items: flex-start;
    gap: 16px;
    text-align: left;
  }

  .card > div:last-child {
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .card .btn {
    width: 100%;
  }

  footer > div:last-child {
    font-size: 12px;
    margin-top: 16px;
  }
}
</style>
