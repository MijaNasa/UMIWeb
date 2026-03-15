<template>
  <section class="portfolio" id="portfolio">
    <div class="container">
      <div class="section-header">
        <div class="section-label">🖼️ Portfolio</div>
        <h2 class="section-title">Webs que ya <span>están volando</span></h2>
        <p class="section-subtitle">
          Algunos de los sitios que creamos. Cada uno hecho a medida para el negocio de nuestros clientes.
        </p>
      </div>

      <!-- Filter tabs -->
      <div class="filter-tabs" id="filter-tabs">
        <button
          v-for="tab in tabs"
          :key="tab"
          class="filter-tab"
          :class="{ active: activeTab === tab }"
          @click="activeTab = tab"
          :id="`filter-${tab.toLowerCase().replace(/ /g,'-')}`"
        >
          {{ tab }}
        </button>
      </div>

      <div class="portfolio__grid" id="portfolio-grid">
        <div
          v-for="(item, i) in filteredItems"
          :key="item.title"
          class="portfolio-card"
          :id="`portfolio-item-${i}`"
        >
          <div class="portfolio-card__thumb" :style="{ background: item.gradient }">
            <div class="thumb-mockup">
              <div class="thumb-bar"></div>
              <div class="thumb-content">
                <span class="project-emoji">{{ item.emoji }}</span>
                <div class="thumb-line lg"></div>
                <div class="thumb-line md"></div>
              </div>
            </div>
            <div class="card-overlay">
              <a :href="item.url" target="_blank" class="btn btn-primary">
                Ver sitio →
              </a>
            </div>
          </div>
          <div class="portfolio-card__info">
            <div class="portfolio-card__tags">
              <span class="tag">{{ item.category }}</span>
              <span class="tag tag--time">⚡ {{ item.time }}</span>
            </div>
            <h3 class="portfolio-card__title">{{ item.title }}</h3>
            <p class="portfolio-card__desc">{{ item.desc }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const tabs = ['Todos', 'Gastronomía', 'Industria', 'Eventos', 'Legal']
const activeTab = ref('Todos')

const items = [
  {
    title: 'Marcela Cocina',
    desc: 'Sitio de comida casera y catering con menú interactivo y pedidos por WhatsApp.',
    category: 'Gastronomía',
    time: '4 días',
    emoji: '🥘',
    url: 'https://marcela-cocina.vercel.app/',
    gradient: 'linear-gradient(135deg, #e5ddd5 0%, #d4c4b5 100%)'
  },
  {
    title: 'Metalúrgica Eblagon',
    desc: 'Catálogo industrial moderno para taller de mecanizado y fabricación de piezas.',
    category: 'Industria',
    time: '6 días',
    emoji: '⚙️',
    url: 'https://metalurgica-eblagon.vercel.app/',
    gradient: 'linear-gradient(135deg, #1d5e41 0%, #0d3b26 100%)'
  },
  {
    title: 'Invitación Casamiento',
    desc: 'Invitación interactiva premium con música, cuenta regresiva y confirmación RSVP.',
    category: 'Eventos',
    time: '3 días',
    emoji: '💍',
    url: 'https://invitacion-jupa.vercel.app/',
    gradient: 'linear-gradient(135deg, #a7d8ff 0%, #7fb3e6 100%)'
  },
  {
    title: 'Estudio Jurídico',
    desc: 'Web profesional para servicios legales con enfoque en derecho laboral.',
    category: 'Legal',
    time: '4 días',
    emoji: '⚖️',
    url: 'https://estudio-juridico2-0.vercel.app/',
    gradient: 'linear-gradient(135deg, #10b981 0%, #064e3b 100%)'
  }
]

const filteredItems = computed(() => {
  if (activeTab.value === 'Todos') return items
  return items.filter(i => i.category === activeTab.value)
})
</script>

<style scoped>
.portfolio {
  padding: var(--section-py) 0;
  background: #161b22;
}

.section-header {
  text-align: center;
  margin-bottom: 40px;
}

.section-subtitle {
  max-width: 520px;
  margin: 0 auto;
}

.filter-tabs {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  justify-content: center;
  margin-bottom: 48px;
}

.filter-tab {
  padding: 8px 20px;
  border-radius: 100px;
  border: 1px solid var(--clr-border);
  background: transparent;
  color: var(--clr-text-muted);
  font-family: 'Outfit', sans-serif;
  font-weight: 600;
  font-size: 0.9rem;
  cursor: pointer;
  transition: var(--transition);
}

.filter-tab:hover {
  border-color: rgba(0,180,216,0.3);
  color: var(--clr-text);
}

.filter-tab.active {
  background: var(--gradient-primary);
  border-color: transparent;
  color: white;
}

.portfolio__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.portfolio-card {
  border-radius: var(--radius-md);
  overflow: hidden;
  background: var(--clr-card);
  border: 1px solid var(--clr-border);
  transition: var(--transition);
}

.portfolio-card:hover {
  border-color: rgba(0,180,216,0.3);
  transform: translateY(-6px);
  box-shadow: var(--shadow-card);
}

.portfolio-card:hover .card-overlay {
  opacity: 1;
}

.portfolio-card__thumb {
  height: 200px;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.thumb-mockup {
  width: 80%;
  background: rgba(255,255,255,0.06);
  border-radius: 8px;
  border: 1px solid rgba(255,255,255,0.1);
  overflow: hidden;
}

.thumb-bar {
  height: 20px;
  background: rgba(255,255,255,0.08);
  border-bottom: 1px solid rgba(255,255,255,0.06);
}

.thumb-content {
  padding: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
}

.project-emoji {
  font-size: 2.5rem;
  margin-bottom: 10px;
  filter: drop-shadow(0 0 10px rgba(0,0,0,0.2));
}

.thumb-line {
  background: rgba(255,255,255,0.12);
  border-radius: 3px;
  height: 6px;
}

.thumb-line.lg { width: 80%; }
.thumb-line.md { width: 60%; }
.thumb-line.sm { width: 40%; }

.card-overlay {
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: var(--transition);
  backdrop-filter: blur(4px);
}

.portfolio-card__info {
  padding: 20px;
}

.portfolio-card__tags {
  display: flex;
  gap: 8px;
  margin-bottom: 10px;
}

.tag {
  font-size: 0.75rem;
  font-weight: 600;
  padding: 3px 10px;
  border-radius: 100px;
  background: rgba(0,180,216,0.12);
  color: var(--clr-primary);
  border: 1px solid rgba(0,180,216,0.2);
}

.tag--time {
  background: rgba(255,107,53,0.1);
  color: var(--clr-accent);
  border-color: rgba(255,107,53,0.2);
}

.portfolio-card__title {
  font-size: 1.05rem;
  font-weight: 700;
  margin-bottom: 8px;
  color: var(--clr-text-light);
}

.portfolio-card__desc {
  font-size: 0.85rem;
  color: var(--clr-text-muted);
  line-height: 1.55;
}

@media (max-width: 900px) {
  .portfolio__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .portfolio__grid {
    grid-template-columns: 1fr;
  }
}
</style>
