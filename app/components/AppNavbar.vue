<script setup>
const isDark = ref(false)

onMounted(() => {
  isDark.value = document.documentElement.getAttribute('data-theme') === 'dark'
})

function toggleTheme() {
  const next = isDark.value ? 'light' : 'dark'
  document.documentElement.setAttribute('data-theme', next)
  try { localStorage.setItem('theme', next) } catch (e) {}
  isDark.value = next === 'dark'
}
</script>

<template>
  <header>
    <nav class="nav">
      <NuxtLink class="logo" to="/">Calvin Chua</NuxtLink>
      <ul>
        <li><NuxtLink to="/" exact-active-class="active">Home</NuxtLink></li>
        <li><NuxtLink to="/about" active-class="active">About</NuxtLink></li>
        <li><NuxtLink to="/projects" active-class="active">Projects</NuxtLink></li>
        <li><NuxtLink to="/contact" active-class="active">Contact</NuxtLink></li>
        <li>
          <button
            id="theme-toggle"
            type="button"
            :aria-label="isDark ? 'Switch to light theme' : 'Switch to dark theme'"
            @click="toggleTheme"
          >
            {{ isDark ? '☀️ Light' : '🌙 Dark' }}
          </button>
        </li>
      </ul>
    </nav>
  </header>
</template>