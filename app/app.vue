<template>
  <div class="page-shell">
    <div class="ambient ambient-one" />
    <div class="ambient ambient-two" />
    <div class="fireflies" aria-hidden="true">
      <span
        v-for="(firefly, index) in fireflies"
        :key="index"
        class="firefly"
        :style="getFireflyStyle(index)"
      />
    </div>

    <header class="topbar">
      <a href="#home" class="brand">Julienne</a>
      <nav class="nav-links" aria-label="Primary navigation">
        <a 
          v-for="nav in navLinks" 
          :key="nav.id" 
          :href="nav.link" 
          :class="{ active: activeSection === nav.id }"
        >
          {{ nav.text }}
        </a>
      </nav>
    </header>

    <main class="content">
      <section id="home" class="hero section">
        <div class="hero-copy">
          <p class="eyebrow">{{ heroData.eyebrow }}</p>
          <h1>{{ heroData.title }}</h1>
          <p class="intro">{{ heroData.description }}</p>
          <div class="hero-actions">
            <a href="#about" class="button primary">Explore my story</a>
            <a href="#contact" class="button secondary">Let’s connect</a>
          </div>
        </div>

        <div class="hero-visual" aria-label="Portrait photo">
          <div class="portrait-frame">
            <img :src="heroData.imageSrc" :alt="heroData.imageAlt" />
            <div class="starlight" />
          </div>
        </div>
      </section>

      <section id="about" class="section about-card">
        <div class="section-heading">
          <p class="eyebrow">About Me</p>
          <h2>Driven by curiosity and a like for learning.</h2>
        </div>
        <div class="about-grid">
          <article v-for="(about, index) in aboutCards" :key="index" class="glass-card">
            <h3>{{ about.title }}</h3>
            <p>{{ about.content }}</p>
          </article>
        </div>
      </section>

      <section id="projects" class="section hobbies-section">
        <div class="section-heading">
          <p class="eyebrow">Hobbies</p>
          <h2>Small joys that inspire my creative rhythm.</h2>
        </div>

        <div class="hobbies-grid">
          <article 
            v-for="(hobby, index) in hobbies" 
            :key="index" 
            class="hobby-card"
            :class="index % 2 === 0 ? 'left-card' : 'right-card'"
          >
            <span class="hobby-icon">{{ hobby.icon }}</span>
            <h3>{{ hobby.title }}</h3>
            <p>{{ hobby.description }}</p>
          </article>
        </div>
      </section>

      <section id="contact" class="section contact-section">
        <div class="section-heading">
          <p class="eyebrow">Contact</p>
          <h2>Let’s build something thoughtful together.</h2>
        </div>

        <div class="contact-card glass-card">
          <div>
            <h3>Reach me</h3>
            <p>Feel free to connect if you’d like to talk about design, web development, or collaboration.</p>
          </div>
          <ul class="contact-list">
            <li v-for="(info, index) in contactInfo" :key="index">
              <span>{{ info.label }}</span>
              <a v-if="info.isLink" :href="info.url">{{ info.value }}</a>
              <span v-else>{{ info.value }}</span>
            </li>
          </ul>
        </div>
      </section>
    </main>

    <footer class="footer">
      <p>© 2026 Julienne J. Layon. All rights reserved.</p>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'

useHead({
  title: 'Julienne J. Layon | Portfolio',
  meta: [
    {
      name: 'description',
      content: 'Modern and minimal portfolio for Julienne J. Layon, a BSIT student exploring web development.'
    }
  ]
})

const activeSection = ref('home')
const fireflies = Array.from({ length: 18 }, (_, index) => index)

// --- MGA DATA ARRAYS PARA SA MGA V-FOR LOOPS ---

// Navigation links array
const navLinks = [
  { text: 'Home', link: '#home', id: 'home' },
  { text: 'About', link: '#about', id: 'about' },
  { text: 'Hobbies', link: '#projects', id: 'projects' },
  { text: 'Contact', link: '#contact', id: 'contact' }
]

// Hero Section single object content
const heroData = {
  eyebrow: 'BSIT • BLOCK-3A • STUDENT',
  title: "Hi, I'm Julienne J. Layon.",
  description: 'A BSIT student who believes great websites should feel clear, personal, and welcoming. I’m learning to turn ideas into polished digital experiences one project at a time.',
  imageSrc: '/portrait.jpg',
  imageAlt: 'Photo of Julienne'
}

// About section items array
const aboutCards = [
  {
    title: 'My About',
    content: 'I’m a 3rd year BSIT student at Consolatrix College of Toledo City, Inc., pursuing a future in web development and software engineering. My goal is to keep learning through real-world projects, and continuous practice.'
  },
  {
    title: 'What fuels me',
    content: 'I enjoy turning ideas into clean interfaces, and learning how thoughtful design can make technology feel more human.'
  }
]

