<template>
  <div class="min-h-screen bg-white dark:bg-gray-900">
    <div class="max-w-4xl mx-auto py-20 px-4 sm:px-6 lg:px-8">
      <!-- Header -->
      <div class="mb-12 text-center">
        <h1 class="text-4xl font-bold text-gray-900 dark:text-white mb-4">Hubungi Saya</h1>
        <p class="text-gray-600 dark:text-gray-300 mb-6">Terbuka untuk diskusi, kolaborasi, atau opportunity baru</p>
        <div class="h-1 w-20 bg-blue-500 mx-auto"></div>
      </div>

      <div class="grid md:grid-cols-2 gap-12">
        <!-- Contact Form -->
        <div>
          <form @submit.prevent="submitForm" class="space-y-6">
            <div>
              <input 
                v-model="form.name"
                type="text" 
                required
                placeholder="Masukkan nama Anda"
                class="w-full px-4 py-3 border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-800 text-gray-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500"
              />
            </div>

            <div>
              <label class="block text-gray-900 dark:text-white font-semibold mb-2">Email</label>
              <input 
                v-model="form.email"
                type="email" 
                required
                placeholder="Masukkan email Anda"
                class="w-full px-4 py-3 border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-800 text-gray-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500"
              />
            </div>

            <div>
              <label class="block text-gray-900 dark:text-white font-semibold mb-2">Subjek</label>
              <input 
                v-model="form.subject"
                type="text" 
                required
                placeholder="Masukkan subjek pesan"
                class="w-full px-4 py-3 border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-800 text-gray-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500"
              />
            </div>

            <div>
              <label class="block text-gray-900 dark:text-white font-semibold mb-2">Pesan</label>
              <textarea 
                v-model="form.message"
                required
                rows="6"
                placeholder="Masukkan pesan Anda"
                class="w-full px-4 py-3 border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-800 text-gray-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500"
              ></textarea>
            </div>

            <button 
              type="submit"
              class="w-full px-6 py-3 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition font-semibold"
            >
              Kirim Pesan
            </button>

            <div v-if="submitMessage" :class="[
              'p-4 rounded-lg',
              submitMessage.type === 'success' 
                ? 'bg-green-100 dark:bg-green-900 text-green-700 dark:text-green-300'
                : 'bg-red-100 dark:bg-red-900 text-red-700 dark:text-red-300'
            ]">
              {{ submitMessage.text }}
            </div>
          </form>
        </div>

        <!-- Contact Information -->
        <div class="space-y-8">
          <div class="bg-blue-50 dark:bg-blue-900 p-6 rounded-lg">
            <h3 class="text-xl font-semibold text-gray-900 dark:text-white mb-2 flex items-center gap-2">
              <span>📧</span> Email
            </h3>
            <p class="text-gray-600 dark:text-gray-300">
              <a href="mailto:nurulrizal90@gmail.com" class="hover:text-blue-500 transition font-semibold">
                nurulrizal90@gmail.com
              </a>
            </p>
          </div>

          <div class="bg-purple-50 dark:bg-purple-900 p-6 rounded-lg">
            <h3 class="text-xl font-semibold text-gray-900 dark:text-white mb-2 flex items-center gap-2">
              <span>📍</span> Lokasi
            </h3>
            <p class="text-gray-600 dark:text-gray-300">
              Jakarta Timur, Indonesia
            </p>
          </div>

          <!-- Social Media -->
          <div>
            <h3 class="text-xl font-semibold text-gray-900 dark:text-white mb-4">Follow & Connect</h3>
            <div class="grid grid-cols-3 gap-4">
              <a href="https://github.com/nrizal90" target="_blank" class="w-12 h-12 bg-gray-800 dark:bg-gray-600 rounded-lg flex items-center justify-center hover:bg-gray-900 transition text-white font-bold">
                <span class="text-lg">🐙</span>
              </a>
              <a href="https://www.linkedin.com/in/nurul-rizal-025237195/" target="_blank" class="w-12 h-12 bg-blue-600 dark:bg-blue-700 rounded-lg flex items-center justify-center hover:bg-blue-700 transition text-white font-bold">
                <span class="text-lg">💼</span>
              </a>
              <a href="mailto:nurulrizal90@gmail.com" class="w-12 h-12 bg-red-500 dark:bg-red-600 rounded-lg flex items-center justify-center hover:bg-red-600 transition text-white font-bold">
                <span class="text-lg">✉️</span>
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Contact',
  data() {
    return {
      form: {
        name: '',
        email: '',
        subject: '',
        message: ''
      },
      submitMessage: null
    }
  },
  methods: {
    submitForm() {
      // Validasi form
      if (!this.form.name || !this.form.email || !this.form.subject || !this.form.message) {
        this.submitMessage = {
          type: 'error',
          text: 'Semua field harus diisi!'
        }
        return
      }

      // Simulate form submission
      console.log('Form submitted:', this.form)
      
      // Success message
      this.submitMessage = {
        type: 'success',
        text: 'Pesan Anda telah berhasil dikirim! Saya akan segera merespons.'
      }

      // Reset form
      this.form = {
        name: '',
        email: '',
        subject: '',
        message: ''
      }

      // Clear message after 5 seconds
      setTimeout(() => {
        this.submitMessage = null
      }, 5000)
    }
  }
}
</script>
