<template>
  <div class="min-h-screen bg-white dark:bg-gray-900">
    <!-- Hero Section -->
    <section class="py-20 px-4 sm:px-6 lg:px-8 max-w-4xl mx-auto">
      <div class="flex flex-col items-center text-center">
        <div class="w-24 h-24 bg-gradient-to-br from-blue-500 to-blue-600 rounded-full mb-6 flex items-center justify-center">
          <span class="text-4xl">💻</span>
        </div>
        <h1 class="text-5xl font-bold text-gray-900 dark:text-white mb-4">
          Nurul Rizal
        </h1>
        <p class="text-xl text-gray-600 dark:text-gray-300 mb-2 font-semibold">
          Fullstack Developer | 10+ Years Experience
        </p>
        <p class="text-lg text-gray-500 dark:text-gray-400 mb-8 max-w-2xl">
          Spesialis dalam pengembangan sistem enterprise untuk pemerintah dan BUMN. 
          Expert dalam backend (PHP, Java Spring Boot, Laravel), frontend (JavaScript), database optimization, 
          dan integrasi API. Berpengalaman dengan eKYC, electronic signature systems, dan aplikasi skala besar dengan 
          keamanan tingkat tinggi.
        </p>
        <div class="flex gap-4 flex-wrap justify-center">
          <router-link to="/projects" class="px-6 py-3 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition font-semibold">
            Lihat Proyek
          </router-link>
          <a href="/CV_Nurul_Rizal_Fullstack_FINAL.pdf" download class="px-6 py-3 border border-gray-300 dark:border-gray-600 rounded-lg hover:bg-gray-100 dark:hover:bg-gray-800 transition font-semibold">
            📥 Download CV
          </a>
        </div>
      </div>
    </section>

    <!-- Featured Projects -->
    <section class="py-16 px-4 sm:px-6 lg:px-8 bg-gray-50 dark:bg-gray-800">
      <div class="max-w-4xl mx-auto">
        <h2 class="text-3xl font-bold text-gray-900 dark:text-white mb-12">Area Keahlian</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div class="bg-white dark:bg-gray-700 rounded-lg p-6 shadow-md hover:shadow-lg transition">
            <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-3">Backend Development</h3>
            <p class="text-gray-600 dark:text-gray-300 mb-4 text-sm">Pengembangan sistem backend yang robust dan scalable</p>
            <div class="flex gap-2 flex-wrap">
              <span class="px-3 py-1 bg-orange-100 dark:bg-orange-900 text-orange-700 dark:text-orange-300 rounded-full text-sm">PHP</span>
              <span class="px-3 py-1 bg-red-100 dark:bg-red-900 text-red-700 dark:text-red-300 rounded-full text-sm">Java Spring Boot</span>
              <span class="px-3 py-1 bg-purple-100 dark:bg-purple-900 text-purple-700 dark:text-purple-300 rounded-full text-sm">Laravel</span>
              <span class="px-3 py-1 bg-blue-100 dark:bg-blue-900 text-blue-700 dark:text-blue-300 rounded-full text-sm">RESTful API</span>
            </div>
          </div>
          <div class="bg-white dark:bg-gray-700 rounded-lg p-6 shadow-md hover:shadow-lg transition">
            <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-3">Specialization</h3>
            <p class="text-gray-600 dark:text-gray-300 mb-4 text-sm">Sistem enterprise dengan fokus keamanan dan regulasi</p>
            <div class="flex gap-2 flex-wrap">
              <span class="px-3 py-1 bg-green-100 dark:bg-green-900 text-green-700 dark:text-green-300 rounded-full text-sm">eKYC</span>
              <span class="px-3 py-1 bg-yellow-100 dark:bg-yellow-900 text-yellow-700 dark:text-yellow-300 rounded-full text-sm">E-Signature</span>
              <span class="px-3 py-1 bg-indigo-100 dark:bg-indigo-900 text-indigo-700 dark:text-indigo-300 rounded-full text-sm">System Integration</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Section -->
    <section class="py-16 px-4 sm:px-6 lg:px-8 bg-gray-50 dark:bg-gray-800">
      <div class="max-w-4xl mx-auto text-center">
        <h2 class="text-3xl font-bold text-gray-900 dark:text-white mb-8">Terhubung Dengan Saya</h2>
        <p class="text-gray-600 dark:text-gray-300 mb-8">Open untuk diskusi, kolaborasi, atau opportunity baru</p>
        <div class="flex gap-4 justify-center flex-wrap">
          <a href="https://github.com/nrizal90" target="_blank" class="w-12 h-12 bg-gray-800 dark:bg-gray-600 rounded-full flex items-center justify-center hover:bg-gray-900 transition text-white">
            <span class="text-lg">🐙</span>
          </a>
          <a href="https://www.linkedin.com/in/nurul-rizal-025237195/" target="_blank" class="w-12 h-12 bg-blue-600 dark:bg-blue-700 rounded-full flex items-center justify-center hover:bg-blue-700 transition text-white">
            <span class="text-lg">💼</span>
          </a>
          <a href="mailto:nurulrizal90@gmail.com" class="w-12 h-12 bg-red-500 dark:bg-red-600 rounded-full flex items-center justify-center hover:bg-red-600 transition text-white">
            <span class="text-lg">✉️</span>
          </a>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'Home'
}
</script>
