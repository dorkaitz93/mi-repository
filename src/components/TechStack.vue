<script setup lang="ts">
import { type Component } from 'vue';
import { Server, Layout, Bot } from 'lucide-vue-next';

// interfaz categorías
interface TechCategory {
  title: string;
  icon: Component;
  description: string;
  skills: string[];
  colorClass: string;
}

const categories: TechCategory[] = [
  {
    title: 'Backend Development',
    icon: Server,
    description: 'Construcción de APIs robustas y lógica de servidor.',
    skills: ['PHP 8 (PDO/cURL)', 'Laravel', 'MySQL / SQLite', 'Arquitectura MVC'],
    colorClass: 'text-blue-400'
  },
  {
    title: 'Frontend Moderno',
    icon: Layout,
    description: 'Interfaces interactivas y reactivas con las últimas herramientas.',
    skills: ['Vue 3 (Composition API)', 'TypeScript', 'Tailwind CSS', 'Vite'],
    colorClass: 'text-emerald-400'
  },
  {
    title: 'Inteligencia Artificial',
    icon: Bot,
    description: 'Integración de IA para mejorar la experiencia de usuario.',
    skills: ['Prompt Engineering', 'Integración APIs IA', 'Automatización', 'Proyectos con LLMs'],
    colorClass: 'text-purple-400'
  }
];
</script>

<template>
  <section id="tecnologias" class="py-24">
    <div class="mb-16">
      <h2 class="text-3xl md:text-4xl font-black mb-4">
        Mi <span class="text-emerald-400">Stack</span> Técnico
      </h2>
      <p class="text-slate-400 max-w-xl text-lg">
        He enfocado mi formación en crear aplicaciones completas, desde la base de datos hasta la interfaz de usuario.
      </p>
    </div>

    <div class="grid md:grid-cols-3 gap-8">
      <div 
        v-for="categoria in categories" 
        :key="categoria.title"
        class="p-8 bg-slate-900/40 border border-slate-800 rounded-3xl hover:border-emerald-500/30 transition-all duration-500 group"
      >
        <div :class="['p-4 rounded-2xl bg-slate-800 w-fit mb-6 group-hover:scale-110 transition-transform duration-300', categoria.colorClass]">
          <component :is="categoria.icon" :size="32" />
        </div>

        <h3 class="text-xl font-bold mb-3 text-white">{{ categoria.title }}</h3>
        <p class="text-slate-500 text-sm mb-6 leading-relaxed">
          {{ categoria.description }}
        </p>

        <div class="flex flex-wrap gap-2">
          <span 
            v-for="skill in categoria.skills" 
            :key="skill"
            class="px-3 py-1 bg-slate-800/50 border border-slate-700/50 rounded-full text-xs font-medium text-slate-300 hover:text-emerald-400 hover:border-emerald-500/30 transition-colors"
          >
            {{ skill }}
          </span>
        </div>
      </div>
    </div>
  </section>
</template>