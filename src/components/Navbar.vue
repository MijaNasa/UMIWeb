<template>
  <header class="navbar" :class="{ 'navbar--scrolled': isScrolled, 'navbar--open': menuOpen }">
    <div class="container navbar__inner">
      <!-- Logo -->
      <a href="#" class="navbar__logo" id="navbar-logo">
        <div class="logo-icon">
          <svg width="28" height="28" viewBox="0 0 28 28" fill="none">
            <path d="M14 2L26 8V20L14 26L2 20V8L14 2Z" fill="url(#grad1)" />
            <path d="M14 7L21 11V17L14 21L7 17V11L14 7Z" fill="white" opacity="0.15"/>
            <text x="9" y="17" fill="white" font-size="9" font-weight="bold" font-family="Outfit">W</text>
            <defs>
              <linearGradient id="grad1" x1="2" y1="2" x2="26" y2="26" gradientUnits="userSpaceOnUse">
                <stop offset="0%" stop-color="#00b4d8"/>
                <stop offset="100%" stop-color="#0077b6"/>
              </linearGradient>
            </defs>
          </svg>
        </div>
        <span class="logo-text">
          <span class="logo-tu">UMI</span><span class="logo-web">Web</span><span class="logo-express">Express</span>
        </span>
      </a>

      <!-- Desktop Nav -->
      <nav class="navbar__nav" id="desktop-nav">
        <a href="#servicios" class="nav-link" id="nav-servicios">Servicios</a>
        <a href="#portfolio" class="nav-link" id="nav-portfolio">Proyectos</a>
        <a href="#proceso" class="nav-link" id="nav-proceso">Proceso</a>
        <a href="#contacto" class="nav-link" id="nav-contacto">Contacto</a>
      </nav>

      <!-- CTA -->
      <div class="navbar__cta">
        <a href="https://wa.me/5493412114056?text=Hola!%20Quiero%20una%20web%20%F0%9F%9A%80" target="_blank" rel="noopener" class="btn btn-primary" id="navbar-cta">
          <span>💬</span> Consultar por WA
        </a>
        <button class="hamburger" :class="{ 'is-active': menuOpen }" @click="toggleMenu" id="hamburger-btn" aria-label="Menú">
          <span></span><span></span><span></span>
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div class="mobile-menu" :class="{ 'is-open': menuOpen }">
      <a href="#servicios" class="mobile-link" @click="closeMenu">Servicios</a>
      <a href="#portfolio" class="mobile-link" @click="closeMenu">Proyectos</a>
      <a href="#proceso" class="mobile-link" @click="closeMenu">Proceso</a>
      <a href="#contacto" class="mobile-link" @click="closeMenu">Contacto</a>
      <a href="#contacto" class="btn btn-accent btn-lg" @click="closeMenu">🚀 ¡Quiero mi web!</a>
    </div>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const menuOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 40
}

const toggleMenu = () => { menuOpen.value = !menuOpen.value }
const closeMenu = () => { menuOpen.value = false }

onMounted(() => window.addEventListener('scroll', handleScroll))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 20px 0;
  transition: var(--transition);
}

.navbar--open {
  background: rgba(13, 17, 23, 0.97);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
}

.navbar--scrolled {
  background: rgba(13, 17, 23, 0.92);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--clr-border);
  padding: 12px 0;
  box-shadow: 0 4px 30px rgba(0,0,0,0.3);
}

.navbar__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.navbar__logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo-icon {
  flex-shrink: 0;
}

.logo-text {
  font-family: 'Outfit', sans-serif;
  font-size: 1.5rem;
  font-weight: 800;
  letter-spacing: -0.02em;
}

.logo-tu { color: var(--clr-text-muted); }
.logo-web { color: var(--clr-primary); }
.logo-express {
  background: linear-gradient(90deg, #7ecf00, #c8e600);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.navbar__nav {
  display: flex;
  align-items: center;
  gap: 8px;
}

.nav-link {
  padding: 8px 16px;
  border-radius: 100px;
  font-weight: 500;
  font-size: 0.95rem;
  color: var(--clr-text-muted);
  transition: var(--transition);
}

.nav-link:hover {
  background: rgba(255,255,255,0.05);
  color: var(--clr-text);
}

.navbar__cta {
  display: flex;
  align-items: center;
  gap: 12px;
}

/* Hamburger */
.hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 6px;
}

.hamburger span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--clr-text);
  border-radius: 2px;
  transition: var(--transition);
}

.hamburger.is-active span:nth-child(1) { transform: rotate(45deg) translate(5px, 5px); }
.hamburger.is-active span:nth-child(2) { opacity: 0; }
.hamburger.is-active span:nth-child(3) { transform: rotate(-45deg) translate(5px, -5px); }

/* Mobile menu */
.mobile-menu {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  padding: 0 24px;
  overflow: hidden;
  max-height: 0;
  transition: max-height 0.4s ease, padding 0.4s ease;
}

.mobile-menu.is-open {
  max-height: 600px;
  padding: 0 24px 24px;
}

.mobile-link {
  width: 100%;
  text-align: center;
  padding: 14px;
  border-radius: var(--radius-sm);
  font-weight: 500;
  color: var(--clr-text-muted);
  transition: var(--transition);
}

.mobile-link:hover {
  background: rgba(255,255,255,0.05);
  color: var(--clr-text);
}

@media (max-width: 768px) {
  .navbar__nav { display: none; }
  .hamburger { display: flex; }
  .navbar__cta .btn { display: none; }
}
</style>
