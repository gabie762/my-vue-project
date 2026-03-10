<script setup lang="ts">
  import {ref} from 'vue'
  const name = ref('Gabie')
</script>
<template>
  <main>
    <h1>Hello {{ name }}!</h1>
    <p>Welcome to your Vue.js application!</p>  
  </main>
</template>
<style scoped>
  main h1{
    display: block;
  }

  main a {
    color: #42b983;
  }
</style>