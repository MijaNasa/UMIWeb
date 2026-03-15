<template>
  <section class="contact" id="contacto">
    <!-- Orbs -->
    <div class="orb" style="width:500px;height:500px;top:-100px;right:-100px;background:var(--clr-primary-dark);opacity:0.1;"></div>

    <div class="container">
      <div class="section-header">
        <div class="section-label">📩 Contacto</div>
        <h2 class="section-title">¡Hablemos y <span>arrancamos ya!</span></h2>
        <p class="section-subtitle">
          Completá el formulario o escribinos por WhatsApp. Respondemos en menos de 24 horas.
        </p>
      </div>

      <div class="contact__wrapper">
        <!-- Info lateral -->
        <div class="contact__info">
          <div class="info-card glass-card" v-for="item in info" :key="item.title" :id="`info-${item.title.toLowerCase().replace(/ /g,'-')}`">
            <span class="info-icon">{{ item.icon }}</span>
            <div>
              <strong>{{ item.title }}</strong>
              <span>{{ item.value }}</span>
            </div>
          </div>

          <!-- WhatsApp CTA -->
          <a
            href="https://wa.me/5493412114056?text=Hola!%20Quiero%20una%20web%20con%20TuWebExpress%20%F0%9F%91%8B"
            target="_blank"
            rel="noopener"
            class="whatsapp-btn"
            id="whatsapp-cta"
          >
            <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
              <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
            </svg>
            Escribinos por WhatsApp
          </a>
        </div>

        <!-- Formulario -->
        <form class="contact__form glass-card" @submit.prevent="submitForm" id="contact-form">
          <div class="form-row">
            <div class="form-group">
              <label for="contact-name">Nombre completo</label>
              <input type="text" id="contact-name" v-model="form.name" placeholder="Juan Pérez" required />
            </div>
            <div class="form-group">
              <label for="contact-email">Email</label>
              <input type="email" id="contact-email" v-model="form.email" placeholder="juan@email.com" required />
            </div>
          </div>

          <div class="form-group">
            <label for="contact-plan">Plan de interés</label>
            <select id="contact-plan" v-model="form.plan">
              <option value="">Seleccioná un plan...</option>
              <option value="starter">Starter - $149 USD</option>
              <option value="pro">Pro - $299 USD ⭐</option>
              <option value="tienda">Tienda - $499 USD</option>
              <option value="otro">Otro / No sé todavía</option>
            </select>
          </div>

          <div class="form-group">
            <label for="contact-msg">Contanos sobre tu negocio</label>
            <textarea
              id="contact-msg"
              v-model="form.message"
              placeholder="¿Qué tipo de negocio tenés? ¿Qué querés lograr con tu web? ¿Tenés alguna referencia de diseño que te guste?"
              rows="5"
              required
            ></textarea>
          </div>

          <div class="form-group form-group--check">
            <input type="checkbox" id="contact-consent" v-model="form.consent" required />
            <label for="contact-consent">
              Acepto que me contacten para asesorarme sobre el servicio.
            </label>
          </div>

          <button type="submit" class="btn btn-accent btn-lg form-submit" id="form-submit" :disabled="submitted">
            <template v-if="submitted">
              ✅ ¡Mensaje enviado! Te contactamos pronto
            </template>
            <template v-else>
              🚀 Enviar y empezar mi web
            </template>
          </button>
        </form>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const submitted = ref(false)

const form = ref({
  name: '',
  email: '',
  plan: '',
  message: '',
  consent: false
})

const submitForm = () => {
  submitted.value = true
  // Aquí conectarías con tu backend / EmailJS / WhatsApp API
  setTimeout(() => {
    form.value = { name: '', email: '', plan: '', message: '', consent: false }
    submitted.value = false
  }, 5000)
}

const info = [
  { icon: '⚡', title: 'Respuesta rápida', value: 'En menos de 24 horas' },
  { icon: '🌍', title: 'Trabajo remoto', value: 'Desde cualquier lugar del mundo' },
  { icon: '💳', title: 'Pago flexible', value: 'Mercado Pago, PayPal, transferencia' },
]
</script>

<style scoped>
.contact {
  padding: var(--section-py) 0;
  background: #161b22;
  position: relative;
  overflow: hidden;
}

.section-header {
  text-align: center;
  margin-bottom: 60px;
}

.section-subtitle {
  max-width: 520px;
  margin: 0 auto;
}

.contact__wrapper {
  display: grid;
  grid-template-columns: 340px 1fr;
  gap: 40px;
  align-items: start;
}

/* Info cards */
.contact__info {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.info-card {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 20px 24px;
}

.info-icon {
  font-size: 1.8rem;
  flex-shrink: 0;
}

.info-card strong {
  display: block;
  font-size: 0.9rem;
  color: var(--clr-text-light);
  margin-bottom: 2px;
}

.info-card span {
  font-size: 0.82rem;
  color: var(--clr-text-muted);
}

.whatsapp-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 16px 24px;
  background: linear-gradient(135deg, #25d366, #128c7e);
  color: white;
  border-radius: var(--radius-md);
  font-family: 'Outfit', sans-serif;
  font-weight: 700;
  font-size: 1rem;
  transition: var(--transition);
  text-align: center;
  margin-top: 8px;
  border: none;
  cursor: pointer;
  box-shadow: 0 4px 20px rgba(37, 211, 102, 0.3);
}

.whatsapp-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 35px rgba(37, 211, 102, 0.5);
}

/* Form */
.contact__form {
  padding: 40px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 20px;
}

.form-group label {
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--clr-text-muted);
}

.form-group input,
.form-group select,
.form-group textarea {
  background: var(--clr-bg-3);
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-sm);
  padding: 13px 16px;
  color: var(--clr-text);
  font-family: 'Inter', sans-serif;
  font-size: 0.95rem;
  transition: var(--transition);
  outline: none;
  resize: vertical;
}

.form-group input::placeholder,
.form-group textarea::placeholder {
  color: rgba(139, 148, 158, 0.6);
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  border-color: var(--clr-primary);
  box-shadow: 0 0 0 3px rgba(0, 180, 216, 0.12);
}

.form-group select option {
  background: var(--clr-bg-3);
}

.form-group--check {
  flex-direction: row;
  align-items: center;
}

.form-group--check input {
  width: 18px;
  height: 18px;
  accent-color: var(--clr-primary);
  cursor: pointer;
}

.form-group--check label {
  font-size: 0.85rem;
  cursor: pointer;
  color: var(--clr-text-muted);
}

.form-submit {
  width: 100%;
  justify-content: center;
}

.form-submit:disabled {
  opacity: 0.75;
  cursor: not-allowed;
  background: linear-gradient(135deg, #06d6a0, #0077b6);
}

@media (max-width: 900px) {
  .contact__wrapper {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 600px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .contact__form {
    padding: 24px;
  }
}
</style>
