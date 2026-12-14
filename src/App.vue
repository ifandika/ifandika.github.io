<!--

-->
<script setup>
import Footer from './components/Footer.vue'
import Header from './components/Header.vue';
import HomePage from './pages/HomePage.vue';
</script>

<!--

-->
<template>
  <header class="sticky top-0 z-50 w-full">
    <Header/>
  </header>

  <main class="flex-1">
    <HomePage/>
  </main>

  <footer>
    <Footer/>
  </footer>
</template>