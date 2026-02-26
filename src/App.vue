<script setup>
import { ref } from "vue"

const fruits = ref([
  "Apple",
  "Banana",
  "Orange",
  "Mango"
])
</script>

<template>
  <h1>Fruit List 🍎</h1>

  <ul>
    <li v-for="(fruit, index) in fruits" :key="index">
      {{ fruit }}
    </li>
  </ul>
</template>