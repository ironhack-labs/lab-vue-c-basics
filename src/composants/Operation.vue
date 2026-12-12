<script setup>
import { ref } from 'vue';
const resultat = ref(1+2);
</script>
<template>
  <div>
    <h2>Operation Component</h2>
    <p>This is the Operation component.</p>
    <p>The result is: {{ resultat }}</p>
  </div> 
</template>
<style scoped>
  div {
    border: 1px solid #ccc;
    padding: 10px;
    margin: 10px;
  } 
</style>    
