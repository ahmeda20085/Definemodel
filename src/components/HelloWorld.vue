<script setup>
const message = defineModel('message');
</script>

<template>
  <div>
    <p>Kindcomponent</p>
    <label>Pas het bericht aan:</label>
    <input type="text" v-model="message" />
    <p>Huidig bericht: {{ message }}</p>
  </div>
</template>
          
