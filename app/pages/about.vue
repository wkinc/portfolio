<script setup>
useHead({ title: 'About | Calvin Chua' })
useSeoMeta({
  description:
    'Learn more about Calvin Chua, a Computer Science student majoring in Data Science, including his education, experience, and skills.',
})
</script>

<template>
  <section>
    <h1>About Me</h1>
    <p class="muted" style="margin-top:12px; max-width:65ch;">
      I am a Computer Science student majoring in Data Science.
      I enjoy working with Python, data analysis, AI tools, and automation.
      I have experience in IT support and have built projects that solve
      practical problems. I am always interested in learning new technologies
      and improving my skills.
    </p>
  </section>

  <section>
    <h2>Education</h2>
    <div class="timeline">
      <div class="timeline-item">
        <h3>Bachelor of Computer Science (Data Science)</h3>
        <div class="date">2025 – 2027 (Expected)</div>
        <p class="muted">Swinburne University of Technology</p>
      </div>

      <div class="timeline-item">
        <h3>Diploma in Computer Science</h3>
        <div class="date">2023 – 2025</div>
        <p class="muted">INTI Subang College</p>
      </div>
    </div>
  </section>

  <section>
    <h2>Experience</h2>
    <div class="timeline">
      <div class="timeline-item">
        <h3>IT Intern – CTC Global</h3>
        <div class="date">3 months · Completed March 2025</div>
        <ul class="list">
          <li>Provided technical support for computers, laptops, printers, and scanners.</li>
          <li>Helped with Windows setup, software installation, and device deployment.</li>
          <li>Supported an inventory project by checking device serial numbers and recording equipment status.</li>
          <li>Used Microsoft Excel to organise and track inventory records.</li>
        </ul>
      </div>
    </div>
  </section>

  <section>
    <h2>Achievements &amp; Certifications</h2>
    <div class="grid grid-2">
      <div class="card">
        <ul class="list">
          <li>Top 10 – The Access Group Hackathon (2026)</li>
          <li>Cybersecurity Workshop – LGMS Berhad (2026)</li>
          <li>SAS Programming 1 – SAS</li>
        </ul>
      </div>

      <div class="card">
        <ul class="list">
          <li>IBM Design Thinking Practitioner</li>
          <li>Kaggle: Python, Pandas, and Intro to Machine Learning</li>
          <li>M1 Python – TalentsLab</li>
        </ul>
      </div>
    </div>
  </section>

  <section>
    <h2>Languages &amp; Interests</h2>
    <div class="grid grid-2">
      <div class="card">
        <h3>Languages</h3>
        <p class="muted">English · Chinese · Bahasa Malaysia</p>
      </div>

      <div class="card">
        <h3>Interests</h3>
        <p class="muted">
          Programming · Data Science · AI · Gaming · Video Editing
        </p>
      </div>
    </div>
  </section>
</template>