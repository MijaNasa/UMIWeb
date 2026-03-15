<template>
  <section class="hero" id="inicio">
    <!-- Background Orbs -->
    <div class="orb orb--1" style="width:600px;height:600px;top:-200px;left:-150px;background:var(--clr-primary-dark);"></div>
    <div class="orb orb--2" style="width:400px;height:400px;top:200px;right:-100px;background:#7b2d8b;animation-delay:-4s;"></div>
    <div class="orb orb--3" style="width:300px;height:300px;bottom:0;left:40%;background:var(--clr-accent);animation-delay:-2s;"></div>

    <!-- Grid lines decoration -->
    <div class="hero__grid"></div>

    <div class="container hero__container">
      <div class="hero__content">
        <div class="hero__badge" id="hero-badge">
          <span class="badge-dot"></span>
          Lanzamiento: precios especiales activos
        </div>

        <h1 class="hero__title" id="hero-title">
          Tu página web<br/>
          <span class="text-gradient">lista en días,</span><br/>
          no en meses
        </h1>

        <p class="hero__subtitle" id="hero-subtitle">
          Creamos sitios web <strong>profesionales, rápidos y económicos</strong> para emprendedores y negocios. Sin complicaciones, sin demoras, entrega garantizada.
        </p>

        <div class="hero__stats" id="hero-stats">
          <div class="stat">
            <span class="stat__number">150+</span>
            <span class="stat__label">Webs entregadas</span>
          </div>
          <div class="stat-divider"></div>
          <div class="stat">
            <span class="stat__number">3-5</span>
            <span class="stat__label">Días de entrega</span>
          </div>
          <div class="stat-divider"></div>
          <div class="stat">
            <span class="stat__number">100%</span>
            <span class="stat__label">Satisfacción</span>
          </div>
        </div>

        <div class="hero__actions" id="hero-actions">
          <a
            href="https://wa.me/5493412114056?text=Hola!%20Quiero%20una%20web%20con%20TuWebExpress%20%F0%9F%9A%80"
            target="_blank"
            rel="noopener"
            class="btn btn-accent btn-lg"
            id="hero-cta-main"
          >
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor" style="flex-shrink:0">
              <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
            </svg>
            Consultá por WhatsApp
          </a>
          <a href="#consulta" class="btn btn-ghost btn-lg" id="hero-cta-secondary">
            Cómo funciona →
          </a>
        </div>

        <!-- Trust badges -->
        <div class="hero__trust" id="hero-trust">
          <div class="trust-item">
            <span>✅</span> Sin pago por adelantado
          </div>
          <div class="trust-item">
            <span>⚡</span> Resultados en 72hs
          </div>
          <div class="trust-item">
            <span>🔒</span> Satisfacción garantizada
          </div>
        </div>
      </div>

      <!-- Hero visual -->
      <div class="hero__visual" id="hero-visual">
        <div class="browser-mockup">
          <div class="browser-bar">
            <div class="browser-dots">
              <span></span><span></span><span></span>
            </div>
            <div class="browser-url">tuwebexpress.com/tu-negocio</div>
          </div>
          <div class="browser-content">
            <div class="mock-hero-block"></div>
            <div class="mock-nav"></div>
            <div class="mock-section">
              <div class="mock-title-lg"></div>
              <div class="mock-title-md"></div>
              <div class="mock-buttons">
                <div class="mock-btn mock-btn--primary"></div>
                <div class="mock-btn mock-btn--ghost"></div>
              </div>
            </div>
            <div class="mock-cards">
              <div class="mock-card" v-for="i in 3" :key="i"></div>
            </div>
          </div>
        </div>
        <!-- Floating elements -->
        <div class="floating-badge floating-badge--1">
          <span>⚡</span>
          <div>
            <strong>Entregado!</strong>
            <small>En solo 3 días</small>
          </div>
        </div>
        <div class="floating-badge floating-badge--2">
          <span>⭐</span>
          <div>
            <strong>5.0 / 5.0</strong>
            <small>150+ clientes felices</small>
          </div>
        </div>
      </div>
    </div>

    <!-- Wave divider -->
    <div class="hero__wave">
      <svg viewBox="0 0 1200 80" preserveAspectRatio="none">
        <path d="M0,40 C300,80 900,0 1200,40 L1200,80 L0,80 Z" fill="#161b22"/>
      </svg>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding: 140px 0 80px;
  overflow: hidden;
  background: var(--gradient-hero);
}

.hero__grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(0,180,216,0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,180,216,0.05) 1px, transparent 1px);
  background-size: 60px 60px;
  mask-image: radial-gradient(ellipse at center, transparent 20%, black 100%);
}

.hero__container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
  position: relative;
  z-index: 1;
}

.hero__badge {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background: rgba(255, 107, 53, 0.12);
  border: 1px solid rgba(255, 107, 53, 0.3);
  color: var(--clr-accent);
  padding: 8px 18px;
  border-radius: 100px;
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 24px;
  width: fit-content;
  animation: fadeInUp 0.6s ease both;
}

.badge-dot {
  width: 8px;
  height: 8px;
  background: var(--clr-accent);
  border-radius: 50%;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.5; transform: scale(1.4); }
}

.hero__title {
  font-size: clamp(2.5rem, 5vw, 4rem);
  font-weight: 900;
  line-height: 1.1;
  margin-bottom: 24px;
  animation: fadeInUp 0.6s 0.1s ease both;
}

