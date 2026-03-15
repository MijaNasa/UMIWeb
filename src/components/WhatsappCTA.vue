<template>
  <section class="wacta" id="consulta">
    <!-- Glow orbs -->
    <div class="orb" style="width:500px;height:500px;top:-100px;left:-150px;background:#25d366;opacity:0.06;"></div>
    <div class="orb" style="width:400px;height:400px;bottom:-100px;right:-100px;background:var(--clr-primary);opacity:0.07;animation-delay:-3s;"></div>

    <div class="container">
      <!-- Top badge -->
      <div class="section-header">
        <div class="section-label">💬 Sin turnos ni formularios</div>
        <h2 class="section-title">Hablemos directo <span>por WhatsApp</span></h2>
        <p class="section-subtitle">
          No hay nada más rápido que una conversación. Contanos qué necesitás y te respondemos en minutos.
        </p>
      </div>

      <!-- Main CTA card -->
      <div class="wacta__card">
        <div class="wacta__left">
          <div class="chat-preview">
            <div class="chat-header">
              <div class="chat-avatar">
                <svg width="22" height="22" viewBox="0 0 24 24" fill="white">
                  <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
                </svg>
              </div>
              <div>
                <strong>TuWebExpress</strong>
                <span class="chat-status"><span class="online-dot"></span> En línea ahora</span>
              </div>
            </div>
            <div class="chat-messages">
              <div class="msg msg--in">
                <p>Hola! 👋 Quiero saber cuánto cuesta una web para mi negocio</p>
                <span class="msg-time">18:03</span>
              </div>
              <div class="msg msg--out">
                <p>¡Hola! Claro que sí 😊 Depende de lo que necesitás. ¿Me contás un poco de tu negocio?</p>
                <span class="msg-time">18:03 ✓✓</span>
              </div>
              <div class="msg msg--in">
                <p>Tengo una verdulería, necesito algo básico pero lindo</p>
                <span class="msg-time">18:04</span>
              </div>
              <div class="msg msg--out">
                <p>¡Perfecto! Te armo una propuesta sin cargo y te la mando hoy mismo 🚀</p>
                <span class="msg-time">18:04 ✓✓</span>
              </div>
              <div class="msg msg--typing">
                <span></span><span></span><span></span>
              </div>
            </div>
          </div>
        </div>

        <div class="wacta__right">
          <h3 class="wacta__title">Consultá sin compromiso</h3>
          <p class="wacta__desc">
            En <strong>menos de 1 hora</strong> te respondemos con una propuesta personalizada para tu negocio. Sin formularios, sin esperas.
          </p>

          <ul class="wacta__benefits">
            <li v-for="b in benefits" :key="b.text">
              <span class="benefit-icon">{{ b.icon }}</span>
              <div>
                <strong>{{ b.title }}</strong>
                <span>{{ b.text }}</span>
              </div>
            </li>
          </ul>

          <a
            :href="waLink"
            target="_blank"
            rel="noopener"
            class="wa-btn"
            id="wacta-main-btn"
          >
            <svg width="26" height="26" viewBox="0 0 24 24" fill="currentColor">
              <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
            </svg>
            Escribinos ahora
            <span class="wa-number">+54 9 341 211-4056</span>
          </a>

          <p class="wacta__disclaimer">
            También podés llamar o mandar un mensaje al mismo número 📞
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const WA_NUMBER = '5493412114056'
const WA_MSG = encodeURIComponent('Hola! Vi tu página TuWebExpress y quiero consultarte sobre una web para mi negocio 🚀')
const waLink = `https://wa.me/${WA_NUMBER}?text=${WA_MSG}`

const benefits = [
  { icon: '⚡', title: 'Respuesta inmediata', text: 'Te respondemos en menos de 1 hora' },
  { icon: '💰', title: 'Presupuesto gratis', text: 'Sin costo ni compromiso de contratar' },
  { icon: '🎯', title: 'A medida', text: 'Propuesta personalizada para tu negocio' },
  { icon: '🔒', title: 'Sin letra chica', text: 'Precio cerrado, sin sorpresas' },
]
</script>

<style scoped>
.wacta {
  padding: var(--section-py) 0;
  background: #161b22;
  position: relative;
  overflow: hidden;
}

.section-header {
  text-align: center;
  margin-bottom: 56px;
}

.section-subtitle {
  max-width: 500px;
  margin: 0 auto;
}

