<script setup>
import { computed } from 'vue'
import { useGameStore } from '@/stores/game'

const store = useGameStore()

const classificacioOrdenada = computed(() => {
  return [...store.classificacio].sort((a, b) => a.errorTotal - b.errorTotal)
})
</script>

<template>
  <div class="my-4">
    <h2>HISTORIAL DE PARTIDES</h2>

    <p v-if="store.partides.length === 0">
      Encara no has jugat cap partida.
    </p>

    <div v-else>
      <table class="table table-bordered">
        <thead>
          <tr>
            <th>Partida</th>
            <th>Jugador</th>
            <th>Error total</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="(partida, index) in store.partides" :key="partida.id">
            <td>{{ store.partides.length - index }}</td>
            <td>{{ partida.nom }}</td>
            <td>{{ partida.errorTotal }} s</td>
          </tr>
        </tbody>
      </table>

      <button class="btn btn-danger" @click="store.esborrarPartides">
        Esborrar historial
      </button>
    </div>

    <hr>

    <h2>CLASSIFICACIÓ GLOBAL</h2>

    <p v-if="store.classificacio.length === 0">
      Encara no hi ha resultats. Sigues el primer a jugar!
    </p>

    <table v-else class="table table-bordered">
      <thead>
        <tr>
          <th>Posició</th>
          <th>Jugador</th>
          <th>Error total</th>
        </tr>
      </thead>

      <tbody>
        <tr
          v-for="(resultat, index) in classificacioOrdenada"
          :key="index"
          :class="{ 'table-success': index === 0 }"
        >
          <td>{{ index + 1 }}</td>
          <td>{{ resultat.nom }}</td>
          <td>{{ resultat.errorTotal }} s</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
