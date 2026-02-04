<script setup>
import {ref} from 'vue'
const name = ref('')
</script>

<template>
  <input v-model="name" placeholder="Type your name here...">
  <p v-if="name">Hello, {{name}}.</p>
</template>

