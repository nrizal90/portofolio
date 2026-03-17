<template>
  <footer class="bg-gray-100 dark:bg-gray-800 border-t border-gray-200 dark:border-gray-700 mt-20">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <div class="grid md:grid-cols-3 gap-8 mb-8">
        <!-- About -->
        <div>
          <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-4">Tentang</h3>
          <p class="text-gray-600 dark:text-gray-400">
            Fullstack Developer 10+ tahun dengan expertise di sistem enterprise, government systems, eKYC, dan electronic signature solutions.
          </p>
        </div>

        <!-- Quick Links -->
        <div>
          <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-4">Quick Links</h3>
          <ul class="space-y-2 text-gray-600 dark:text-gray-400">
            <li><a href="/" class="hover:text-blue-500 transition">Home</a></li>
            <li><a href="/about" class="hover:text-blue-500 transition">About</a></li>
            <!-- <li><a href="/projects" class="hover:text-blue-500 transition">Projects</a></li>
            <li><a href="/blog" class="hover:text-blue-500 transition">Blog</a></li> -->
          </ul>
        </div>

        <!-- Social Links -->
        <div>
          <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-4">Follow Me</h3>
          <div class="flex gap-8 justify-center md:justify-start">
            <a href="https://github.com/nrizal90" target="_blank" class="w-16 h-16 bg-gray-800 dark:bg-gray-600 text-white rounded-full flex items-center justify-center hover:bg-gray-900 transition text-2xl">
              <span>🐙</span>
            </a>
            <a href="https://www.linkedin.com/in/nurul-rizal-025237195/" target="_blank" class="w-16 h-16 bg-blue-600 dark:bg-blue-700 text-white rounded-full flex items-center justify-center hover:bg-blue-700 transition text-2xl">
              <span>💼</span>
            </a>
            <a href="mailto:nurulrizal90@gmail.com" class="w-16 h-16 bg-red-500 dark:bg-red-600 text-white rounded-full flex items-center justify-center hover:bg-red-600 transition text-2xl">
              <span>📧</span>
            </a>
          </div>
        </div>
      </div>

      <div class="border-t border-gray-300 dark:border-gray-700 pt-8">
        <p class="text-center text-gray-600 dark:text-gray-400">
          © 2026 Nurul Rizal. All rights reserved.
        </p>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'Footer'
}
</script>
