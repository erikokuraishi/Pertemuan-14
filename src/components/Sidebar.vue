<template>
  <aside class="bg-gray-900 text-white w-full md:w-60 min-h-screen p-6 shadow">
    <nav class="space-y-4">
      <RouterLink to="/" class="block hover:text-purple-400 font-medium">🏠 Beranda</RouterLink>
      <RouterLink to="/about" class="block hover:text-purple-400 font-medium">📖 Tentang</RouterLink>
      <RouterLink to="/contact" class="block hover:text-purple-400 font-medium">📞 Kontak</RouterLink>
    </nav>
  </aside>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>