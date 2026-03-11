<script setup lang="ts">
import MyNavbar from '@/components/MyNavbar.vue';
import HeroPresentation from '@/components/HeroPresentation.vue';
import TechStack from '@/components/TechStack.vue';
import ProjectList from '@/components/ProjectList.vue';
</script>

<template>
  <div class="min-h-screen bg-slate-950 text-white">
    <MyNavbar />
    <main class="container mx-auto px-6">
      <HeroPresentation />
      <TechStack />
      <ProjectList />
    </main>
  </div>
</template>