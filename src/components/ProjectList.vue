<script setup lang="ts">
import { Github, ExternalLink, Sparkles } from 'lucide-vue-next';
import type { Project } from '../interfaces/Project';

const projects: Project[] = [
  {
    title: 'E-commerce Full-Stack PHP',
    description: 'Sistema de tienda online desarrollado con PHP Orientado a Objetos (POO). Incluye gestión de base de datos MySQL, panel de administración para inventario y sistema de sesiones seguro.',
    tags: ['PHP', 'MySQL', 'POO', 'MVC'],
    image: 'https://images.unsplash.com/photo-1472851294608-062f824d29cc?q=80&w=1000&auto=format&fit=crop',
    githubLink: 'https://github.com/dorkaitz93/php-tienda'
  },
  {
    title: 'Asistente Chatbot Inteligente',
    description: 'Desarrollo de un chatbot enfocado en la lógica de servidor utilizando PHP y cURL para la integración de servicios externos. Prioriza la funcionalidad y el procesamiento de datos.',
    tags: ['PHP', 'cURL', 'API REST', 'Backend'],
    isAI: true,
    image: 'https://images.unsplash.com/photo-1531746790731-6c087fecd65a?q=80&w=1000&auto=format&fit=crop',
    githubLink: 'https://github.com/dorkaitz93/daw24doca-aa-01-04'
  },
  {
    title: 'Pokédex Interactiva',
    description: 'Aplicación frontend para la gestión de datos dinámicos consumiendo la PokéAPI. Implementación de llamadas fetch asíncronas y renderizado dinámico de imágenes y contenido JSON.',
    tags: ['JavaScript', 'Fetch API', 'JSON', 'CSS'],
    image: 'https://images.unsplash.com/photo-1613771404721-1f92d799e49f?q=80&w=1000&auto=format&fit=crop',
    githubLink: 'https://github.com/dorkaitz93/pokedex-favoritos'
  },
  {
  title: 'API REST Albisteak',
  description: 'Backend profesional desarrollado con Laravel para la gestión de noticias. Implementa validación de datos mediante Form Requests, arquitectura MVC y un sistema robusto de migraciones para la base de datos.',
  tags: ['Laravel', 'PHP', 'API REST', 'MySQL'],
  image: 'https://images.unsplash.com/photo-1542831371-29b0f74f9713?auto=format&fit=crop&w=800&q=80', 
  githubLink: 'https://github.com/dorkaitz93/Api-Albisteak-Laravel'
  },
];
</script>

<template>
  <section id="proyectos" class="py-24">
    <div class="mb-16">
      <h2 class="text-3xl md:text-4xl font-black mb-4">Proyectos <span class="text-blue-500 underline decoration-emerald-500/50">Destacados</span></h2>
      <p class="text-slate-400">Una selección de mis trabajos más recientes integrando lógica de negocio e IA.</p>
    </div>

    <div class="grid md:grid-cols-2 gap-10">
      <div v-for="project in projects" :key="project.title" 
           class="group relative bg-slate-900/50 border border-slate-800 rounded-3xl overflow-hidden hover:border-blue-500/50 transition-all duration-500">
        
        <div class="aspect-video overflow-hidden">
          <img :src="project.image" :alt="project.title" 
               class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700 opacity-60 group-hover:opacity-100" />
        </div>

        <div class="p-8">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-2xl font-bold text-white">{{ project.title }}</h3>
            <Sparkles v-if="project.isAI" class="text-emerald-400 w-5 h-5" />
          </div>
          
          <p class="text-slate-400 mb-6 leading-relaxed">
            {{ project.description }}
          </p>

          <div class="flex flex-wrap gap-2 mb-8">
            <span v-for="tag in project.tags" :key="tag" 
                  class="text-[10px] font-bold uppercase tracking-wider px-3 py-1 bg-slate-800 text-slate-300 rounded-md">
              {{ tag }}
            </span>
          </div>

          <div class="flex gap-4">
            <a :href="project.githubLink" class="flex items-center gap-2 text-sm font-bold text-white hover:text-blue-400 transition-colors">
              <Github :size="18" /> Código
            </a>
            <a v-if="project.demoLink" :href="project.demoLink" class="flex items-center gap-2 text-sm font-bold text-white hover:text-emerald-400 transition-colors">
              <ExternalLink :size="18" /> Demo
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>