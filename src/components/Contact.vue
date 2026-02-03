<script setup>
import { ref } from 'vue'
import emailjs from '@emailjs/browser'

const form = ref({
  name: '',
  message: ''
})

const loading = ref(false)
const submitStatus = ref(null) // 'success' | 'error' | null
const errorMessage = ref('')

const handleSubmit = async () => {
  loading.value = true
  submitStatus.value = null

  try {
    await emailjs.send(
      import.meta.env.VITE_EMAILJS_SERVICE_ID,
      import.meta.env.VITE_EMAILJS_TEMPLATE_ID,
      {
        from_name: form.value.name,
        message: form.value.message
      },
      import.meta.env.VITE_EMAILJS_PUBLIC_KEY
    )

    submitStatus.value = 'success'
    form.value = { name: '', message: '' }
  } catch (error) {
    console.error('EmailJS error:', error)
    submitStatus.value = 'error'
    errorMessage.value = 'Failed to send. Please email us directly at coldflame@coldflameus.com'
  } finally {
    loading.value = false
  }
}

const resetStatus = () => {
  submitStatus.value = null
}
</script>

<template>
  <section id="contact" class="contact">
    <div class="container">
      <div class="contact-grid">
        <div class="contact-info">
          <h2 class="section-title" style="text-align: left">
            Start Your Medical Journey
          </h2>
          <p class="contact-desc">
            Get a free consultation with our medical coordinators.
            We'll review your case and provide personalized recommendations.
          </p>

          <div class="contact-details">
            <div class="contact-item">
              <span class="contact-icon">📧</span>
              <div>
                <div class="contact-label">Email</div>
                <a href="mailto:coldflame@coldflameus.com" class="contact-value">coldflame@coldflameus.com</a>
              </div>
            </div>
          </div>
        </div>

        <form class="contact-form" @submit.prevent="handleSubmit">
          <div class="form-group">
            <label>Full Name</label>
            <input v-model="form.name" type="text" required />
          </div>

          <div class="form-group">
            <label>Message</label>
            <textarea
              v-model="form.message"
              rows="4"
              placeholder="Describe your medical needs..."
            ></textarea>
          </div>

          <button type="submit" class="btn btn-primary btn-full" :disabled="loading">
            <span v-if="loading">Sending...</span>
            <span v-else>Request Free Consultation</span>
          </button>

          <div v-if="submitStatus === 'success'" class="form-message success">
            <span class="message-icon">✓</span>
            <div>
              <strong>Message Sent!</strong>
              <p>Thank you! We will contact you within 24 hours.</p>
            </div>
            <button type="button" @click="resetStatus" class="close-btn">&times;</button>
          </div>

          <div v-if="submitStatus === 'error'" class="form-message error">
            <span class="message-icon">!</span>
            <div>
              <strong>Send Failed</strong>
              <p>{{ errorMessage }}</p>
            </div>
            <button type="button" @click="resetStatus" class="close-btn">&times;</button>
          </div>
        </form>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact {
  padding: 100px 0;
}

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: start;
}

.contact-desc {
  color: var(--text-light);
  font-size: 17px;
  line-height: 1.7;
  margin-bottom: 32px;
}

.contact-details {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 16px;
}

.contact-icon {
  font-size: 24px;
}

.contact-label {
  font-size: 13px;
  color: var(--text-light);
}

.contact-value {
  font-weight: 500;
}

.contact-form {
  background: var(--bg-light);
  padding: 32px;
  border-radius: 16px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  font-size: 14px;
  font-weight: 500;
  margin-bottom: 8px;
}

.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 12px 16px;
  border: 1px solid var(--border);
  border-radius: 8px;
  font-size: 15px;
  font-family: inherit;
  transition: border-color 0.2s;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--primary);
}

.btn-full {
  width: 100%;
}

button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.form-message {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding: 16px;
  border-radius: 8px;
  margin-top: 16px;
}

.form-message.success {
  background: #d4edda;
  border: 1px solid #c3e6cb;
  color: #155724;
}

.form-message.error {
  background: #f8d7da;
  border: 1px solid #f5c6cb;
  color: #721c24;
}

.message-icon {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  flex-shrink: 0;
}

.success .message-icon {
  background: #28a745;
  color: white;
}

.error .message-icon {
  background: #dc3545;
  color: white;
}

.close-btn {
  margin-left: auto;
  background: none;
  border: none;
  font-size: 20px;
  cursor: pointer;
  opacity: 0.5;
}

.close-btn:hover {
  opacity: 1;
}

.contact-value {
  color: inherit;
  text-decoration: none;
}

.contact-value:hover {
  text-decoration: underline;
}

@media (max-width: 768px) {
  .contact-grid {
    grid-template-columns: 1fr;
  }
  .form-row {
    grid-template-columns: 1fr;
  }
  .contact {
    padding: 60px 0;
  }
}
</style>
