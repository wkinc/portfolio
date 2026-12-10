<script setup>
useHead({ title: 'Chua Weng Kin | Data Science, AI & Software Portfolio' })
useSeoMeta({
  description:
    'Calvin Chua (Weng Kin) - Computer Science student majoring in Data Science. Explore my projects in Python, data analytics, AI integration, and automation.',
})

const featured = projects.slice(0, 2)
</script>

<template>
  <!-- Hero Section -->
  <section class="hero">
    <div class="hero-text">

      <h1>
        Hi, I'm Weng Kin.<br />
      </h1>

      <p>
        I'm a Computer Science student majoring in Data Science.
        I enjoy working with data, building software, and exploring
        AI integration and workflow automation.
        My goal is to turn ideas and real-world problems into
        practical solutions using technology.
      </p>

      <NuxtLink class="btn btn-primary" to="/projects">View Projects</NuxtLink>
      <NuxtLink class="btn btn-outline" to="/contact">Get in Touch</NuxtLink>
    </div>

    <img src="~/assets/woody.jpg" alt="Profile picture of Weng Kin" />
  </section>

  <!-- Highlights -->
  <section>
    <h2>Highlights</h2>

    <div class="grid grid-3">
      <div class="card">
        <h3>🏆 Top 10 Hackathon</h3>
        <p class="muted">
          The Access Group Hackathon 2026.
          Built an AI-powered restaurant inventory system
          with Claude API integration.
        </p>
      </div>

      <div class="card">
        <h3>🎓 Data Science Student</h3>
        <p class="muted">
          Bachelor of Computer Science (Data Science),
          Swinburne University of Technology.
          Expected graduation: 2027.
        </p>
      </div>

      <div class="card">
        <h3>💼 IT Intern</h3>
        <p class="muted">
          CTC Global / CTC Malaysia Sdn Bhd.
          Experience in IT support, hardware deployment,
          troubleshooting, and inventory management.
        </p>
      </div>
    </div>
  </section>

  <!-- Featured Projects -->
  <section>
    <h2>Featured Projects</h2>

    <p class="muted" style="margin-top: 8px; margin-bottom: 20px;">
      Some projects I've worked on, from data analysis
      to AI-powered applications.
    </p>

    <div class="grid grid-2">
      <ProjectCard v-for="p in featured" :key="p.title" :project="p" />
    </div>

    <p style="margin-top: 20px;">
      <NuxtLink class="btn btn-outline" to="/projects">Explore All Projects →</NuxtLink>
    </p>
  </section>

  <!-- Technical Skills -->
  <section>
    <h2>Technical Skills</h2>

    <div class="grid grid-3">
      <div class="card">
        <h3>Programming Languages</h3>
        <div class="chips">
          <span class="chip">Python</span>
          <span class="chip">SQL</span>
          <span class="chip">JavaScript</span>
          <span class="chip">HTML</span>
          <span class="chip">CSS</span>
          <span class="chip">Java</span>
          <span class="chip">C++</span>
          <span class="chip">C#</span>
          <span class="chip">R</span>
          <span class="chip">SAS</span>
        </div>
      </div>

      <div class="card">
        <h3>Data &amp; AI</h3>
        <div class="chips">
          <span class="chip">Pandas</span>
          <span class="chip">NumPy</span>
          <span class="chip">Polars</span>
          <span class="chip">Plotly</span>
          <span class="chip">Claude API</span>
          <span class="chip">Ollama</span>
          <span class="chip">Hadoop</span>
          <span class="chip">Cloudera</span>
          <span class="chip">SAS Studio</span>
          <span class="chip">Microsoft Excel</span>
        </div>
      </div>

      <div class="card">
        <h3>Tools &amp; Technologies</h3>
        <div class="chips">
          <span class="chip">Git</span>
          <span class="chip">GitHub</span>
          <span class="chip">VS Code</span>
          <span class="chip">Visual Studio</span>
          <span class="chip">Docker</span>
          <span class="chip">Streamlit</span>
          <span class="chip">n8n</span>
          <span class="chip">Vim</span>
          <span class="chip">DaVinci Resolve</span>
          <span class="chip">Blender</span>
        </div>
      </div>
    </div>
  </section>

  <!-- Education & Experience -->
  <section>
    <h2>Education &amp; Experience</h2>

    <div class="grid grid-2">
      <div class="card">
        <h3>🎓 Education</h3>
        <p><strong>Bachelor of Computer Science (Data Science)</strong></p>
        <p class="muted">Swinburne University of Technology</p>
        <p class="muted">Expected graduation: 2027</p>
      </div>

      <div class="card">
        <h3>💼 IT Internship</h3>
        <p><strong>CTC Global / CTC Malaysia Sdn Bhd</strong></p>
        <p class="muted">IT Intern · Completed March 2025</p>
        <ul>
          <li>Provided PC, notebook, printer, and scanner support.</li>
          <li>Assisted with Windows setup and software deployment.</li>
          <li>Worked with Excel to organise and track inventory data.</li>
          <li>Assisted with hardware testing and troubleshooting.</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- Currently Exploring -->
  <section>
    <h2>Currently Exploring</h2>

    <p class="muted" style="margin-top: 8px; margin-bottom: 20px;">
      Technologies and areas I'm experimenting with
      to expand my technical skills.
    </p>

    <div class="grid grid-3">
      <div class="card">
        <h3>🤖 Local AI &amp; LLMs</h3>
        <p class="muted">
          Exploring local language models with Ollama
          and integrating AI into practical applications.
        </p>
      </div>

      <div class="card">
        <h3>⚙️ Workflow Automation</h3>
        <p class="muted">
          Experimenting with n8n, webhooks, APIs,
          and automated workflows.
        </p>
      </div>

      <div class="card">
        <h3>☁️ Cloud &amp; Deployment</h3>
        <p class="muted">
          Learning Docker, cloud services,
          and application deployment.
        </p>
      </div>
    </div>
  </section>

  <!-- GitHub Activity -->
  <section>
    <h2>GitHub Activity</h2>

    <div class="card">
      <p class="muted">
        Check out my repositories and follow my development journey.
      </p>

      <p style="margin-top: 16px;">
        <a class="btn btn-primary" href="https://github.com/wkinc"
           target="_blank" rel="noopener">
          Visit My GitHub →
        </a>
      </p>
    </div>
  </section>

  <!-- Contact -->
  <section>
    <h2>Let's Connect</h2>

    <div class="card">
      <p class="muted">
        I'm always interested in learning new technologies,
        exploring interesting projects, and connecting with
        people in the tech industry.
        Feel free to reach out if you'd like to collaborate
        or discuss an opportunity.
      </p>

      <p style="margin-top: 16px;">
        <NuxtLink class="btn btn-primary" to="/contact">Contact Me</NuxtLink>

        <a class="btn btn-outline" href="https://github.com/wkinc"
           target="_blank" rel="noopener">
          GitHub
        </a>
      </p>
    </div>
  </section>
</template>