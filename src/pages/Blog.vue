<template>
  <div class="min-h-screen bg-white dark:bg-gray-900">
    <div class="max-w-4xl mx-auto py-20 px-4 sm:px-6 lg:px-8">
      <!-- Header -->
      <div class="mb-12">
        <h1 class="text-4xl font-bold text-gray-900 dark:text-white mb-4">Blog</h1>
        <p class="text-gray-600 dark:text-gray-300 mb-6">Artikel dan tips tentang web development</p>
        <div class="h-1 w-20 bg-blue-500"></div>
      </div>

      <!-- Search -->
      <div class="mb-8">
        <input 
          v-model="searchQuery"
          type="text" 
          placeholder="Cari artikel..." 
          class="w-full px-4 py-3 border border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-800 text-gray-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
      </div>

      <!-- Articles List -->
      <div class="space-y-6">
        <article 
          v-for="post in filteredPosts" 
          :key="post.id"
          class="bg-gray-50 dark:bg-gray-800 p-6 rounded-lg hover:shadow-lg transition border border-gray-200 dark:border-gray-700"
        >
          <div class="flex flex-col md:flex-row md:items-start md:justify-between gap-4">
            <div class="flex-1">
              <h2 class="text-2xl font-semibold text-gray-900 dark:text-white mb-2 hover:text-blue-500 cursor-pointer">
                {{ post.title }}
              </h2>
              <p class="text-gray-600 dark:text-gray-300 mb-4">{{ post.excerpt }}</p>
              
              <!-- Meta Info -->
              <div class="flex gap-4 text-sm text-gray-500 dark:text-gray-400 flex-wrap">
                <span>📅 {{ formatDate(post.date) }}</span>
                <span>⏱️ {{ post.readTime }} min read</span>
                <span>👤 By {{ post.author }}</span>
              </div>

              <!-- Tags -->
              <div class="flex gap-2 flexwrap mt-4">
                <span 
                  v-for="tag in post.tags" 
                  :key="tag"
                  class="px-3 py-1 bg-blue-100 dark:bg-blue-900 text-blue-700 dark:text-blue-300 rounded-full text-xs"
                >
                  {{ tag }}
                </span>
              </div>
            </div>
            
            <button class="px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition whitespace-nowrap">
              Baca Selengkapnya
            </button>
          </div>
        </article>
      </div>

      <div v-if="filteredPosts.length === 0" class="text-center py-12">
        <p class="text-gray-500 dark:text-gray-400">Tidak ada artikel yang sesuai dengan pencarian</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Blog',
  data() {
    return {
      searchQuery: '',
      posts: [
        {
          id: 1,
          title: 'Getting Started with Vue 3 Composition API',
          excerpt: 'Pelajari cara menggunakan Composition API di Vue 3 untuk kode yang lebih terstruktur dan reusable',
          date: new Date('2024-03-15'),
          readTime: 5,
          author: 'Nama Anda',
          tags: ['Vue.js', 'JavaScript', 'Tutorial'],
          category: 'Technical'
        },
        {
          id: 2,
          title: 'Best Practices for Responsive Design',
          excerpt: 'Tips dan trik untuk membuat website yang responsif dan user-friendly di semua device',
          date: new Date('2024-03-10'),
          readTime: 8,
          author: 'Nama Anda',
          tags: ['CSS', 'Design', 'UI'],
          category: 'Design'
        },
        {
          id: 3,
          title: 'Understanding Async/Await in JavaScript',
          excerpt: 'Deep dive ke dalam async/await dan bagaimana menggunakannya untuk menangani asynchronous operations',
          date: new Date('2024-03-05'),
          readTime: 12,
          author: 'Nama Anda',
          tags: ['JavaScript', 'Async', 'Tutorial'],
          category: 'Technical'
        },
        {
          id: 4,
          title: 'Tailwind CSS Tips & Tricks',
          excerpt: 'Cara memaksimalkan Tailwind CSS untuk styling yang lebih cepat dan efisien',
          date: new Date('2024-02-28'),
          readTime: 6,
          author: 'Nama Anda',
          tags: ['CSS', 'Tailwind', 'Tools'],
          category: 'Design'
        },
        {
          id: 5,
          title: 'Building a REST API with Node.js',
          excerpt: 'Panduan lengkap membuat REST API yang scalable dan maintainable menggunakan Node.js dan Express',
          date: new Date('2024-02-20'),
          readTime: 15,
          author: 'Nama Anda',
          tags: ['Node.js', 'Backend', 'API'],
          category: 'Backend'
        },
        {
          id: 6,
          title: 'Web Performance Optimization',
          excerpt: 'Strategi dan teknik untuk mengoptimalkan performa website dan meningkatkan user experience',
          date: new Date('2024-02-15'),
          readTime: 10,
          author: 'Nama Anda',
          tags: ['Performance', 'Optimization', 'Web'],
          category: 'Technical'
        }
      ]
    }
  },
  computed: {
    filteredPosts() {
      return this.posts.filter(post => 
        post.title.toLowerCase().includes(this.searchQuery.toLowerCase()) ||
        post.excerpt.toLowerCase().includes(this.searchQuery.toLowerCase()) ||
        post.tags.some(tag => tag.toLowerCase().includes(this.searchQuery.toLowerCase()))
      ).sort((a, b) => b.date - a.date)
    }
  },
  methods: {
    formatDate(date) {
      return new Date(date).toLocaleDateString('id-ID', { 
        year: 'numeric', 
        month: 'long', 
        day: 'numeric' 
      })
    }
  }
}
</script>
