<script setup>
defineProps({
  taken: Array
})
defineEmits(['verwijder'])
</script>

<template>
  <ul>
    <p v-if="taken.length === 0" class="text-gray-400 italic">Nog geen taken.</p>

    <li v-for="(taak, index) in taken" :key="index" class="flex justify-between items-center bg-white p-2 mb-2 rounded shadow">
      <!-- Controleer of het een object is of een losse tekst -->
      <span>{{ typeof taak === 'object' ? taak.tekst : taak }}</span>
      
      <button @click="$emit('verwijder', index)" class="bg-red-500 text-white px-2 py-1 rounded text-sm">
        Verwijder
      </button>
    </li>
  </ul>
</template>