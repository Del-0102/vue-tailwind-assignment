<script setup>
import HeroComponent from '@/components/HeroComponent.vue'
import BaseCardComponent from '@/components/BaseCardComponent.vue'
</script>

<template>
  <div>
    <section class="max-w-[1080px] mx-auto">
      <HeroComponent />
    </section>

    <section class="bg-[#d9d9d9]">
      <div class="max-w-[1080px] mx-auto px-6 py-10">
        <h2 class="mb-10 text-[26px] font-bold uppercase text-[#db7a2f] underline underline-offset-4">
          Card Section (Component)
        </h2>

        <div class="grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-4">
          <BaseCardComponent />
          <BaseCardComponent />
          <BaseCardComponent />
          <BaseCardComponent />
        </div>
      </div>
    </section>
  </div>
</template>