<script setup>
defineProps({
  project: { type: Object, required: true },
})
</script>

<template>
  <article class="card project">
    <h3>{{ project.title }}</h3>
    <p class="muted">{{ project.meta }}</p>

    <div class="chips">
      <span v-for="chip in project.chips" :key="chip" class="chip">{{ chip }}</span>
    </div>

    <ul>
      <li v-for="point in project.points" :key="point">{{ point }}</li>
      <li v-for="link in project.links" :key="link.url">
        <a :href="link.url" target="_blank" rel="noopener">{{ link.label }}</a>
      </li>
    </ul>
  </article>
</template>