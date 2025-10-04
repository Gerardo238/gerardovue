<script setup>
import { ref } from 'vue'
import Latrece from '../../../.nuxt/hijos/latrece.vue';

const childMsg = ref('No child msg yet')
</script>

<template>
  <Latrece @response="(msg) => childMsg = msg" />
  <p>{{ childMsg }}</p>
</template>