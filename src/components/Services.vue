<template>
  <section class="services" id="servicios">
    <div class="container">
      <div class="section-header">
        <div class="section-label">💰 Precios</div>
        <h2 class="section-title">Planes hechos para <span>tu bolsillo</span></h2>
        <p class="section-subtitle">
          Sin costos ocultos, sin letras chicas. Elegís tu plan y en días tenés tu web online.
        </p>
      </div>

      <!-- Toggle mensual/anual -->
      <div class="billing-toggle" id="billing-toggle">
        <span :class="{ active: !isAnual }">Pago único</span>
        <button class="toggle-btn" :class="{ active: isAnual }" @click="isAnual = !isAnual" id="toggle-billing">
          <span class="toggle-knob"></span>
        </button>
        <span :class="{ active: isAnual }">Con hosting anual <span class="badge-save">Ahorrás 30%</span></span>
      </div>

      <div class="services__grid" id="services-grid">
        <div
          v-for="(plan, i) in plans"
          :key="plan.name"
          class="plan-card"
          :class="{ 'plan-card--featured': plan.featured }"
          :id="`plan-${plan.name.toLowerCase()}`"
        >
          <div v-if="plan.featured" class="plan-popular">⭐ Más popular</div>

          <div class="plan-icon">{{ plan.icon }}</div>
          <h3 class="plan-name">{{ plan.name }}</h3>
          <p class="plan-desc">{{ plan.desc }}</p>

          <div class="plan-price">
            <span class="price-currency">$</span>
            <span class="price-amount">{{ isAnual ? plan.priceAnual : plan.price }}</span>
            <span class="price-period">USD</span>
          </div>
          <p class="price-note">{{ isAnual ? 'Incluye hosting 1 año' : 'Pago único, sin sorpresas' }}</p>

          <ul class="plan-features">
            <li v-for="feat in plan.features" :key="feat" class="plan-feature">
              <span class="feat-check">✓</span> {{ feat }}
            </li>
          </ul>

          <a :href="plan.ctaLink" :id="`plan-cta-${plan.name.toLowerCase()}`"
            class="btn plan-cta"
            :class="plan.featured ? 'btn-primary' : 'btn-ghost'">
            {{ plan.cta }}
          </a>
        </div>
      </div>

      <!-- Extras -->
      <div class="extras" id="extras">
        <h3 class="extras__title">Servicios adicionales</h3>
        <div class="extras__grid">
          <div v-for="extra in extras" :key="extra.name" class="extra-item" :id="`extra-${extra.name.toLowerCase().replace(/ /g,'-')}`">
            <span class="extra-icon">{{ extra.icon }}</span>
            <div>
              <strong>{{ extra.name }}</strong>
              <span class="extra-price">+ ${{ extra.price }} USD</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const isAnual = ref(false)

const plans = [
  {
    name: 'Starter',
    icon: '🌱',
    desc: 'Ideal para emprendedores y profesionales que arrancan.',
    price: 149,
    priceAnual: 99,
    featured: false,
    cta: 'Empezar →',
    ctaLink: '#contacto',
    features: [
      'Hasta 5 secciones',
      'Diseño profesional personalizado',
      'Mobile-first y responsive',
      'Formulario de contacto',
      'Integración con redes sociales',
      'Entrega en 3-5 días',
      '1 revisión incluida',
    ]
  },
  {
    name: 'Pro',
    icon: '🚀',
    desc: 'El más elegido por negocios que quieren impactar.',
    price: 299,
    priceAnual: 199,
    featured: true,
    cta: '¡Lo quiero ya! →',
    ctaLink: '#contacto',
    features: [
      'Hasta 10 secciones',
      'Diseño premium a medida',
      'AnimAciones y micro-interacciones',
      'Galería / Portfolio',
      'Blog integrado',
      'SEO optimizado',
      'WhatsApp flotante',
      'Entrega en 5-7 días',
      '3 revisiones incluidas',
    ]
  },
  {
    name: 'Tienda',
    icon: '🛒',
    desc: 'Para vender online con carrito y pagos integrados.',
    price: 499,
    priceAnual: 349,
    featured: false,
    cta: 'Empezar →',
    ctaLink: '#contacto',
    features: [
      'Todo el plan Pro',
      'Tienda online completa',
      'Hasta 50 productos',
      'Mercado Pago / PayPal',
      'Panel de administración',
      'Gestión de pedidos',
      'Entrega en 7-10 días',
      '5 revisiones incluidas',
    ]
  }
]

const extras = [
  { icon: '🌐', name: 'Dominio (.com)', price: 15 },
  { icon: '☁️', name: 'Hosting Anual', price: 60 },
  { icon: '📧', name: 'Email corporativo', price: 25 },
  { icon: '📱', name: 'App móvil PWA', price: 149 },
  { icon: '🔍', name: 'SEO Avanzado', price: 99 },
  { icon: '🤖', name: 'Chat IA integrado', price: 79 },
]
</script>

