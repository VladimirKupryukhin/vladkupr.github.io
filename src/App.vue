<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
import Title from './views/Title.vue'
import CommandInput from "./components/CommandInput.vue"
import TerminalNavigation from "./components/TerminalNavigation.vue"
import Footer from "./components/Footer.vue"
</script>

<template>
  <div class="page-container div-center-squish">
    <header>
      <br/>
      <Title />
    </header>

    <main>
      <TerminalNavigation />
    </main>

    <footer>
      <Footer />
    </footer>
  </div>
</template>

<style scoped>
.page-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

main {
  flex: 1;
}

footer {
  margin-top: auto;
}
</style>