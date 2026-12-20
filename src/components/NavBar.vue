<template>
  <header class="nav">
    <a href="#home" class="brand">Bimo Prakoso</a>
    <span class="status"><i></i>Available for freelance</span>
    <nav>
      <a href="#work">Work</a>
      <a href="#experience">Experience</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>
</template>

<style scoped>
.nav {
  position: fixed;
  inset: 0 0 auto 0;
  z-index: 100;
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  padding: 20px clamp(20px, 4vw, 48px);
  font-size: .85rem;
  text-transform: uppercase;
  letter-spacing: .04em;
  background: rgba(239, 236, 230, .92);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid rgba(20, 20, 20, .12);
  color: #141414;
}
.nav a { color: inherit; text-decoration: none; }
.brand { font-weight: 600; }
.status { display: flex; align-items: center; gap: 8px; }
.status i {
  width: 8px; height: 8px; border-radius: 50%;
  background: #3ddc84;
  animation: pulse 2s infinite;
}
@keyframes pulse { 50% { opacity: .3; } }
nav { display: flex; gap: 24px; justify-content: flex-end; }
nav a { position: relative; }
nav a::after {
  content: ''; position: absolute; left: 0; bottom: -2px;
  width: 100%; height: 1px; background: currentColor;
  transform: scaleX(0); transform-origin: right; transition: transform .3s;
}
nav a:hover::after { transform: scaleX(1); transform-origin: left; }
@media (max-width: 900px) {
  .nav { grid-template-columns: 1fr auto; }
  .status { display: none; }
}
@media (max-width: 700px) {
  nav { gap: 14px; }
}
</style>
