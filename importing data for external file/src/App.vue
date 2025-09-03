<script setup>
//importing data for external javascript file
 import data from "./data/data.js";
</script>

<template>
  <div>
    <h2>My Data List:</h2>
    <ul>
      <li v-for="item in data" :key="item.id">
        {{ item.id }} - {{ item.name }} ({{ item.email }})
      </li>
    </ul>
  </div>

</template>

<style scoped>
</style>
