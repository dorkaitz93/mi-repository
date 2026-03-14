<script setup lang="ts">
import { ref } from 'vue';
import { Menu, X, Github } from 'lucide-vue-next';

const isMenuOpen = ref(false);

const navLinks = [
  { name: 'Inicio', href: '#inicio' },
  { name: 'Tecnologías', href: '#tecnologias' },
  { name: 'Proyectos', href: '#proyectos' },
];
</script>

<template>
  <nav class="fixed top-4 left-0 right-0 z-50 px-4">
    <div class="max-w-5xl mx-auto bg-slate-900/80 backdrop-blur-md border border-slate-800 rounded-2xl px-6 py-3 flex items-center justify-between shadow-2xl">
      
      <div class="text-xl font-black bg-gradient-to-r from-blue-400 to-emerald-400 bg-clip-text text-transparent">
        Dorkaitz
      </div>

      <div class="hidden md:flex items-center gap-8">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" 
           class="text-sm font-medium text-slate-400 hover:text-emerald-400 transition-colors">
          {{ link.name }}
        </a>
      </div>

      <div class="hidden md:flex items-center gap-4">
        <a href="https://github.com/dorkaitz93" target="_blank" class="p-2 hover:bg-slate-800 rounded-lg transition-colors text-slate-400 hover:text-white">
          <Github :size="20" />
        </a>
        <a href="/dorkaitz_CV.pdf" 
            target="_blank" 
            class="bg-emerald-500 hover:bg-emerald-600 text-slate-950 px-4 py-2 rounded-xl text-sm font-bold transition-all">
            CV
        </a>
      </div>

      <button class="md:hidden p-2 text-slate-400" @click="isMenuOpen = !isMenuOpen">
        <component :is="isMenuOpen ? X : Menu" />
      </button>
    </div>

    <div v-if="isMenuOpen" class="md:hidden mt-2 bg-slate-900 border border-slate-800 rounded-2xl p-4 flex flex-col gap-4 animate-in fade-in zoom-in duration-300">
      <a v-for="link in navLinks" :key="link.name" :href="link.href" 
         @click="isMenuOpen = false"
         class="text-lg font-medium text-slate-300 p-2">
        {{ link.name }}
      </a>
    </div>
  </nav>
</template>