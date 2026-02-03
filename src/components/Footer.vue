<script setup>
const links = {
  services: [
    'Hospital Selection',
    'Appointment Booking',
    'Medical Translation',
    'Travel Assistance'
  ],
  company: [
    'About Us',
    'Our Team',
    'Partner Hospitals',
    'Careers'
  ]
}
</script>

<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-brand">
          <div class="logo">
            <span class="logo-icon">+</span>
            <span class="logo-text">MediWay</span>
          </div>
          <p class="footer-desc">
            Your trusted partner for medical treatment in China.
            Professional support from consultation to recovery.
          </p>
        </div>

        <div class="footer-links">
          <h4>Services</h4>
          <ul>
            <li v-for="link in links.services" :key="link">
              <a href="#services">{{ link }}</a>
            </li>
          </ul>
        </div>

        <div class="footer-links">
          <h4>Company</h4>
          <ul>
            <li v-for="link in links.company" :key="link">
              <a href="#">{{ link }}</a>
            </li>
          </ul>
        </div>

        <div class="footer-links">
          <h4>Contact</h4>
          <ul>
            <li>
              <a href="mailto:coldflame@coldflameus.com">coldflame@coldflameus.com</a>
            </li>
          </ul>
        </div>
      </div>

      <div class="footer-bottom">
        <p>&copy; 2025 MediWay China. All rights reserved.</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: var(--text-dark);
  color: white;
  padding: 60px 0 24px;
}

.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: 40px;
  padding-bottom: 40px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.logo {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 700;
  font-size: 24px;
  margin-bottom: 16px;
}

.logo-icon {
  width: 36px;
  height: 36px;
  background: var(--primary);
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.footer-desc {
  color: rgba(255, 255, 255, 0.6);
  font-size: 14px;
  line-height: 1.7;
  max-width: 280px;
}

.footer-links h4 {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 16px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.footer-links ul li {
  margin-bottom: 10px;
}

.footer-links ul li a,
.footer-links ul li {
  color: rgba(255, 255, 255, 0.6);
  font-size: 14px;
  transition: color 0.2s;
}

.footer-links ul li a:hover {
  color: white;
}

.footer-bottom {
  padding-top: 24px;
  text-align: center;
}

.footer-bottom p {
  color: rgba(255, 255, 255, 0.4);
  font-size: 13px;
}

@media (max-width: 768px) {
  .footer-grid {
    grid-template-columns: 1fr 1fr;
  }
  .footer-brand {
    grid-column: span 2;
  }
}

@media (max-width: 480px) {
  .footer-grid {
    grid-template-columns: 1fr;
  }
  .footer-brand {
    grid-column: span 1;
  }
}
</style>