// Hobbies array (Awtomatiko nang mo-alternate ang layout tungod sa conditional class script)
const hobbies = [
  { icon: '🎵', title: 'Music', description: 'I enjoy listening to music because it helps me relax and feel more inspired.' },
  { icon: '📚', title: 'Bookworm', description: 'I love reading books and discovering new ideas, stories, and perspectives.' },
  { icon: '🛵', title: 'Riding', description: 'Riding gives me space to clear my mind and enjoy the world around me.' },
  { icon: '📖', title: 'Manhwa', description: 'I enjoy the immersive stories and distinctive artwork that manhwa offers.' },
  { icon: '🌙', title: 'Watching Anime', description: 'Anime is a fun way to unwind and appreciate compelling characters and worlds.' }
]

// Contact options structure array
const contactInfo = [
  { label: 'Phone', value: '+63 967 459 7764', isLink: true, url: 'tel:+639674597764' },
  { label: 'Email', value: 'juliennelayon@gmail.com', isLink: true, url: 'mailto:juliennelayon@gmail.com' },
  { label: 'Facebook', value: 'Julienne Layon', isLink: false, url: '' }
]

// --- BUSINESS LOGIC (IntersectionObserver & Fireflies) ---

let observer: IntersectionObserver | null = null

onMounted(() => {
  const sections = document.querySelectorAll('main section[id]')
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          activeSection.value = entry.target.id
        }
      })
    },
    { rootMargin: '-35% 0px -45% 0px', threshold: 0.2 }
  )

  sections.forEach((section) => observer?.observe(section))
})

onBeforeUnmount(() => {
  observer?.disconnect()
})

const getFireflyStyle = (index: number) => ({
  left: `${(index * 11) % 100}%`,
  top: `${(index * 17) % 100}%`,
  animationDuration: `${8 + (index % 5) * 1.4}s`,
  animationDelay: `${(index % 7) * 0.4}s`,
  width: `${4 + (index % 3)}px`,
  height: `${4 + (index % 3)}px`,
  transform: `rotate(${(index % 8) * 18}deg)`
})
</script>

<style scoped>
/* Ipalabay lang imong orihinal nga CSS nga wala usba aron magpabilin ang nindot nga layout */
:global(html) {
  scroll-behavior: smooth;
}

:global(body) {
  margin: 0;
  font-family: 'Inter', 'Segoe UI', Roboto, sans-serif;
  background: linear-gradient(135deg, #06111d 0%, #0f2334 100%);
  color: #f7f8ff;
  min-height: 100vh;
  overflow-x: hidden;
}

:global(*) {
  box-sizing: border-box;
}

.page-shell {
  position: relative;
  min-height: 100vh;
  overflow-x: hidden;
  background:
    radial-gradient(circle at top left, rgba(122, 215, 255, 0.18), transparent 28%),
    radial-gradient(circle at bottom right, rgba(165, 102, 255, 0.18), transparent 30%);
}

.ambient {
  position: absolute;
  border-radius: 50%;
  filter: blur(50px);
  opacity: 0.35;
  pointer-events: none;
}

.ambient-one {
  width: 14rem;
  height: 14rem;
  top: 2rem;
  left: -4rem;
  background: rgba(87, 208, 255, 0.35);
}

.ambient-two {
  width: 16rem;
  height: 16rem;
  bottom: 5rem;
  right: -5rem;
  background: rgba(176, 103, 255, 0.28);
}

.fireflies {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 0;
}

.firefly {
  position: absolute;
  display: block;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.95);
  box-shadow: 0 0 14px rgba(255, 255, 255, 0.9);
  animation: drift 10s ease-in-out infinite;
  opacity: 0.7;
}

@keyframes drift {
  0%, 100% {
    transform: translate3d(0, 0, 0) scale(0.8);
    opacity: 0.3;
  }
  50% {
    transform: translate3d(16px, -18px, 0) scale(1.15);
    opacity: 1;
  }
}

.topbar,
.content,
.footer {
  position: relative;
  z-index: 1;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.1rem;
  max-width: 1180px;
  margin: 0 auto;
}

.brand {
  color: #ffffff;
  text-decoration: none;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  font-size: 0.95rem;
}

