<template>
  <div id="tuweb-app">
    <Navbar />
    <main>
      <Hero />
      <WhatsappCTA />
      <Portfolio />
      <HowItWorks />

      <Contact />
    </main>
    <Footer />
  </div>
</template>

<script setup>
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import WhatsappCTA from './components/WhatsappCTA.vue'
import Portfolio from './components/Portfolio.vue'
import HowItWorks from './components/HowItWorks.vue'

import Contact from './components/Contact.vue'
import Footer from './components/Footer.vue'
</script>

<style scoped>
#tuweb-app {
  min-height: 100vh;
}
</style>
