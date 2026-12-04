<!--
File untuk untuk bagian header yang berisi navbar (navigation bar), file dibuat terpisah agar bisa digunakan
di file/komponen lain.
-->
<template>
  <nav class="bg-slate-900 text-white shadow-lg">
    <div class="container-side-boundaries items-center justify-between p-5">

      <!-- Untuk bagian nama website pada navbar -->
      <a href="/" class="text-[20px]">
        ifandika.github.io
      </a>

      <!-- Untuk bagian daftar menu yang ada di navbar -->
      <ul class="hidden md:flex items-center gap-8">
        <li v-for="item in navItems" :key="item.name">
          <a
            :href="item.link"
            class="hover:text-blue-400 transition duration-300"
          >
            {{ item.name }}
          </a>
        </li>
      </ul>

      <!-- Untuk bagian menu hamburger, muncul ketika mode mobile -->
      <button
        @click="isMenuOpen = !isMenuOpen"
        class="md:hidden flex flex-col gap-1.5 p-2"
        :aria-expanded="isMenuOpen"
        aria-label="Toggle menu"
      >
        <span
          class="w-6 h-0.5 bg-white transition"
          :class="isMenuOpen ? 'rotate-45 translate-y-2' : ''"
        ></span>

        <span
          class="w-6 h-0.5 bg-white transition"
          :class="isMenuOpen ? 'opacity-0' : ''"
        ></span>

        <span
          class="w-6 h-0.5 bg-white transition"
          :class="isMenuOpen ? '-rotate-45 -translate-y-2' : ''"
        ></span>
      </button>
    </div>

    <!-- Untuk menu hamburger dimana menampilkan menu dalam daftar ketika menu hamburger di klik -->
    <div
      v-if="isMenuOpen"
      class="md:hidden border-t border-slate-700"
    >
      <ul class="flex flex-col px-6 py-3 gap-2">
        <li v-for="item in navItems" :key="item.name">
          <a
            :href="item.link"
            @click="isMenuOpen = false"
            class="block py-3 hover:text-blue-400 transition"
          >
            {{ item.name }}
          </a>
        </li>
      </ul>
    </div>
  </nav>
</template>


<script setup>
import { ref } from 'vue'

/**
 * Variabel isMenuOpen digunakan untuk indikator status menu hamburger, ketik dalam mode mobile menu
 * hamburger akan muncul, jadi ketika di klik maka akan menampilkan menu dalam bentuk daftar dan nilai
 * dari variabel isMenuOpen = true, ketika menu hamburger di tutup nilai akan menjadi false
 */
const isMenuOpen = ref(false)

/**
 * Variabel navItems berfungsi untuk menyimpan nilai nama alamat dan url alamat tersebut menuju kemana
 */
const navItems = [
  { name: 'Home', link: '/' },
  { name: 'Articles', link: '/articles' },
  { name: 'Projetcs', link: '/projects' },
  { name: 'CV', link: '/cv' },
  { name: 'Login', link: '/sign-in' },
]
</script>