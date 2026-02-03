<script setup>
const testimonials = [
  {
    name: 'Michael Thompson',
    country: 'United States',
    text: 'MediWay made my knee replacement surgery in Beijing seamless. The cost was 60% less than back home, and the care was exceptional.',
    treatment: 'Orthopedic Surgery'
  },
  {
    name: 'Sarah Williams',
    country: 'United Kingdom',
    text: 'I was nervous about getting treatment abroad, but the team was with me every step. The translator was invaluable during consultations.',
    treatment: 'Cardiac Care'
  },
  {
    name: 'James Anderson',
    country: 'Australia',
    text: 'Professional service from start to finish. They handled everything - visa, accommodation, hospital appointments. Highly recommend.',
    treatment: 'Cancer Treatment'
  }
]
</script>

<template>
  <section id="testimonials" class="testimonials">
    <div class="container">
      <h2 class="section-title">Patient Stories</h2>
      <p class="section-subtitle">
        Hear from patients who trusted us with their medical journey.
      </p>

      <div class="testimonials-grid">
        <div v-for="item in testimonials" :key="item.name" class="testimonial-card">
          <div class="testimonial-quote">"</div>
          <p class="testimonial-text">{{ item.text }}</p>
          <div class="testimonial-author">
            <div class="author-avatar">{{ item.name.charAt(0) }}</div>
            <div>
              <div class="author-name">{{ item.name }}</div>
              <div class="author-info">{{ item.country }} · {{ item.treatment }}</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.testimonials {
  padding: 100px 0;
  background: var(--bg-light);
}

.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.testimonial-card {
  background: white;
  padding: 32px;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
}

.testimonial-quote {
  font-size: 48px;
  color: var(--primary);
  opacity: 0.2;
  line-height: 1;
  margin-bottom: 8px;
}

.testimonial-text {
  color: var(--text-dark);
  line-height: 1.7;
  margin-bottom: 24px;
}

.testimonial-author {
  display: flex;
  align-items: center;
  gap: 12px;
}

.author-avatar {
  width: 44px;
  height: 44px;
  background: var(--primary);
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
}

.author-name {
  font-weight: 600;
  font-size: 15px;
}

.author-info {
  font-size: 13px;
  color: var(--text-light);
}

@media (max-width: 992px) {
  .testimonials-grid {
    grid-template-columns: 1fr;
    max-width: 500px;
    margin: 0 auto;
  }
}

@media (max-width: 576px) {
  .testimonials {
    padding: 60px 0;
  }
}
</style>
