<template>
  <div class="page-shell">
    <div class="ambient ambient-one" />
    <div class="ambient ambient-two" />
    
    <div class="fireflies" aria-hidden="true">
      <span class="firefly f1"></span>
      <span class="firefly f2"></span>
      <span class="firefly f3"></span>
      <span class="firefly f4"></span>
      <span class="firefly f5"></span>
      <span class="firefly f6"></span>
      <span class="firefly f7"></span>
      <span class="firefly f8"></span>
    </div>

    <header class="topbar">
      <a href="#home" class="brand">Julienne</a>
      <nav class="nav-links" aria-label="Primary navigation">
        <a href="#home" class="nav-item">Home<span class="indicator"></span></a>
        <a href="#about" class="nav-item">About<span class="indicator"></span></a>
        <a href="#projects" class="nav-item">Hobbies<span class="indicator"></span></a>
        <a href="#contact" class="nav-item">Contact<span class="indicator"></span></a>
      </nav>
    </header>

    <main class="content">
      <section id="home" class="hero section">
        <div class="hero-copy">
          <p class="eyebrow">BSIT • BLOCK-3A • STUDENT</p>
          <h1>Hi, I'm Julienne J. Layon.</h1>
          <p class="intro">A BSIT student who believes great websites should feel clear, personal, and welcoming. I’m learning to turn ideas into polished digital experiences one project at a time.</p>
          <div class="hero-actions">
            <a href="#about" class="button primary">Explore my story</a>
            <a href="#contact" class="button secondary">Let’s connect</a>
          </div>
        </div>

        <div class="hero-visual" aria-label="Portrait photo">
          <div class="portrait-container">
            <div class="star-orbit-layer">
              <span class="star star-top">✦</span>
              <span class="star star-bottom">✦</span>
            </div>
            
            <div class="portrait-frame">
              <img src="/portrait.jpg" alt="Photo of Julienne" />
            </div>
          </div>
        </div>
      </section>

      <section id="about" class="section about-card">
        <div class="section-heading">
          <p class="eyebrow">About Me</p>
          <h2>Driven by curiosity and a like for learning.</h2>
        </div>
        <div class="about-grid">
          <article class="glass-card">
            <h3>My About</h3>
            <p>I’m a third year BSIT student at Consolatrix College of Toledo City, Inc., pursuing a future in web development and software engineering. My goal is to keep learning through real-world projects, and continuous practice.</p>
          </article>
          <article class="glass-card">
            <h3>What fuels me</h3>
            <p>I enjoy turning ideas into clean interfaces, and learning how thoughtful design can make technology feel more human.</p>
          </article>
        </div>
      </section>

      <section id="projects" class="section hobbies-section">
        <div class="section-heading">
          <p class="eyebrow">Hobbies</p>
          <h2>Small joys that inspire my creative rhythm.</h2>
        </div>

        <div class="hobbies-grid">
          <article class="hobby-card"><span class="hobby-icon">🎵</span><h3>Music</h3><p>I enjoy listening to music because it helps me relax and feel more inspired.</p></article>
          <article class="hobby-card"><span class="hobby-icon">📚</span><h3>Bookworm</h3><p>I love reading books and discovering new ideas, stories, and perspectives.</p></article>
          <article class="hobby-card"><span class="hobby-icon">🛵</span><h3>Riding</h3><p>Riding gives me space to clear my mind and enjoy the world around me.</p></article>
          <article class="hobby-card"><span class="hobby-icon">📖</span><h3>Manhwa</h3><p>I enjoy the immersive stories and distinctive artwork that manhwa offers.</p></article>
          <article class="hobby-card"><span class="hobby-icon">🌙</span><h3>Watching Anime</h3><p>Anime is a fun way to unwind and appreciate compelling characters and worlds.</p></article>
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
            <li><span>Phone</span><a href="tel:+639674597764">+63 967 459 7764</a></li>
            <li><span>Email</span><a href="mailto:juliennelayon@gmail.com">juliennelayon@gmail.com</a></li>
            <li><span>Facebook</span><span>Julienne Layon</span></li>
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
// Clear, static, and zero compilation variables to prevent any framework type errors
</script>

