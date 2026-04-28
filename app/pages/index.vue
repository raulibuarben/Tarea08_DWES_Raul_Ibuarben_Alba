<template>
  <div>
    <h1>Rick and Morty - Lista</h1>
    <!-- Mostramos la lista de personajes con id , nombre y estado-->
     
    <ul v-if="characters">
      <li v-for="c in characters" :key="c.id">
        <NuxtLink :to="`/character/${c.id}`">
            {{ c.id }} -
            {{ c.name }} - Estado:
            {{ c.status }}
        </NuxtLink>
      </li>
    </ul>
    <p v-else>Cargando datos...</p>
  </div>
</template>

<script setup>
const { data: characters } = await useFetch('/api/characters')
</script>