.nav-links {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.nav-links a {
  text-decoration: none;
  color: rgba(247, 248, 255, 0.82);
  font-size: 0.9rem;
  padding: 0.45rem 0.7rem;
  border-radius: 999px;
  transition: background 0.25s ease, color 0.25s ease, transform 0.2s ease;
}

.nav-links a:hover,
.nav-links a.active {
  background: rgba(255, 255, 255, 0.16);
  color: #ffffff;
  transform: translateY(-1px);
}

.content {
  max-width: 1180px;
  margin: 0 auto;
  padding: 0 1rem 2rem;
}

.section {
  padding: 2.4rem 0 1rem;
}

.hero {
  display: grid;
  gap: 2rem;
  align-items: center;
  padding-top: 1.5rem;
}

.eyebrow {
  margin: 0 0 0.65rem;
  color: #7edcff;
  text-transform: uppercase;
  letter-spacing: 0.24em;
  font-size: 0.74rem;
  font-weight: 700;
}

.hero h1,
.section-heading h2 {
  margin: 0;
  font-size: clamp(1.9rem, 3.5vw, 3.1rem);
  line-height: 1.1;
}

.intro,
.glass-card p,
.hobby-card p,
.contact-card p {
  color: rgba(247, 248, 255, 0.86);
  line-height: 1.8;
  font-size: 0.98rem;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
  margin-top: 1.2rem;
}

.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  padding: 0.8rem 1.1rem;
  border-radius: 999px;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.button:hover {
  transform: translateY(-2px);
}

.button.primary {
  background: linear-gradient(90deg, #7edcff 0%, #a36cff 100%);
  color: #041018;
  box-shadow: 0 12px 30px rgba(122, 215, 255, 0.2);
}

.button.secondary {
  border: 1px solid rgba(255, 255, 255, 0.24);
  color: white;
  background: rgba(255, 255, 255, 0.07);
}

.hero-visual {
  display: flex;
  justify-content: center;
}

.portrait-frame {
  position: relative;
  width: min(290px, 78vw);
  aspect-ratio: 1;
  border-radius: 50%;
  padding: 0.8rem;
  background: linear-gradient(135deg, rgba(126, 220, 255, 0.35), rgba(163, 108, 255, 0.5));
  box-shadow: 0 20px 45px rgba(0, 0, 0, 0.25);
  animation: pulse 6s ease-in-out infinite;
}

.portrait-frame img {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: fill;
  display: block;
  border: 3px solid rgba(255, 255, 255, 0.55);
}

.starlight {
  position: absolute;
  inset: -0.65rem;
  border-radius: 50%;
  border: 1px solid rgba(255, 255, 255, 0.28);
  animation: rotate 8s linear infinite;
}

@keyframes pulse {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-6px); }
}

@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.glass-card,
.contact-card,
.hobby-card {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(18px);
  border: 1px solid rgba(255, 255, 255, 0.14);
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.2);
  border-radius: 24px;
}

.about-grid {
  display: grid;
  gap: 1rem;
  margin-top: 1.3rem;
}

.glass-card {
  padding: 1.25rem;
}

.glass-card h3,
.hobby-card h3,
.contact-card h3 {
  margin-top: 0;
  margin-bottom: 0.45rem;
  color: #dff8ff;
}

.hobbies-grid {
  display: grid;
  gap: 1rem;
  margin-top: 1.2rem;
}

.hobby-card {
  padding: 1.15rem;
  transition: transform 0.25s ease, border-color 0.25s ease;
}

.hobby-card:hover {
  transform: translateY(-4px);
  border-color: rgba(126, 220, 255, 0.6);
}

.hobby-icon {
  font-size: 1.4rem;
  display: inline-flex;
  margin-bottom: 0.55rem;
}

.contact-card {
  padding: 1.25rem;
  display: grid;
  gap: 1rem;
  margin-top: 1.2rem;
}

.contact-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  gap: 0.8rem;
}

.contact-list li {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.contact-list span:first-child {
  color: #7edcff;
  font-size: 0.76rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

.contact-list a {
  color: #ffffff;
  text-decoration: none;
}

.footer {
  text-align: center;
  padding: 1rem 1rem 2rem;
  color: rgba(247, 248, 255, 0.72);
  font-size: 0.9rem;
}

@media (min-width: 640px) {
  .topbar {
    padding: 1.2rem 1.5rem;
  }

  .content {
    padding: 0 1.5rem 2.5rem;
  }

  .hero {
    grid-template-columns: 1.1fr 0.9fr;
    gap: 2.6rem;
  }

  .about-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .contact-card {
    grid-template-columns: 1fr 1fr;
    align-items: start;
  }
}

@media (min-width: 900px) {
  .section {
    padding: 3rem 0 1.4rem;
  }

  .hobbies-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .left-card {
    margin-right: 1.5rem;
  }

  .right-card {
    margin-left: 1.5rem;
  }
}

@media (min-width: 1200px) {
  .content {
    padding: 0 2rem 3rem;
  }

  .hero h1 {
    max-width: 11ch;
  }
}
</style>