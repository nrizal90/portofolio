<template>
  <div class="min-h-screen bg-white dark:bg-gray-900">
    <div class="max-w-4xl mx-auto py-20 px-4 sm:px-6 lg:px-8">
      <!-- Header -->
      <div class="mb-12">
        <h1 class="text-4xl font-bold text-gray-900 dark:text-white mb-4">Nurul Rizal</h1>
        <p class="text-lg text-gray-600 dark:text-gray-300 font-semibold mb-2">Fullstack Developer | 10+ Years Experience</p>
        <div class="h-1 w-20 bg-blue-500"></div>
      </div>

      <!-- Main Content -->
      <div class="grid md:grid-cols-3 gap-8">
        <!-- Left Side - Bio -->
        <div class="md:col-span-2">
          <div class="bg-gray-50 dark:bg-gray-800 p-8 rounded-lg mb-8">
            <h2 class="text-2xl font-semibold text-gray-900 dark:text-white mb-4">Profil Profesional</h2>
            <p class="text-gray-600 dark:text-gray-300 mb-4">
              Fullstack Developer dengan pengalaman lebih dari 10 tahun dalam pengembangan, pemeliharaan, dan peningkatan aplikasi skala besar pada lingkungan pemerintahan, BUMN, dan layanan publik.
            </p>
            <p class="text-gray-600 dark:text-gray-300 mb-4">
              Memiliki keahlian kuat dalam pengembangan backend dan frontend menggunakan PHP, Java (Spring Boot), JavaScript, serta arsitektur RESTful API. Berpengalaman dalam membangun sistem yang aman, skalabel, dan sesuai regulasi.
            </p>
            <p class="text-gray-600 dark:text-gray-300">
              Terbiasa bekerja pada sistem kritikal dengan data sensitif, integrasi lintas instansi, optimasi database, dan dukungan operasional sistem produksi tingkat enterprise.
            </p>
          </div>

          <!-- Key Specializations -->
          <div class="mb-8">
            <h2 class="text-2xl font-semibold text-gray-900 dark:text-white mb-6">Keahlian Utama</h2>
            <div class="grid md:grid-cols-3 gap-4">
              <div class="bg-blue-50 dark:bg-blue-900/20 p-4 rounded-lg border border-blue-200 dark:border-blue-800">
                <h3 class="font-semibold text-gray-900 dark:text-white mb-3 text-sm uppercase">Backend</h3>
                <div class="space-y-2 text-sm text-gray-600 dark:text-gray-300">
                  <div>• PHP & Laravel</div>
                  <div>• Java Spring Boot</div>
                  <div>• RESTful API Design</div>
                  <div>• Microservices</div>
                </div>
              </div>
              <div class="bg-green-50 dark:bg-green-900/20 p-4 rounded-lg border border-green-200 dark:border-green-800">
                <h3 class="font-semibold text-gray-900 dark:text-white mb-3 text-sm uppercase">Database</h3>
                <div class="space-y-2 text-sm text-gray-600 dark:text-gray-300">
                  <div>• PostgreSQL</div>
                  <div>• MySQL/MariaDB</div>
                  <div>• Query Optimization</div>
                  <div>• Database Migration</div>
                </div>
              </div>
              <div class="bg-purple-50 dark:bg-purple-900/20 p-4 rounded-lg border border-purple-200 dark:border-purple-800">
                <h3 class="font-semibold text-gray-900 dark:text-white mb-3 text-sm uppercase">Specialization</h3>
                <div class="space-y-2 text-sm text-gray-600 dark:text-gray-300">
                  <div>• eKYC Integration</div>
                  <div>• Electronic Signature</div>
                  <div>• System Integration</div>
                  <div>• Security & Compliance</div>
                </div>
              </div>
            </div>
          </div>

          <!-- Skills Grid -->
          <div class="mb-8">
            <h2 class="text-2xl font-semibold text-gray-900 dark:text-white mb-6">Technical Skills</h2>
            
            <div class="space-y-4">
              <div>
                <div class="flex justify-between items-center mb-2">
                  <span class="font-semibold text-gray-700 dark:text-gray-300">Backend (PHP, Laravel, Spring Boot)</span>
                  <span class="text-sm text-gray-500">95%</span>
                </div>
                <div class="w-full bg-gray-200 dark:bg-gray-700 rounded-full h-2">
                  <div class="bg-blue-500 h-2 rounded-full" style="width: 95%"></div>
                </div>
              </div>
              <div>
                <div class="flex justify-between items-center mb-2">
                  <span class="font-semibold text-gray-700 dark:text-gray-300">Database & Optimization</span>
                  <span class="text-sm text-gray-500">90%</span>
                </div>
                <div class="w-full bg-gray-200 dark:bg-gray-700 rounded-full h-2">
                  <div class="bg-green-500 h-2 rounded-full" style="width: 90%"></div>
                </div>
              </div>
              <div>
                <div class="flex justify-between items-center mb-2">
                  <span class="font-semibold text-gray-700 dark:text-gray-300">RESTful API & Integration</span>
                  <span class="text-sm text-gray-500">92%</span>
                </div>
                <div class="w-full bg-gray-200 dark:bg-gray-700 rounded-full h-2">
                  <div class="bg-purple-500 h-2 rounded-full" style="width: 92%"></div>
                </div>
              </div>
              <div>
                <div class="flex justify-between items-center mb-2">
                  <span class="font-semibold text-gray-700 dark:text-gray-300">Frontend (JavaScript, Vue.js)</span>
                  <span class="text-sm text-gray-500">85%</span>
                </div>
                <div class="w-full bg-gray-200 dark:bg-gray-700 rounded-full h-2">
                  <div class="bg-yellow-500 h-2 rounded-full" style="width: 85%"></div>
                </div>
              </div>
              <div>
                <div class="flex justify-between items-center mb-2">
                  <span class="font-semibold text-gray-700 dark:text-gray-300">Security & System Architecture</span>
                  <span class="text-sm text-gray-500">88%</span>
                </div>
                <div class="w-full bg-gray-200 dark:bg-gray-700 rounded-full h-2">
                  <div class="bg-red-500 h-2 rounded-full" style="width: 88%"></div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Right Side - Experience & Education -->
        <div class="space-y-6">
          <!-- Experience -->
          <div class="bg-blue-50 dark:bg-blue-900/20 border border-blue-200 dark:border-blue-800 p-6 rounded-lg">
            <h3 class="font-semibold text-gray-900 dark:text-white mb-4 uppercase text-sm">Pengalaman Terbaru</h3>
            <div class="space-y-4 text-sm">
              <div>
                <p class="font-semibold text-gray-900 dark:text-white">Fullstack Developer</p>
                <p class="text-gray-600 dark:text-gray-300">KP2MI (Kementeri Perlindungan Pekerja Migran)</p>
                <p class="text-gray-500 dark:text-gray-400">Okt 2025 - Des 2025</p>
              </div>
              <hr class="border-blue-200 dark:border-blue-800" />
              <div>
                <p class="font-semibold text-gray-900 dark:text-white">Fullstack Developer</p>
                <p class="text-gray-600 dark:text-gray-300">Perum Peruri</p>
                <p class="text-gray-500 dark:text-gray-400">2022 - 2026</p>
              </div>
              <hr class="border-blue-200 dark:border-blue-800" />
              <div>
                <p class="font-semibold text-gray-900 dark:text-white">Project Manager / Tech Lead</p>
                <p class="text-gray-600 dark:text-gray-300">PSrE (Penyelenggara Sertifikasi Elektronik)</p>
                <p class="text-gray-500 dark:text-gray-400">2023 - 2024</p>
              </div>
            </div>
          </div>

          <!-- Education -->
          <div class="bg-green-50 dark:bg-green-900/20 border border-green-200 dark:border-green-800 p-6 rounded-lg">
            <h3 class="font-semibold text-gray-900 dark:text-white mb-4 uppercase text-sm">Pendidikan</h3>
            <div class="space-y-3 text-sm">
              <div>
                <p class="font-semibold text-gray-900 dark:text-white">Sarjana Sains Terapan (S.Tr)</p>
                <p class="text-gray-600 dark:text-gray-300">STMI Jakarta</p>
                <p class="text-gray-500 dark:text-gray-400">2008 - 2015</p>
              </div>
            </div>
          </div>

          <!-- Key Stats -->
          <div class="bg-purple-50 dark:bg-purple-900/20 border border-purple-200 dark:border-purple-800 p-6 rounded-lg">
            <h3 class="font-semibold text-gray-900 dark:text-white mb-4 uppercase text-sm">Statistik</h3>
            <div class="space-y-3">
              <div class="flex justify-between items-center">
                <span class="text-gray-600 dark:text-gray-300">Pengalaman</span>
                <span class="font-bold text-lg text-gray-900 dark:text-white">10+</span>
              </div>
              <div class="flex justify-between items-center">
                <span class="text-gray-600 dark:text-gray-300">Proyek Selesai</span>
                <span class="font-bold text-lg text-gray-900 dark:text-white">50+</span>
              </div>
              <div class="flex justify-between items-center">
                <span class="text-gray-600 dark:text-gray-300">Teknologi</span>
                <span class="font-bold text-lg text-gray-900 dark:text-white">15+</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'About'
}
</script>
