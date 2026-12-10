<script setup>
useHead({ title: 'Contact | Calvin Chua' })
useSeoMeta({
  description: 'Contact Calvin Chua through GitHub, LinkedIn, or email.',
})
</script>

<template>
  <section>
    <h1>Get in Touch</h1>
    <p class="muted" style="margin-top:12px; max-width:60ch;">
      I am open to internship opportunities in Data Science,
      Software Development, and related fields.
      Feel free to connect with me through the platforms below.
    </p>
  </section>

  <section>
    <div class="grid grid-2">
      <div class="card">
        <h3>GitHub</h3>
        <p class="muted">Explore my code and personal projects.</p>
        <p style="margin-top:10px;">
          <a href="https://github.com/wkinc" target="_blank" rel="noopener noreferrer">
            Visit my GitHub
          </a>
        </p>
      </div>

      <div class="card">
        <h3>LinkedIn</h3>
        <p class="muted">Connect with me professionally.</p>
        <p style="margin-top:10px;">
          <a href="https://www.linkedin.com/in/chua-weng-kin-672b73333/"
             target="_blank" rel="noopener noreferrer">
            Visit my LinkedIn
          </a>
        </p>
      </div>

      <div class="card">
        <h3>Email</h3>
        <p class="muted">For internship and professional enquiries.</p>
        <p style="margin-top:10px;">
          <a href="mailto:wkinchua05@gmail.com">Send me an email</a>
        </p>
      </div>
    </div>
  </section>
</template>