.hero__subtitle {
  font-size: 1.15rem;
  color: var(--clr-text-muted);
  line-height: 1.7;
  margin-bottom: 36px;
  animation: fadeInUp 0.6s 0.2s ease both;
}

.hero__subtitle strong {
  color: var(--clr-text);
}

.hero__stats {
  display: flex;
  align-items: center;
  gap: 24px;
  margin-bottom: 40px;
  animation: fadeInUp 0.6s 0.3s ease both;
}

.stat {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.stat__number {
  font-family: 'Outfit', sans-serif;
  font-size: 1.8rem;
  font-weight: 800;
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.stat__label {
  font-size: 0.78rem;
  color: var(--clr-text-muted);
  white-space: nowrap;
}

.stat-divider {
  width: 1px;
  height: 36px;
  background: var(--clr-border);
}

.hero__actions {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  margin-bottom: 32px;
  animation: fadeInUp 0.6s 0.4s ease both;
}

.hero__trust {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  animation: fadeInUp 0.6s 0.5s ease both;
}

.trust-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.85rem;
  color: var(--clr-text-muted);
}

/* Browser Mockup */
.hero__visual {
  position: relative;
  animation: fadeInLeft 0.8s 0.3s ease both;
}

.browser-mockup {
  background: var(--clr-card);
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  overflow: hidden;
  box-shadow: var(--shadow-card), var(--shadow-glow);
  transform: perspective(1200px) rotateY(-6deg) rotateX(4deg);
  transition: transform 0.5s ease;
}

.browser-mockup:hover {
  transform: perspective(1200px) rotateY(-2deg) rotateX(1deg);
}

.browser-bar {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  background: rgba(255,255,255,0.04);
  border-bottom: 1px solid var(--clr-border);
}

.browser-dots {
  display: flex;
  gap: 6px;
}

.browser-dots span {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: rgba(255,255,255,0.2);
}

.browser-dots span:nth-child(1) { background: #ff5f57; }
.browser-dots span:nth-child(2) { background: #febc2e; }
.browser-dots span:nth-child(3) { background: #28c840; }

.browser-url {
  flex: 1;
  background: rgba(255,255,255,0.05);
  border-radius: 6px;
  padding: 4px 12px;
  font-size: 0.78rem;
  color: var(--clr-text-muted);
}

.browser-content {
  padding: 0;
  min-height: 340px;
}

.mock-hero-block {
  width: 100%;
  height: 120px;
  background: linear-gradient(135deg, rgba(0,180,216,0.15), rgba(119,0,182,0.1));
  position: relative;
  overflow: hidden;
}

.mock-hero-block::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(90deg, transparent 0%, rgba(255,255,255,0.05) 50%, transparent 100%);
  animation: shimmer 2s infinite;
  background-size: 1000px 100%;
}

.mock-nav {
  height: 40px;
  background: rgba(255,255,255,0.03);
  border-bottom: 1px solid var(--clr-border);
  margin-top: -40px;
}

.mock-section {
  padding: 24px;
}

.mock-title-lg {
  height: 14px;
  width: 70%;
  background: rgba(255,255,255,0.12);
  border-radius: 4px;
  margin-bottom: 10px;
}

.mock-title-md {
  height: 10px;
  width: 50%;
  background: rgba(255,255,255,0.07);
  border-radius: 4px;
  margin-bottom: 20px;
}

.mock-buttons {
  display: flex;
  gap: 8px;
  margin-bottom: 24px;
}

.mock-btn {
  height: 32px;
  border-radius: 100px;
}

.mock-btn--primary {
  width: 120px;
  background: var(--gradient-primary);
  opacity: 0.7;
}

.mock-btn--ghost {
  width: 90px;
  background: rgba(255,255,255,0.08);
}

.mock-cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  padding: 0 24px 24px;
}

.mock-card {
  height: 60px;
  background: rgba(255,255,255,0.05);
  border-radius: 8px;
  border: 1px solid var(--clr-border);
}

/* Floating badges */
.floating-badge {
  position: absolute;
  display: flex;
  align-items: center;
  gap: 10px;
  background: rgba(28,35,51,0.95);
  backdrop-filter: blur(16px);
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-sm);
  padding: 10px 16px;
  box-shadow: var(--shadow-card);
  animation: float 6s ease-in-out infinite;
  white-space: nowrap;
}

.floating-badge span {
  font-size: 1.4rem;
}

.floating-badge strong, .floating-badge small {
  display: block;
  line-height: 1.3;
}

.floating-badge strong {
  font-family: 'Outfit', sans-serif;
  font-size: 0.9rem;
  color: var(--clr-text);
}

.floating-badge small {
  font-size: 0.75rem;
  color: var(--clr-text-muted);
}

.floating-badge--1 {
  bottom: 30px;
  left: -30px;
  animation-delay: 0s;
  border-color: rgba(6, 214, 160, 0.3);
}

.floating-badge--2 {
  top: 20px;
  right: -20px;
  animation-delay: -3s;
  border-color: rgba(255, 107, 53, 0.3);
}

/* Wave */
.hero__wave {
  position: absolute;
  bottom: -1px;
  left: 0;
  right: 0;
  height: 80px;
}

.hero__wave svg {
  width: 100%;
  height: 100%;
}

@media (max-width: 900px) {
  .hero__container {
    grid-template-columns: 1fr;
    text-align: center;
  }

  .hero__badge { margin: 0 auto 24px; }
  .hero__stats { justify-content: center; }
  .hero__actions { justify-content: center; }
  .hero__trust { justify-content: center; }
  .hero__visual { display: none; }
}
</style>