<style scoped>
/* SMOOTH SCROLL */
:global(html) {
  scroll-behavior: smooth !important;
}
:global(body) {
  margin: 0;
  font-family: 'Inter', 'Segoe UI', Roboto, sans-serif;
  background: #06111d;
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
  width: 100%;
  background:
    radial-gradient(circle at top left, rgba(122, 215, 255, 0.15), transparent 35%),
    radial-gradient(circle at bottom right, rgba(165, 102, 255, 0.15), transparent 35%),
    linear-gradient(135deg, #06111d 0%, #0f2334 100%);
}

/* PURE CSS FIREFLIES */
.fireflies {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 1;
}
.firefly {
  position: absolute;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.85);
  box-shadow: 0 0 12px rgba(255, 255, 255, 0.9);
  animation: drift 10s ease-in-out infinite;
}
.f1 { left: 15%; top: 20%; animation-delay: 0s; }
.f2 { left: 75%; top: 15%; animation-delay: 1.5s; animation-duration: 8s; }
.f3 { left: 45%; top: 60%; animation-delay: 3s; animation-duration: 12s; }
.f4 { left: 85%; top: 70%; animation-delay: 0.5s; }
.f5 { left: 10%; top: 80%; animation-delay: 4s; }
.f6 { left: 60%; top: 35%; animation-delay: 2.5s; }
.f7 { left: 30%; top: 10%; animation-delay: 5s; }
.f8 { left: 90%; top: 40%; animation-delay: 1s; }

@keyframes drift {
  0%, 100% { transform: translate(0, 0) scale(0.8); opacity: 0.3; }
  50% { transform: translate(25px, -25px) scale(1.2); opacity: 0.9; }
}

