<script setup>
defineProps({
  resultats: Array
})
</script>

<template>
  <div>
    <h3>RESULTATS DE LA PARTIDA</h3>

    <table class="table table-bordered">
      <thead>
        <tr>
          <th>Tecla</th>
          <th>Objectiu</th>
          <th>Temps real</th>
          <th>Error</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="(resultat, index) in resultats" :key="index">
          <td>{{ resultat.tecla }}</td>
          <td>{{ resultat.objectiu }} s</td>
          <td>{{ resultat.tempsReal }} s</td>
          <td>{{ resultat.error }} s</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
