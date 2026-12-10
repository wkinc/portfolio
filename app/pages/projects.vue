<script setup>
useHead({ title: 'Projects | Chua Weng Kin' })
</script>

<template>
  <section>
    <h1>Projects</h1>
    <p class="muted" style="margin-top:12px;">
      A collection of projects, experiments, and things I've built while exploring
      programming, data science, and AI.
    </p>
  </section>

  <section>
    <div class="grid grid-2">
      <ProjectCard v-for="p in projects" :key="p.title" :project="p" />
    </div>
  </section>
</template>