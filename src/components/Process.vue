<script setup>
const steps = [
  {
    num: '01',
    title: 'Initial Consultation',
    desc: 'Share your medical records and requirements. Our team evaluates your case and recommends suitable hospitals.'
  },
  {
    num: '02',
    title: 'Treatment Planning',
    desc: 'Receive a detailed treatment plan with cost estimates, hospital options, and timeline.'
  },
  {
    num: '03',
    title: 'Travel Arrangement',
    desc: 'We handle visa support, flight booking, accommodation, and airport pickup.'
  },
  {
    num: '04',
    title: 'Medical Treatment',
    desc: 'Receive treatment with our interpreter by your side. We coordinate all appointments.'
  },
  {
    num: '05',
    title: 'Recovery & Follow-up',
    desc: 'Post-treatment care coordination and follow-up consultations after you return home.'
  }
]
</script>

<template>
  <section id="process" class="process">
    <div class="container">
      <h2 class="section-title">How It Works</h2>
      <p class="section-subtitle">
        A simple, transparent process designed to make your medical journey stress-free.
      </p>

      <div class="process-timeline">
        <div v-for="step in steps" :key="step.num" class="process-step">
          <div class="step-num">{{ step.num }}</div>
          <div class="step-content">
            <h3 class="step-title">{{ step.title }}</h3>
            <p class="step-desc">{{ step.desc }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.process {
  padding: 100px 0;
}

.process-timeline {
  max-width: 800px;
  margin: 0 auto;
}

.process-step {
  display: flex;
  gap: 24px;
  padding: 32px 0;
  border-bottom: 1px solid var(--border);
}

.process-step:last-child {
  border-bottom: none;
}

.step-num {
  font-size: 32px;
  font-weight: 700;
  color: var(--primary);
  opacity: 0.3;
  flex-shrink: 0;
  width: 60px;
}

.step-title {
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 8px;
}

.step-desc {
  color: var(--text-light);
  line-height: 1.6;
}

@media (max-width: 576px) {
  .process {
    padding: 60px 0;
  }
  .process-step {
    flex-direction: column;
    gap: 12px;
  }
  .step-num {
    font-size: 24px;
  }
}
</style>
