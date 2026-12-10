<script setup>
useHead({
  script: [
    {
      innerHTML: `
        (function () {
          var saved = null;
          try { saved = localStorage.getItem("theme"); } catch (e) {}
          var theme = saved ||
            (window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light");
          document.documentElement.setAttribute("data-theme", theme);
        })();
      `,
      tagPriority: 'critical',
    },
  ],
})
</script>

<template>
  <AppNavbar />
  <main>
    <NuxtPage />
  </main>
  <AppFooter />
</template>