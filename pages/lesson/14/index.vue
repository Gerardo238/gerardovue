<script setup>
import { ref } from 'vue'
import Lacatorce from '../../../.nuxt/hijos/lacatorce.vue';

const msg = ref('from parent')
</script>

<template>
  <Lacatorce>Message: {{ msg }}</Lacatorce>
</template>