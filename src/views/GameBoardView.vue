<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { useGameStore } from '@/stores/game'
import { socket } from '@/services/socket'
import KeyPad from '@/components/KeyPad.vue'
import ResultsTable from '@/components/ResultsTable.vue'
import ScoreBoard from '@/components/ScoreBoard.vue'

const store = useGameStore()

const nom = ref('')
const tecles = ['A', 'S', 'D', 'F']
const tempsObjectiu = { A: 2, S: 4, D: 5, F: 7 }

const jugant = ref(false)
const resultats = ref([])
let tempsInici = 0

function entrar() {
  if (nom.value.trim() === '') {
    return
  }

  store.guardarNom(nom.value.trim())
}

function iniciarPartida() {
  resultats.value = []
  tempsInici = performance.now()
  jugant.value = true
}

function rebreTecla(tecla) {
  if (!jugant.value) {
    return
  }

  const jaPremuda = resultats.value.some(resultat => resultat.tecla === tecla)

  if (jaPremuda) {
    return
  }

  const tempsReal = (performance.now() - tempsInici) / 1000
  const objectiu = tempsObjectiu[tecla]
  const error = Math.abs(tempsReal - objectiu)

  resultats.value.push({
    tecla: tecla,
    objectiu: objectiu,
    tempsReal: Number(tempsReal.toFixed(2)),
    error: Number(error.toFixed(2))
  })

  if (resultats.value.length === tecles.length) {
    jugant.value = false

    let errorTotal = 0

    for (let index = 0; index < resultats.value.length; index++) {
      errorTotal = errorTotal + resultats.value[index].error
    }

    const errorFinal = Number(errorTotal.toFixed(2))

    store.guardarPartida(errorFinal)

    socket.emit('resultat', {
      nom: store.nomJugador,
      errorTotal: errorFinal
    })
  }
}

function connectat() {
  console.log('Connectat al servidor!', socket.id)
}

function rebreClassificacio(dades) {
  console.log('Classificació rebuda:', dades)
  store.actualitzarClassificacio(dades)
}

onMounted(() => {
  socket.on('connect', connectat)
  socket.on('classificacio', rebreClassificacio)
  socket.connect()
})

onUnmounted(() => {
  socket.off('connect', connectat)
  socket.off('classificacio', rebreClassificacio)
  socket.disconnect()
})
</script>

<template>
  <main class="container py-4">
    <h1 class="text-center">TIME ATTACK</h1>

    <ScoreBoard />

    <div v-if="!store.nomJugador" class="my-4">
      <h2>Benvingut a TIME ATTACK!</h2>

      <input
        v-model="nom"
        class="form-control my-2"
        placeholder="Introdueix el teu nom"
      >

      <button class="btn btn-primary" @click="entrar">
        Entrar al joc
      </button>
    </div>

    <div v-else class="my-4">
      <h2>Hola, {{ store.nomJugador }}!</h2>

      <button
        v-if="!jugant"
        class="btn btn-success"
        @click="iniciarPartida"
      >
        {{ resultats.length === tecles.length ? 'Tornar a jugar' : 'Iniciar partida' }}
      </button>

      <div v-if="jugant">
        <p>Prem les tecles A, S, D i F una vegada cadascuna.</p>

        <KeyPad
          :tecles="tecles"
          :bloquejat="!jugant"
          :premudes="resultats.map(resultat => resultat.tecla)"
          @premuda="rebreTecla"
        />
      </div>

      <ResultsTable
        v-if="!jugant && resultats.length === tecles.length"
        :resultats="resultats"
      />
    </div>
  </main>
</template>
