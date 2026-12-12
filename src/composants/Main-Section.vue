<script setup>
import { ref } from 'vue';
const valeur = ref(false);
const fallback = ref('Rien à afficher');
const message = ref('Hello from Main Section!');
const items = ref([{ titre: "Vuejs", description: "Framework", contenu: "Programmation" }, { titre: "JavaScript", description: "Langage", contenu: "Développement" }, { titre: "C++", description: "Langage", contenu: "Programmation" }]);
</script>

<template>
  <main>
    <h1>Main Section</h1>
    <p v-if="valeur">
        {{ message }}</p>
    <p v-else>
        {{ fallback }}
    </p>
   <p v-for="item in items" :key="item.titre">
        {{ item.titre }} - {{ item.description }} - {{ item.contenu }}
    </p>
  </main>
</template>

<style scoped>
  main {
    padding: 20px;
  }
</style>