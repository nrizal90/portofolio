<template>
  <header class="bg-white dark:bg-gray-800 shadow-md sticky top-0 z-50">
    <nav class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
      <!-- Logo -->
      <router-link to="/" class="text-2xl font-bold text-blue-500 hover:text-blue-600 transition">
        Nurul Rizal
      </router-link>

      <!-- Navigation Links - Desktop -->
      <div class="hidden md:flex gap-8">
        <router-link 
          to="/" 
          class="text-gray-700 dark:text-gray-300 hover:text-blue-500 dark:hover:text-blue-400 transition"
          active-class="text-blue-500 dark:text-blue-400 font-semibold"
        >
          Home
        </router-link>
        <router-link 
          to="/about" 
          class="text-gray-700 dark:text-gray-300 hover:text-blue-500 dark:hover:text-blue-400 transition"
          active-class="text-blue-500 dark:text-blue-400 font-semibold"
        >
          About
        </router-link>
        <router-link 
          to="/projects" 
          class="text-gray-700 dark:text-gray-300 hover:text-blue-500 dark:hover:text-blue-400 transition"
          active-class="text-blue-500 dark:text-blue-400 font-semibold"
        >
          Projects
        </router-link>
        <!-- <router-link 
          to="/blog" 
          class="text-gray-700 dark:text-gray-300 hover:text-blue-500 dark:hover:text-blue-400 transition"
          active-class="text-blue-500 dark:text-blue-400 font-semibold"
        >
          Blog
        </router-link> -->
        <!-- <router-link 
          to="/contact" 
          class="text-gray-700 dark:text-gray-300 hover:text-blue-500 dark:hover:text-blue-400 transition"
          active-class="text-blue-500 dark:text-blue-400 font-semibold"
        >
          Contact
        </router-link> -->
      </div>

      <!-- Dark Mode Toggle & Mobile Menu -->
      <div class="flex gap-4 items-center">
        <button 
          @click="toggleDarkMode"
          class="w-10 h-10 bg-gray-200 dark:bg-gray-700 rounded-lg flex items-center justify-center hover:bg-gray-300 dark:hover:bg-gray-600 transition"
        >
          <span class="text-lg">{{ isDark ? '☀️' : '🌙' }}</span>
        </button>

        <!-- Mobile Menu Button -->
        <button 
          v-if="!isMobileMenuOpen"
          @click="isMobileMenuOpen = true"
          class="md:hidden w-10 h-10 bg-gray-200 dark:bg-gray-700 rounded-lg flex items-center justify-center hover:bg-gray-300 dark:hover:bg-gray-600 transition"
        >
          ☰
        </button>
      </div>
    </nav>

    <!-- Mobile Menu -->
    <div v-if="isMobileMenuOpen" class="md:hidden bg-gray-50 dark:bg-gray-700 border-t border-gray-200 dark:border-gray-600">
      <div class="max-w-4xl mx-auto px-4 py-4 space-y-2">
        <router-link 
          to="/" 
          @click="isMobileMenuOpen = false"
          class="block px-4 py-2 text-gray-700 dark:text-gray-300 hover:bg-gray-200 dark:hover:bg-gray-600 rounded-lg transition"
        >
          Home
        </router-link>
        <router-link 
          to="/about" 
          @click="isMobileMenuOpen = false"
          class="block px-4 py-2 text-gray-700 dark:text-gray-300 hover:bg-gray-200 dark:hover:bg-gray-600 rounded-lg transition"
        >
          About
        </router-link>
        <router-link 
          to="/projects" 
          @click="isMobileMenuOpen = false"
          class="block px-4 py-2 text-gray-700 dark:text-gray-300 hover:bg-gray-200 dark:hover:bg-gray-600 rounded-lg transition"
        >
          Projects
        </router-link>
        <router-link 
          to="/blog" 
          @click="isMobileMenuOpen = false"
          class="block px-4 py-2 text-gray-700 dark:text-gray-300 hover:bg-gray-200 dark:hover:bg-gray-600 rounded-lg transition"
        >
          Blog
        </router-link>
        <router-link 
          to="/contact" 
          @click="isMobileMenuOpen = false"
          class="block px-4 py-2 text-gray-700 dark:text-gray-300 hover:bg-gray-200 dark:hover:bg-gray-600 rounded-lg transition"
        >
          Contact
        </router-link>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'Header',
  data() {
    return {
      isMobileMenuOpen: false,
      isDark: false
    }
  },
  mounted() {
    // Check if dark mode is enabled
    this.isDark = document.documentElement.classList.contains('dark')
  },
  methods: {
    toggleDarkMode() {
      this.isDark = !this.isDark
      if (this.isDark) {
        document.documentElement.classList.add('dark')
        localStorage.setItem('darkMode', 'true')
      } else {
        document.documentElement.classList.remove('dark')
        localStorage.setItem('darkMode', 'false')
      }
    }
  }
}
</script>
