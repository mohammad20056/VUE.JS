<script setup>
import { ref, computed, watch } from 'vue'
import TodoItem from './components/TodoItem.vue'

const nieuweTaak = ref('')

// Local Storage inladen
const opgeslagenTaken = localStorage.getItem('taken')
const lijst = ref(opgeslagenTaken ? JSON.parse(opgeslagenTaken) : [])

// Aantal open taken berekenen
const openTakenCount = computed(() => lijst.value.length)

function voegToe() {
  if (nieuweTaak.value.trim() !== '') {
    lijst.value.push({
      tekst: nieuweTaak.value,
      voltooid: false
    })
    nieuweTaak.value = ''
  }
}

function verwijderTaak(index) {
  lijst.value.splice(index, 1)
}

function toggleTaak(index) {
  lijst.value[index].voltooid = !lijst.value[index].voltooid
}

// Opslaan in Local Storage bij wijzigingen
watch(lijst, (nieuweLijst) => {
  localStorage.setItem('taken', JSON.stringify(nieuweLijst))
}, { deep: true })
</script>

<template>
  <main class="max-w-sm mx-auto mt-20 p-6 bg-gray-100 rounded-lg shadow">
    <h1 class="text-xl font-bold mb-2">Simpele To-Do App</h1>

    <!-- Teller voor open taken -->
    <p class="text-sm text-gray-600 mb-4">Totaal aantal taken: {{ openTakenCount }}</p>

    <div class="flex gap-2 mb-4">
      <input v-model="nieuweTaak" placeholder="Nieuwe taak..." class="border p-2 rounded flex-1 bg-white" />
      <button @click="voegToe" class="bg-blue-500 text-white px-4 py-2 rounded">Toevoegen</button>
    </div>

    <TodoItem :taken="lijst" @verwijder="verwijderTaak" @toggle="toggleTaak" />
  </main>
</template>