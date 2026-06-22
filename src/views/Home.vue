<template>
  <Layout>
    <div class="bg-white rounded-xl shadow p-6">
      <h2 class="text-2xl font-semibold mb-4 text-purple-700">🏠 Selamat Datang di Manhwa Corner</h2>
      <p class="text-gray-600 mb-4">Temukan rekomendasi manhwa terbaik pilihan kami!</p>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mt-6">
        <div class="bg-purple-50 rounded-lg p-4 border border-purple-200">
          <h3 class="font-bold text-purple-700 mb-1">Solo Leveling</h3>
          <p class="text-sm text-gray-500">Action · Fantasy</p>
          <p class="text-sm text-gray-600 mt-2">Sung Jinwoo, hunter terlemah yang berubah menjadi terkuat.</p>
        </div>
        <div class="bg-purple-50 rounded-lg p-4 border border-purple-200">
          <h3 class="font-bold text-purple-700 mb-1">Tower of God</h3>
          <p class="text-sm text-gray-500">Adventure · Mystery</p>
          <p class="text-sm text-gray-600 mt-2">Bam mendaki menara demi menemukan Rachel.</p>
        </div>
        <div class="bg-purple-50 rounded-lg p-4 border border-purple-200">
          <h3 class="font-bold text-purple-700 mb-1">Omniscient Reader</h3>
          <p class="text-sm text-gray-500">Action · Isekai</p>
          <p class="text-sm text-gray-600 mt-2">Dunia berubah menjadi novel yang pernah ia baca.</p>
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '../components/Layout.vue'
</script>