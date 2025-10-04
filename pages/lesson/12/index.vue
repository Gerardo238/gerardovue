<script setup>
import { ref } from 'vue'
import Ladoce from '../../../.nuxt/hijos/ladoce.vue';

const greeting = ref('Hello from parent')
</script>

<template>
  <Ladoce :msg="greeting" />
</template>