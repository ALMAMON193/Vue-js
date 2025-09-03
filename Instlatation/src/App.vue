<script setup>
    const message = 'Wel come get start master vue js3'
    const data = '30th june,2023'

    //get date today
    function getDate(){
      const date = new Date();
      return date.toDateString();
    }
</script>

<template>
  <div>
    <h1 class="">{{message}}</h1>
    <h2>Today date : {{ getDate()}}</h2>
  </div>

</template>

<style scoped>

</style>
