<template>
  <section class="testimonials" id="testimonios">
    <div class="container">
      <div class="section-header">
        <div class="section-label">⭐ Testimonios</div>
        <h2 class="section-title">Lo que dicen <span>nuestros clientes</span></h2>
        <p class="section-subtitle">
          Más de 150 emprendedores y negocios ya tienen su web hecha con nosotros.
        </p>
      </div>

      <!-- Rating summary -->
      <div class="rating-summary" id="rating-summary">
        <div class="rating-big">
          <span class="rating-number">5.0</span>
          <div>
            <div class="stars">★★★★★</div>
            <span class="rating-label">+150 reseñas</span>
          </div>
        </div>
        <div class="rating-bars">
          <div v-for="n in [5,4,3,2,1]" :key="n" class="rating-bar-row">
            <span>{{ n }}★</span>
            <div class="bar-track">
              <div class="bar-fill" :style="{ width: n === 5 ? '92%' : n === 4 ? '7%' : '1%' }"></div>
            </div>
            <span class="bar-pct">{{ n === 5 ? '92%' : n === 4 ? '7%' : '1%' }}</span>
          </div>
        </div>
      </div>

      <!-- Testimonials grid -->
      <div class="testimonials__grid" id="testimonials-grid">
        <div
          v-for="(t, i) in testimonials"
          :key="t.name"
          class="testimonial-card glass-card"
          :id="`testimonial-${i}`"
          :class="{ 'testimonial-card--featured': t.featured }"
        >
          <div class="testimonial-stars">★★★★★</div>
          <p class="testimonial-text">"{{ t.text }}"</p>
          <div class="testimonial-author">
            <div class="author-avatar" :style="{ background: t.color }">
              {{ t.name.charAt(0) }}
            </div>
            <div>
              <strong class="author-name">{{ t.name }}</strong>
              <span class="author-role">{{ t.role }}</span>
            </div>
            <div class="author-badge">{{ t.badge }}</div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const testimonials = [
  {
    name: 'Mariana López',
    role: 'Dueña de Pastelería',
    text: 'En 4 días tenía mi web lista y funcionando. Las ventas online aumentaron un 200% el primer mes. Increíble servicio y súper atentos.',
    color: 'linear-gradient(135deg, #f72585, #b5179e)',
    badge: '🎂 Pastelería',
    featured: true
  },
  {
    name: 'Carlos Méndez',
    role: 'Contador Público',
    text: 'Necesitaba algo profesional para mi estudio contable. El resultado superó todas mis expectativas y el precio fue muy accesible.',
    color: 'linear-gradient(135deg, #4361ee, #3a0ca3)',
    badge: '📊 Contabilidad',
    featured: false
  },
  {
    name: 'Valentina Ríos',
    role: 'Fotógrafa Profesional',
    text: 'Mi portfolio quedó espectacular. Los clientes me consultan constantemente que la web les parece muy linda. 100% recomendado!',
    color: 'linear-gradient(135deg, #f4a261, #e76f51)',
    badge: '📷 Fotografía',
    featured: false
  },
  {
    name: 'Diego Fernández',
    role: 'Entrenador Personal',
    text: 'Tengo más alumnos desde que lancé mi web. El proceso fue muy simple, me guiaron en todo y entregaron antes del tiempo prometido.',
    color: 'linear-gradient(135deg, #06d6a0, #0077b6)',
    badge: '💪 Fitness',
    featured: false
  },
  {
    name: 'Ana Gómez',
    role: 'Arquitecta',
    text: 'Buscaba algo elegante para mostrar mis proyectos. Quedé maravillada con el resultado. Muy profesionales!',
    color: 'linear-gradient(135deg, #7b2d8b, #4a0080)',
    badge: '🏠 Arquitectura',
    featured: false
  },
  {
    name: 'Rodrigo Paz',
    role: 'Restaurante El Patio',
    text: 'Ahora los clientes pueden ver el menú y hacer reservas online. Las reservas aumentaron un 70%. Excelente trabajo!',
    color: 'linear-gradient(135deg, #e63946, #c1121f)',
    badge: '🍽️ Gastronomía',
    featured: false
  }
]
</script>

<style scoped>
.testimonials {
  padding: var(--section-py) 0;
  background: var(--clr-bg);
}

.section-header {
  text-align: center;
  margin-bottom: 48px;
}

.section-subtitle {
  max-width: 480px;
  margin: 0 auto;
}

/* Rating summary */
.rating-summary {
  display: flex;
  align-items: center;
  gap: 48px;
  background: var(--clr-card);
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-lg);
  padding: 32px 40px;
  margin-bottom: 56px;
}

.rating-big {
  display: flex;
  align-items: center;
  gap: 16px;
  flex-shrink: 0;
}

.rating-number {
  font-family: 'Outfit', sans-serif;
  font-size: 4rem;
  font-weight: 900;
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  line-height: 1;
}

.stars {
  color: #fbbf24;
  font-size: 1.2rem;
  letter-spacing: 2px;
  margin-bottom: 4px;
}

.rating-label {
  font-size: 0.85rem;
  color: var(--clr-text-muted);
}

.rating-bars {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.rating-bar-row {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.82rem;
  color: var(--clr-text-muted);
}

.bar-track {
  flex: 1;
  height: 6px;
  background: var(--clr-bg-3);
  border-radius: 100px;
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  background: var(--gradient-primary);
  border-radius: 100px;
  transition: width 1s ease;
}

.bar-pct {
  width: 36px;
  text-align: right;
}

/* Grid */
.testimonials__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.testimonial-card {
  padding: 28px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.testimonial-card--featured {
  border-color: rgba(0,180,216,0.35);
  background: linear-gradient(135deg, rgba(0,180,216,0.08), rgba(255,107,53,0.05));
}

.testimonial-stars {
  color: #fbbf24;
  font-size: 0.9rem;
  letter-spacing: 2px;
}

.testimonial-text {
  font-size: 0.95rem;
  color: var(--clr-text-muted);
  line-height: 1.7;
  flex: 1;
  font-style: italic;
}

.testimonial-author {
  display: flex;
  align-items: center;
  gap: 12px;
  padding-top: 16px;
  border-top: 1px solid var(--clr-border);
}

.author-avatar {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Outfit', sans-serif;
  font-weight: 800;
  font-size: 1.1rem;
  color: white;
  flex-shrink: 0;
}

.author-name {
  display: block;
  font-size: 0.9rem;
  color: var(--clr-text-light);
}

.author-role {
  display: block;
  font-size: 0.78rem;
  color: var(--clr-text-muted);
}

.author-badge {
  margin-left: auto;
  font-size: 0.75rem;
  background: var(--clr-bg-3);
  border-radius: 100px;
  padding: 4px 10px;
  color: var(--clr-text-muted);
  white-space: nowrap;
}

@media (max-width: 900px) {
  .rating-summary { flex-direction: column; gap: 24px; }
  .testimonials__grid { grid-template-columns: 1fr 1fr; }
}

@media (max-width: 600px) {
  .testimonials__grid { grid-template-columns: 1fr; }
}
</style>
