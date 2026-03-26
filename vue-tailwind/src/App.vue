<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div class="min-h-screen bg-[#1f1f22] text-white grid grid-rows-[auto_1fr_auto]">
    <header class="w-full border-b border-slate-300/70">
      <nav class="max-w-[1080px] mx-auto px-6 py-8">
        <div class="flex items-center gap-2 text-[18px] text-white">
          <RouterLink to="/">Home</RouterLink>
          <span>|</span>
          <RouterLink to="/about">About</RouterLink>
          <span>|</span>
          <span>Card</span>
        </div>
      </nav>
    </header>

    <main class="w-full">
      <RouterView />
    </main>

    <footer class="max-w-[1080px] mx-auto w-full px-6 py-8 text-white">
      Footer ( in the app.vue )
    </footer>
  </div>
</template>

<style scoped>
.router-link-exact-active {
  font-weight: 700;
}
</style>