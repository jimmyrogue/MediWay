<script setup>
const reasons = [
  {
    title: 'Advanced Medical Technology',
    desc: 'China has invested heavily in cutting-edge medical equipment and facilities, offering treatments comparable to Western standards at a fraction of the cost.'
  },
  {
    title: 'World-Renowned Specialists',
    desc: 'Access to highly trained physicians, many with international experience and expertise in complex procedures.'
  },
  {
    title: 'Cost-Effective Treatment',
    desc: 'Save 50-70% on medical procedures compared to the US and Europe without compromising on quality.'
  },
  {
    title: 'Minimal Wait Times',
    desc: 'Get appointments and procedures scheduled within days, not months. No long waiting lists.'
  }
]
</script>

<template>
  <section id="why-china" class="why-china">
    <div class="container">
      <div class="why-china-grid">
        <div class="why-china-content">
          <h2 class="section-title" style="text-align: left">
            Why Choose China for Medical Treatment?
          </h2>
          <p class="section-subtitle" style="text-align: left; margin: 0 0 40px">
            China has emerged as a leading destination for medical tourism,
            combining advanced healthcare with affordability.
          </p>

          <div class="reasons-list">
            <div v-for="reason in reasons" :key="reason.title" class="reason-item">
              <div class="reason-check">✓</div>
              <div>
                <h4 class="reason-title">{{ reason.title }}</h4>
                <p class="reason-desc">{{ reason.desc }}</p>
              </div>
            </div>
          </div>
        </div>

        <div class="why-china-visual">
          <div class="visual-card">
            <div class="visual-stat">
              <span class="visual-number">50-70%</span>
              <span class="visual-label">Cost Savings</span>
            </div>
            <div class="visual-divider"></div>
            <div class="visual-stat">
              <span class="visual-number">Top 10</span>
              <span class="visual-label">Global Healthcare</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.why-china {
  padding: 100px 0;
  background: var(--bg-light);
}

.why-china-grid {
  display: grid;
  grid-template-columns: 1fr 400px;
  gap: 60px;
  align-items: center;
}

.reasons-list {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.reason-item {
  display: flex;
  gap: 16px;
}

.reason-check {
  width: 28px;
  height: 28px;
  background: var(--secondary);
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  flex-shrink: 0;
}

.reason-title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 4px;
}

.reason-desc {
  color: var(--text-light);
  font-size: 15px;
  line-height: 1.6;
}

.visual-card {
  background: white;
  border-radius: 16px;
  padding: 48px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.08);
  text-align: center;
}

.visual-stat {
  padding: 24px 0;
}

.visual-number {
  display: block;
  font-size: 48px;
  font-weight: 700;
  color: var(--primary);
}

.visual-label {
  font-size: 16px;
  color: var(--text-light);
}

.visual-divider {
  height: 1px;
  background: var(--border);
}

@media (max-width: 992px) {
  .why-china-grid {
    grid-template-columns: 1fr;
  }

  .why-china-visual {
    order: -1;
  }

  .visual-card {
    max-width: 400px;
    margin: 0 auto;
  }
}

@media (max-width: 576px) {
  .why-china {
    padding: 60px 0;
  }
}
</style>
