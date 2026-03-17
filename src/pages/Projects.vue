<template>
  <div class="min-h-screen bg-white dark:bg-gray-900">
    <div class="max-w-4xl mx-auto py-20 px-4 sm:px-6 lg:px-8">
      <!-- Header -->
      <div class="mb-12">
        <h1 class="text-4xl font-bold text-gray-900 dark:text-white mb-4">Portfolio Proyek</h1>
        <p class="text-gray-600 dark:text-gray-300 mb-6">Showcase teknologi dan tipe sistem yang telah saya kerjakan di lingkungan enterprise dan government</p>
        <div class="h-1 w-20 bg-blue-500"></div>
      </div>

      <!-- Filter Buttons -->
      <div class="flex gap-3 mb-12 flex-wrap">
        <button 
          v-for="tag in allTags" 
          :key="tag"
          @click="selectedTag = tag"
          :class="[
            'px-4 py-2 rounded-lg transition',
            selectedTag === tag 
              ? 'bg-blue-500 text-white' 
              : 'bg-gray-200 dark:bg-gray-700 text-gray-900 dark:text-white hover:bg-gray-300 dark:hover:bg-gray-600'
          ]"
        >
          {{ tag }}
        </button>
      </div>

      <!-- Projects Grid -->
      <div class="grid md:grid-cols-2 gap-8">
        <div 
          v-for="project in filteredProjects" 
          :key="project.id"
          class="bg-gray-50 dark:bg-gray-800 rounded-lg overflow-hidden shadow-md hover:shadow-lg transition"
        >
          <!-- Project Image Placeholder -->
          <div class="w-full h-48 bg-gradient-to-r from-blue-400 to-purple-500 flex items-center justify-center">
            <span class="text-5xl">{{ project.emoji }}</span>
          </div>

          <!-- Project Content -->
          <div class="p-6">
            <h3 class="text-xl font-semibold text-gray-900 dark:text-white mb-2">{{ project.title }}</h3>
            <p class="text-gray-600 dark:text-gray-300 mb-4 text-sm">{{ project.description }}</p>
            
            <!-- Technologies -->
            <div class="flex gap-2 flex-wrap mb-4">
              <span 
                v-for="tech in project.technologies" 
                :key="tech"
                class="px-3 py-1 bg-blue-100 dark:bg-blue-900 text-blue-700 dark:text-blue-300 rounded-full text-xs"
              >
                {{ tech }}
              </span>
            </div>

            <!-- Links -->
            <div class="flex gap-3">
              <a href="#" class="flex-1 px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition text-center text-sm">
                Demo
              </a>
              <a href="#" class="flex-1 px-4 py-2 border border-gray-300 dark:border-gray-600 rounded-lg hover:bg-gray-100 dark:hover:bg-gray-700 transition text-center text-sm">
                GitHub
              </a>
            </div>
          </div>
        </div>
      </div>

      <div v-if="filteredProjects.length === 0" class="text-center py-12">
        <p class="text-gray-500 dark:text-gray-400">Tidak ada proyek dengan tag tersebut</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Projects',
  data() {
    return {
      selectedTag: 'Semua',
      projects: [
        {
          id: 1,
          title: 'eKYC Integration Platform',
          description: 'Platform integrasi eKYC (Know Your Customer) dengan dukungan liveness detection, verifikasi NIK, dan tanda tangan elektronik. Sistem untuk verifikasi identitas nasional.',
          emoji: '🔐',
          technologies: ['Java Spring Boot', 'JavaScript', 'PostgreSQL', 'RESTful API'],
          tags: ['Backend', 'Security']
        },
        {
          id: 2,
          title: 'Electronic Signature System',
          description: 'Sistem penandatanganan dokumen digital yang aman dan sesuai regulasi pemerintah. Integrasi dengan berbagai vendor external untuk signature service.',
          emoji: '✍️',
          technologies: ['PHP/Laravel', 'Spring Boot', 'PostgreSQL', 'API Integration'],
          tags: ['Backend', 'Security']
        },
        {
          id: 3,
          title: 'Matching & Recommendation Engine',
          description: 'Engine untuk matching dan rekomendasi berbasis parameter bobot yang dapat dikonfigurasi. Dashboard dengan job suggestion dan notifikasi real-time.',
          emoji: '🎯',
          technologies: ['Spring Boot', 'JavaScript', 'PostgreSQL', 'Dashboard'],
          tags: ['Backend', 'Frontend']
        },
        {
          id: 4,
          title: 'Complaint & Monitoring Dashboard',
          description: 'Dashboard pengaduan terintegrasi dengan visualisasi data dan monitoring sistem. Mendukung pengambilan keputusan berbasis data real-time.',
          emoji: '📊',
          technologies: ['JavaScript/Vue', 'PHP', 'PostgreSQL', 'Data Visualization'],
          tags: ['Frontend', 'Dashboard']
        },
        {
          id: 5,
          title: 'Document Management Portal',
          description: 'Portal manajemen dokumen internal dengan role-based access, workflow automation, dan versioning system untuk perusahaan enterprise.',
          emoji: '📁',
          technologies: ['PHP/Laravel', 'JavaScript', 'PostgreSQL', 'Workflow'],
          tags: ['Backend', 'Frontend']
        },
        {
          id: 6,
          title: 'Notification & Event Service',
          description: 'Layanan notifikasi email otomatis dan event-driven architecture untuk integrasi sistem. Support untuk G2G (Government to Government) communication.',
          emoji: '🔔',
          technologies: ['Spring Boot', 'PHP', 'RESTful API', 'Queue System'],
          tags: ['Backend', 'Integration']
        },
        {
          id: 7,
          title: 'eOffice System',
          description: 'Aplikasi e-Office untuk manajemen alur kerja administrasi dan penyelesaian dokumen internal organisasi pemerintah.',
          emoji: '💼',
          technologies: ['PHP/Laravel', 'JavaScript', 'PostgreSQL', 'Workflow Engine'],
          tags: ['Backend', 'Frontend']
        },
        {
          id: 8,
          title: 'API Gateway & Integration Hub',
          description: 'Gateway untuk integrasi lintas instansi dengan dukungan keamanan tingkat tinggi, monitoring, dan rate limiting untuk sistem publik.',
          emoji: '🌐',
          technologies: ['Spring Boot', 'Java', 'RESTful API', 'Security'],
          tags: ['Backend', 'Integration']
        }
      ]
    }
  },
  computed: {
    allTags() {
      const tags = new Set(['Semua'])
      this.projects.forEach(project => {
        project.tags.forEach(tag => tags.add(tag))
      })
      return Array.from(tags)
    },
    filteredProjects() {
      if (this.selectedTag === 'Semua') {
        return this.projects
      }
      return this.projects.filter(project => project.tags.includes(this.selectedTag))
    }
  }
}
</script>
