<script setup>
import { ref } from 'vue';
import ChildComponent from './components/HelloWorld.vue';

const message = ref('Welkom in Vue 3!');
</script>

<template>
  <div>
    <p>Oudercomponent</p>
    <p>Bericht in ouder: {{ message }}</p>

    <ChildComponent v-model:message="message" />
  </div>
</template>