<style scoped>
.services {
  padding: var(--section-py) 0;
  background: #161b22;
  position: relative;
}

.section-header {
  text-align: center;
  margin-bottom: 48px;
}

.section-subtitle {
  max-width: 500px;
  margin: 0 auto;
}

/* Billing toggle */
.billing-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  margin-bottom: 56px;
  font-size: 0.95rem;
  color: var(--clr-text-muted);
}

.billing-toggle span.active {
  color: var(--clr-text);
  font-weight: 600;
}

.toggle-btn {
  width: 52px;
  height: 28px;
  background: var(--clr-bg-3);
  border-radius: 100px;
  border: 2px solid var(--clr-border);
  cursor: pointer;
  position: relative;
  transition: var(--transition);
}

.toggle-btn.active {
  background: var(--clr-primary);
  border-color: var(--clr-primary);
}

.toggle-knob {
  position: absolute;
  width: 20px;
  height: 20px;
  background: white;
  border-radius: 50%;
  top: 2px;
  left: 2px;
  transition: var(--transition);
}

.toggle-btn.active .toggle-knob {
  left: 26px;
}

.badge-save {
  background: rgba(6, 214, 160, 0.15);
  color: var(--clr-success);
  border-radius: 100px;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-weight: 600;
  margin-left: 6px;
}

/* Plans grid */
.services__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  align-items: start;
  margin-bottom: 64px;
}

.plan-card {
  background: var(--clr-card);
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  padding: 36px 28px;
  position: relative;
  transition: var(--transition);
}

.plan-card:hover {
  border-color: rgba(0,180,216,0.3);
  transform: translateY(-4px);
  box-shadow: var(--shadow-glow);
}

.plan-card--featured {
  background: linear-gradient(135deg, rgba(0,180,216,0.08) 0%, rgba(119,0,182,0.06) 100%);
  border-color: rgba(0,180,216,0.4);
  transform: scale(1.04);
  box-shadow: var(--shadow-glow);
}

.plan-card--featured:hover {
  transform: scale(1.04) translateY(-4px);
}

.plan-popular {
  position: absolute;
  top: -14px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--gradient-primary);
  color: white;
  font-family: 'Outfit', sans-serif;
  font-weight: 700;
  font-size: 0.8rem;
  padding: 5px 18px;
  border-radius: 100px;
  white-space: nowrap;
}

.plan-icon {
  font-size: 2.5rem;
  margin-bottom: 12px;
}

.plan-name {
  font-size: 1.5rem;
  font-weight: 800;
  margin-bottom: 8px;
}

.plan-desc {
  font-size: 0.9rem;
  color: var(--clr-text-muted);
  margin-bottom: 28px;
  line-height: 1.5;
}

.plan-price {
  display: flex;
  align-items: baseline;
  gap: 4px;
  margin-bottom: 6px;
}

.price-currency {
  font-family: 'Outfit', sans-serif;
  font-size: 1.2rem;
  color: var(--clr-text-muted);
}

.price-amount {
  font-family: 'Outfit', sans-serif;
  font-size: 3rem;
  font-weight: 900;
  color: var(--clr-text-light);
  line-height: 1;
}

.price-period {
  font-size: 0.85rem;
  color: var(--clr-text-muted);
}

.price-note {
  font-size: 0.8rem;
  color: var(--clr-text-muted);
  margin-bottom: 28px;
}

.plan-features {
  list-style: none;
  margin-bottom: 32px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.plan-feature {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 0.9rem;
  color: var(--clr-text-muted);
}

.feat-check {
  color: var(--clr-success);
  font-weight: 700;
  flex-shrink: 0;
  margin-top: 1px;
}

.plan-cta {
  width: 100%;
  justify-content: center;
}

/* Extras */
.extras {
  background: var(--clr-bg-3);
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  padding: 40px;
}

.extras__title {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 28px;
  text-align: center;
}

.extras__grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 16px;
}

.extra-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px;
  background: var(--clr-card);
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-sm);
  transition: var(--transition);
}

.extra-item:hover {
  border-color: rgba(0,180,216,0.3);
  background: var(--clr-card-hover);
}

.extra-icon {
  font-size: 1.5rem;
}

.extra-item strong {
  display: block;
  font-size: 0.9rem;
  color: var(--clr-text);
}

.extra-price {
  font-size: 0.8rem;
  color: var(--clr-primary);
  font-weight: 600;
}

@media (max-width: 900px) {
  .services__grid {
    grid-template-columns: 1fr;
    max-width: 420px;
    margin-left: auto;
    margin-right: auto;
  }

  .plan-card--featured {
    transform: scale(1);
  }

  .plan-card--featured:hover {
    transform: translateY(-4px);
  }
}
</style>
