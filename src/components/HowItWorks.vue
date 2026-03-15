<template>
  <section class="how" id="proceso">
    <div class="container">
      <div class="section-header">
        <div class="section-label">⚙️ Proceso</div>
        <h2 class="section-title">Tu web en <span>4 pasos simples</span></h2>
        <p class="section-subtitle">
          Sin reuniones interminables ni tecnicismos. Solo contanos tu idea y nosotros nos encargamos del resto.
        </p>
      </div>

      <div class="steps" id="steps">
        <div class="steps__line"></div>
        <div
          v-for="(step, i) in steps"
          :key="step.title"
          class="step"
          :id="`step-${i + 1}`"
        >
          <div class="step__number">{{ String(i + 1).padStart(2, '0') }}</div>
          <div class="step__card glass-card">
            <div class="step__icon">{{ step.icon }}</div>
            <h3 class="step__title">{{ step.title }}</h3>
            <p class="step__desc">{{ step.desc }}</p>
            <div class="step__time">
              <span class="time-dot"></span>
              {{ step.time }}
            </div>
          </div>
        </div>
      </div>

      <!-- CTA Banner -->
      <div class="how__cta" id="how-cta">
        <div class="how__cta-content">
          <h3>¿Listo para tener tu web?</h3>
          <p>Mandanos un mensaje y en menos de 24hs te respondemos con una propuesta.</p>
        </div>
        <a href="#contacto" class="btn btn-accent btn-lg">🚀 Quiero arrancar ya</a>
      </div>
    </div>
  </section>
</template>

<script setup>
const steps = [
  {
    icon: '💬',
    title: 'Nos contás tu idea',
    desc: 'Completás un formulario rápido o nos mandás un WhatsApp. Nos contás qué necesitás, tu negocio y tu estilo.',
    time: 'Día 1 · Solo 5 minutos'
  },
  {
    icon: '🎨',
    title: 'Diseñamos tu propuesta',
    desc: 'En 48hs te enviamos el diseño de tu web para que lo apruebes. Ajustamos hasta que te encante.',
    time: 'Día 2-3 · Sin costo adicional'
  },
  {
    icon: '⚙️',
    title: 'Desarrollamos tu web',
    desc: 'Con tu aprobación, desarrollamos el sitio completo. Ves el avance en tiempo real con link de preview.',
    time: 'Día 3-5 · Acceso en vivo'
  },
  {
    icon: '🚀',
    title: 'Lanzamos online',
    desc: 'Publicamos tu web en internet, configuramos el dominio y te entregamos todo. ¡Tu negocio ya está online!',
    time: 'Día 5-7 · Soporte incluido'
  }
]
</script>

<style scoped>
.how {
  padding: var(--section-py) 0;
  background: var(--clr-bg);
  position: relative;
}

.section-header {
  text-align: center;
  margin-bottom: 64px;
}

.section-subtitle {
  max-width: 520px;
  margin: 0 auto;
}

.steps {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 24px;
  position: relative;
  margin-bottom: 72px;
}

.steps__line {
  position: absolute;
  top: 24px;
  left: calc(12.5% + 12px);
  right: calc(12.5% + 12px);
  height: 2px;
  background: linear-gradient(90deg, var(--clr-primary), var(--clr-accent));
  border-radius: 2px;
  opacity: 0.4;
}

.step {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  position: relative;
}

.step__number {
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--gradient-primary);
  border-radius: 50%;
  font-family: 'Outfit', sans-serif;
  font-weight: 800;
  font-size: 0.9rem;
  color: white;
  z-index: 1;
  flex-shrink: 0;
  box-shadow: 0 0 20px rgba(0,180,216,0.4);
}

.step__card {
  padding: 28px 24px;
  width: 100%;
  text-align: center;
}

.step__icon {
  font-size: 2.2rem;
  margin-bottom: 16px;
}

.step__title {
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 12px;
  color: var(--clr-text-light);
}

.step__desc {
  font-size: 0.875rem;
  color: var(--clr-text-muted);
  line-height: 1.65;
  margin-bottom: 16px;
}

.step__time {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 0.78rem;
  font-weight: 600;
  color: var(--clr-primary);
  background: rgba(0, 180, 216, 0.1);
  border-radius: 100px;
  padding: 4px 12px;
}

.time-dot {
  width: 6px;
  height: 6px;
  background: var(--clr-primary);
  border-radius: 50%;
}

/* CTA Banner */
.how__cta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  background: linear-gradient(135deg, rgba(0,180,216,0.12) 0%, rgba(255,107,53,0.08) 100%);
  border: 1px solid rgba(0,180,216,0.25);
  border-radius: var(--radius-lg);
  padding: 40px 48px;
}

.how__cta-content h3 {
  font-size: 1.6rem;
  font-weight: 800;
  margin-bottom: 8px;
}

.how__cta-content p {
  color: var(--clr-text-muted);
  font-size: 1rem;
}

@media (max-width: 900px) {
  .steps {
    grid-template-columns: 1fr 1fr;
  }

  .steps__line { display: none; }
}

@media (max-width: 600px) {
  .steps {
    grid-template-columns: 1fr;
  }

  .how__cta {
    flex-direction: column;
    text-align: center;
    padding: 32px 24px;
  }
}
</style>
