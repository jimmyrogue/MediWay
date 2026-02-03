<script setup>
const services = [
  {
    icon: '🏥',
    title: 'Hospital Selection',
    desc: 'We match you with the best hospitals and specialists based on your medical needs and preferences.'
  },
  {
    icon: '📋',
    title: 'Appointment Booking',
    desc: 'Skip the queues. We secure appointments with top doctors and coordinate your treatment schedule.'
  },
  {
    icon: '🌐',
    title: 'Medical Translation',
    desc: 'Professional interpreters accompany you to all appointments ensuring clear communication.'
  },
  {
    icon: '🏠',
    title: 'Accommodation',
    desc: 'Comfortable lodging near your hospital with amenities suited for medical travelers.'
  },
  {
    icon: '✈️',
    title: 'Travel Assistance',
    desc: 'Visa support, airport pickup, and local transportation throughout your stay.'
  },
  {
    icon: '📞',
    title: '24/7 Support',
    desc: 'Round-the-clock assistance for any emergencies or questions during your treatment.'
  }
]
</script>

<template>
  <section id="services" class="services">
    <div class="container">
      <h2 class="section-title">Comprehensive Medical Support</h2>
      <p class="section-subtitle">
        From your first inquiry to your safe return home, we handle every detail
        of your medical journey in China.
      </p>

      <div class="services-grid">
        <div v-for="service in services" :key="service.title" class="service-card">
          <span class="service-icon">{{ service.icon }}</span>
          <h3 class="service-title">{{ service.title }}</h3>
          <p class="service-desc">{{ service.desc }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.services {
  padding: 100px 0;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.service-card {
  padding: 32px;
  background: var(--bg-light);
  border-radius: 12px;
  transition: transform 0.2s, box-shadow 0.2s;
}

.service-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.08);
}

.service-icon {
  font-size: 40px;
  display: block;
  margin-bottom: 16px;
}

.service-title {
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 12px;
}

.service-desc {
  color: var(--text-light);
  font-size: 15px;
  line-height: 1.6;
}

@media (max-width: 992px) {
  .services-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 576px) {
  .services {
    padding: 60px 0;
  }
  .services-grid {
    grid-template-columns: 1fr;
  }
}
</style>
