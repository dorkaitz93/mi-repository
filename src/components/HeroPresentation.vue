<script setup lang="ts">
const name: string = 'Dorkaitz'
const specialty: string = 'Desarrollador Full-stack'
</script>

<template>
  <section id="inicio" class="flex flex-col items-center justify-center py-16 text-center">
    <div class="relative mb-8 p-10">
      <div class="absolute inset-0 bg-emerald-500/20 blur-3xl rounded-full"></div>

      <div
        class="relative p-1 bg-gradient-to-b from-blue-500 to-emerald-400 rounded-full shadow-2xl"
      >
        <img
          src="../assets/dorki2.png"
          alt="Foto de Dorki"
          class="w-32 h-32 md:w-40 md:h-40 object-cover rounded-full border-4 border-slate-950"
        />
      </div>
    </div>

    <span
      class="px-4 py-1.5 rounded-full text-xs font-bold uppercase tracking-widest bg-emerald-500/10 text-emerald-400 border border-emerald-500/20 mb-6"
    >
      Disponible para Trabajar
    </span>

    <h1 class="text-5xl md:text-7xl font-black mb-6">
      Hola, soy
      <span
        class="bg-gradient-to-r from-blue-500 via-purple-500 to-emerald-400 bg-clip-text text-transparent"
      >
        {{ name }}
      </span>
    </h1>

    <p class="text-lg md:text-xl text-slate-400 max-w-2xl font-light leading-relaxed px-4">
      Soy {{ specialty }} en el País Vasco. Me apasiona combinar la potencia de
      <span class="text-white font-medium italic">PHP</span> con la elegancia de
      <span class="text-white font-medium italic">Vue 3</span>.
    </p>

    <div class="mt-10 flex flex-wrap justify-center gap-4">
      <a
        href="#proyectos"
        class="px-8 py-3 bg-white text-slate-950 font-bold rounded-xl hover:bg-emerald-400 transition-all transform hover:-translate-y-1 text-center"
      >
        Ver Proyectos
      </a>
      <a
        href="mailto:dorkaitz11@gmail.com"
        class="px-8 py-3 bg-slate-900 text-white font-bold rounded-xl border border-slate-800 hover:border-slate-600 transition-all text-center"
      >
        Contactar
      </a>
    </div>
  </section>
</template>
