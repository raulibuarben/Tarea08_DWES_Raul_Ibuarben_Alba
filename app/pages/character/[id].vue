<template>
  <div v-if="character">
    <NuxtLink to="/">Volver</NuxtLink>
    <h1>{{ character.name }}</h1>
    <p>Estado: {{ character.status }}</p>
    <p>Especie: {{ character.species }}</p>
    <p>Género: {{ character.gender }}</p>
    <p>Origen: {{ character.origin.name }}</p>
    <p>Ubicación: {{ character.location.name }}</p>
    <img :src="character.image" :alt="character.name" />
  </div>
</template>

<script setup>
const route = useRoute()
const { data: character } = await useFetch(`/api/character/${route.params.id}`)
</script>

