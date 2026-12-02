<script setup>
defineProps({
  tecles: Array,
  bloquejat: Boolean,
  premudes: Array
})

const emit = defineEmits(['premuda'])
</script>

<template>
  <div class="d-flex gap-2 justify-content-center my-3">
    <button
      v-for="tecla in tecles"
      :key="tecla"
      class="btn btn-primary btn-lg"
      :disabled="bloquejat || premudes.includes(tecla)"
      @click="emit('premuda', tecla)"
    >
      {{ tecla }}
    </button>
  </div>
</template>
