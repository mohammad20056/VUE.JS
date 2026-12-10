<script setup>
defineProps(['taken'])
const emit = defineEmits(['verwijder', 'toggle'])
</script>

<template>
  <p v-if="taken.length === 0" class="text-gray-400 italic">Nog geen taken.</p>

  <ul v-else>
    <li 
      v-for="(taak, index) in taken" 
      :key="index" 
      class="flex justify-between items-center bg-white p-2 mb-2 rounded shadow"
    >
      <div class="flex items-center gap-2">
        <input 
          type="checkbox" 
          :checked="taak.voltooid" 
          @change="emit('toggle', index)"
        />
        <span :class="{ 'line-through text-gray-400': taak.voltooid }">
          {{ taak.tekst }}
        </span>
      </div>

      <button 
        @click="emit('verwijder', index)" 
        class="bg-red-500 text-white px-2 py-1 rounded text-sm"
      >
        Verwijder
      </button>
    </li>
  </ul>
</template>