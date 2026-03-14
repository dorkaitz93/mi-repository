<script setup lang="ts">
import { Github, Linkedin, Mail, ArrowUpRight } from 'lucide-vue-next';

const currentYear = new Date().getFullYear();
</script>

<template>
  <footer class="mt-20 pb-10 border-t border-slate-800/50">
    <div class="max-w-5xl mx-auto px-6 pt-16">
      <div class="grid md:grid-cols-2 gap-12 items-center">
        
        <div>
          <h2 class="text-3xl font-black mb-4 bg-gradient-to-r from-white to-slate-500 bg-clip-text text-transparent">
            ¿Hablamos de tu próximo proyecto?
          </h2>
          <p class="text-slate-400 mb-8 max-w-md">
            Estoy buscando oportunidades mi primer empleo como desarrollador Web Full-Stack. ¡Escríbeme!
          </p>
          
          <div class="flex gap-4">
            <a href="mailto:dorkaitz11@gmail.com" 
               class="flex items-center gap-2 bg-white text-slate-950 px-6 py-3 rounded-2xl font-bold hover:bg-emerald-400 transition-all duration-300 group">
              <mail :size="18" />  
              Enviar Email
              <ArrowUpRight :size="18" class="group-hover:translate-x-0.5 group-hover:-translate-y-0.5 transition-transform" />
            </a>
          </div>
        </div>

        <div class="flex flex-col md:items-end gap-6">
          <div class="flex gap-6">
            <a href="https://github.com/dorkaitz93" target="_blank" 
               class="text-slate-400 hover:text-white transition-colors flex items-center gap-2 font-medium">
              <Github :size="20" /> GitHub
            </a>
            <a href="https://www.linkedin.com/in/dorki-dev/" target="_blank" 
               class="text-slate-400 hover:text-blue-400 transition-colors flex items-center gap-2 font-medium">
              <Linkedin :size="20" /> LinkedIn
            </a>
          </div>
          
          <div class="text-sm text-slate-500 font-mono">
            Ondarroa-Euskadi, País Vasco 
          </div>
        </div>
      </div>

      <div class="mt-16 pt-8 border-t border-slate-900 flex flex-col md:flex-row justify-between items-center gap-4">
        <p class="text-xs text-slate-500 italic">
          &copy; {{ currentYear }} - Diseñado y programado por Dorki con Vue 3.
        </p>
        <div class="flex items-center gap-2">
          <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
          <span class="text-[10px] uppercase tracking-tighter text-slate-400 font-bold">Disponible para trabajar</span>
        </div>
      </div>
    </div>
  </footer>
</template>