/* Main card */
.wacta__card {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
  align-items: center;
  background: rgba(28, 35, 51, 0.6);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(37, 211, 102, 0.2);
  border-radius: var(--radius-xl);
  padding: 48px;
  box-shadow: 0 0 60px rgba(37, 211, 102, 0.07);
}

/* Chat preview */
.chat-preview {
  background: #1a1a2e;
  border-radius: var(--radius-lg);
  overflow: hidden;
  border: 1px solid rgba(255,255,255,0.08);
  box-shadow: var(--shadow-card);
}

.chat-header {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 18px;
  background: #075e54;
}

.chat-avatar {
  width: 42px;
  height: 42px;
  background: #128c7e;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.chat-header strong {
  display: block;
  color: white;
  font-size: 0.95rem;
  font-family: 'Outfit', sans-serif;
}

.chat-status {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 0.78rem;
  color: rgba(255,255,255,0.75);
}

.online-dot {
  width: 7px;
  height: 7px;
  background: #4cd137;
  border-radius: 50%;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.5; transform: scale(1.3); }
}

.chat-messages {
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  background: #0d1b2a;
  min-height: 220px;
}

.msg {
  max-width: 80%;
  padding: 10px 14px;
  border-radius: 12px;
  position: relative;
}

.msg p {
  font-size: 0.875rem;
  line-height: 1.5;
  margin-bottom: 4px;
}

.msg-time {
  font-size: 0.7rem;
  color: rgba(255,255,255,0.45);
  display: block;
  text-align: right;
}

.msg--in {
  background: rgba(255,255,255,0.07);
  align-self: flex-start;
  border-bottom-left-radius: 4px;
  color: var(--clr-text);
}

.msg--out {
  background: #005c4b;
  align-self: flex-end;
  border-bottom-right-radius: 4px;
  color: rgba(255,255,255,0.95);
}

.msg--typing {
  background: rgba(255,255,255,0.07);
  align-self: flex-start;
  border-bottom-left-radius: 4px;
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 12px 16px;
}

.msg--typing span {
  width: 7px;
  height: 7px;
  background: rgba(255,255,255,0.4);
  border-radius: 50%;
  animation: typing 1.2s infinite;
}

.msg--typing span:nth-child(2) { animation-delay: 0.2s; }
.msg--typing span:nth-child(3) { animation-delay: 0.4s; }

@keyframes typing {
  0%, 60%, 100% { transform: translateY(0); opacity: 0.4; }
  30% { transform: translateY(-5px); opacity: 1; }
}

/* Right column */
.wacta__right {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.wacta__title {
  font-size: 2rem;
  font-weight: 800;
  color: var(--clr-text-light);
}

.wacta__desc {
  font-size: 1rem;
  color: var(--clr-text-muted);
  line-height: 1.7;
}

.wacta__desc strong {
  color: var(--clr-text);
}

.wacta__benefits {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.wacta__benefits li {
  display: flex;
  align-items: flex-start;
  gap: 12px;
}

.benefit-icon {
  font-size: 1.4rem;
  line-height: 1;
  flex-shrink: 0;
}

.wacta__benefits li strong {
  display: block;
  font-size: 0.9rem;
  color: var(--clr-text);
  margin-bottom: 2px;
}

.wacta__benefits li span {
  font-size: 0.82rem;
  color: var(--clr-text-muted);
}

/* WA button */
.wa-btn {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 18px 28px;
  background: linear-gradient(135deg, #25d366 0%, #128c7e 100%);
  color: white;
  border-radius: var(--radius-md);
  font-family: 'Outfit', sans-serif;
  font-weight: 700;
  font-size: 1.1rem;
  transition: var(--transition);
  box-shadow: 0 6px 30px rgba(37, 211, 102, 0.4);
  width: fit-content;
}

.wa-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 40px rgba(37, 211, 102, 0.6);
}

.wa-number {
  font-size: 0.85rem;
  font-weight: 600;
  opacity: 0.9;
  margin-left: auto;
  background: rgba(255,255,255,0.15);
  border-radius: 100px;
  padding: 3px 10px;
}

.wacta__disclaimer {
  font-size: 0.82rem;
  color: var(--clr-text-muted);
}

@media (max-width: 900px) {
  .wacta__card {
    grid-template-columns: 1fr;
    padding: 32px 24px;
  }

  .chat-preview { max-width: 100%; }
  .wa-btn { width: 100%; justify-content: center; }
  .wa-number { display: none; }
}
</style>
