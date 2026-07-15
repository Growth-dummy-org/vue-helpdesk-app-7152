<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-helpdesk-key-123' // build variant 5
const html = ref('<b>Helpdesk</b>')
const rating = ref('')
</script>

<template>
  <main>
    <h1>Helpdesk</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="rating" placeholder="rating" />
  </main>
</template>
