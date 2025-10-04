<script setup>
import { ref } from 'vue'

const awesome = ref(true)

function toggle() {
  awesome.value = !awesome.value
}
</script>

<template>
  <button @click="toggle">Toggle</button>
  <h1 v-if="awesome">RODRI BALON DE ORO!</h1>
  <h1 v-else>Oh no ahi viene el balon de playa vini jr 😢</h1>
</template>