/* FIXED NAVBAR */
.topbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 2000;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  background: rgba(6, 17, 29, 0.95); 
  backdrop-filter: blur(15px);
  -webkit-backdrop-filter: blur(15px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
}
.brand {
  color: #ffffff;
  text-decoration: none;
  font-weight: 700;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  font-size: 1rem;
}
.nav-links {
  display: flex;
  gap: 1.2rem;
}
.nav-item {
  position: relative;
  text-decoration: none;
  color: rgba(247, 248, 255, 0.7);
  font-size: 0.85rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 0.4rem 0;
  transition: color 0.3s ease;
}
.nav-item:hover { color: #7edcff; }
.nav-item .indicator {
  position: absolute;
  bottom: 0;
  left: 50%;
  width: 0;
  height: 2px;
  background: linear-gradient(90deg, #7edcff, #a36cff);
  transition: width 0.3s ease, left 0.3s ease;
}
.nav-item:hover .indicator { width: 100%; left: 0; }

.content {
  max-width: 1140px;
  margin: 0 auto;
  padding: 85px 1.2rem 3rem;
}
.section { padding: 4rem 0 2rem; }
.hero { display: grid; gap: 3rem; align-items: center; }
.eyebrow {
  margin: 0 0 0.8rem;
  color: #7edcff;
  text-transform: uppercase;
  letter-spacing: 0.25em;
  font-size: 0.75rem;
  font-weight: 700;
}
.hero h1, .section-heading h2 {
  margin: 0;
  font-size: clamp(2rem, 5vw, 3.2rem);
  line-height: 1.15;
  font-weight: 700;
}
.intro, .glass-card p, .hobby-card p, .contact-card p {
  color: rgba(247, 248, 255, 0.8);
  line-height: 1.8;
  font-size: 0.95rem;
}
.hero-actions { display: flex; flex-wrap: wrap; gap: 1rem; margin-top: 1.5rem; }
.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  padding: 0.85rem 1.5rem;
  border-radius: 999px;
  font-size: 0.9rem;
  font-weight: 500;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.button:hover { transform: translateY(-2px); }
.button.primary {
  background: linear-gradient(90deg, #7edcff 0%, #a36cff 100%);
  color: #041018;
  box-shadow: 0 10px 25px rgba(122, 215, 255, 0.25);
}
.button.secondary {
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: white;
  background: rgba(255, 255, 255, 0.05);
}

.hero-visual { display: flex; justify-content: center; }
.portrait-container { position: relative; width: min(290px, 68vw); aspect-ratio: 1; }

/* PORTRAIT CARD WITH BOUNCING FLOATING ANIMATION */
.portrait-frame {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  padding: 0.6rem;
  background: linear-gradient(135deg, rgba(126, 220, 255, 0.4), rgba(163, 108, 255, 0.4));
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.3);
  animation: float-pulse 6s ease-in-out infinite;
  position: relative;
  z-index: 5;
}
.portrait-frame img {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: fill;
  display: block;
  border: 3px solid rgba(255, 255, 255, 0.8);
}

/* SLOW-MOTION LAYER FOR THE TWIN STARS */
.star-orbit-layer {
  position: absolute;
  inset: -1.5rem;
  border-radius: 50%;
  pointer-events: none;
  z-index: 1;
  animation: slow-orbit-rotate 32s linear infinite; /* Slow-mo orbit rotation */
}
.star {
  position: absolute;
  font-size: 1.8rem;
  line-height: 1;
  user-select: none;
}
.star-top {
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  color: #7edcff;
  text-shadow: 0 0 15px #7edcff, 0 0 25px #a36cff;
}
.star-bottom {
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  color: #a36cff;
  text-shadow: 0 0 15px #a36cff, 0 0 25px #7edcff;
}

@keyframes float-pulse {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
@keyframes slow-orbit-rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

/* CARDS CORE STRUCTURE */
.glass-card, .contact-card, .hobby-card {
  background: rgba(255, 255, 255, 0.03);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 20px;
}
.about-grid { display: grid; gap: 1.5rem; margin-top: 1.5rem; }
.glass-card { padding: 1.8rem; }
.glass-card h3, .hobby-card h3, .contact-card h3 {
  margin-top: 0;
  margin-bottom: 0.6rem;
  color: #ffffff;
  font-size: 1.2rem;
}
.hobbies-grid { display: grid; gap: 1.5rem; margin-top: 1.5rem; }
.hobby-card { padding: 1.6rem; transition: transform 0.25s ease, border-color 0.25s ease; }
.hobby-card:hover { transform: translateY(-3px); border-color: rgba(126, 220, 255, 0.4); }
.hobby-icon { font-size: 1.6rem; display: inline-flex; margin-bottom: 0.6rem; }
.contact-card { padding: 1.8rem; display: grid; gap: 2rem; margin-top: 1.5rem; }
.contact-list { list-style: none; padding: 0; margin: 0; display: grid; gap: 1rem; }
.contact-list li { display: flex; flex-direction: column; gap: 0.2rem; }
.contact-list span:first-child {
  color: #7edcff;
  font-size: 0.75rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  font-weight: 600;
}
.contact-list a { color: #ffffff; text-decoration: none; font-size: 1rem; transition: color 0.2s ease; }
.contact-list a:hover { color: #a36cff; }

.ambient {
  position: absolute;
  border-radius: 50%;
  filter: blur(70px);
  opacity: 0.25;
  pointer-events: none;
}
.ambient-one { width: 15rem; height: 15rem; top: 5rem; left: -5rem; background: #57d0ff; }
.ambient-two { width: 15rem; height: 15rem; bottom: 5rem; right: -5rem; background: #b067ff; }

.footer {
  text-align: center;
  padding: 2.5rem 1rem;
  color: rgba(247, 248, 255, 0.5);
  font-size: 0.85rem;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  margin-top: 3rem;
}

/* RESPONSIVE QUERIES */
@media (min-width: 650px) {
  .topbar { padding: 1.2rem 3rem; }
  .nav-links { gap: 2rem; }
  .content { padding-top: 95px; }
  .hero { grid-template-columns: 1.2fr 0.8fr; gap: 4rem; }
  .about-grid { grid-template-columns: repeat(2, 1fr); }
  .hobbies-grid { grid-template-columns: repeat(2, 1fr); }
  .contact-card { grid-template-columns: 1fr 1fr; }
}
@media (min-width: 950px) {
  .hobbies-grid { grid-template-columns: repeat(3, 1fr); }
}
</style>