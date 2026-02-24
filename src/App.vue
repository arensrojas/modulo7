<script setup>
import { ref } from "vue";
import Padre from "./components/Padre.vue";

const mostrar = ref(true);

function toggleComponente() {
  mostrar.value = !mostrar.value;
}
</script>

<template>
  <div>
    <button @click="toggleComponente">
      Mostrar / Ocultar Padre
    </button>

    <Padre v-if="mostrar" />
  </div>
</template>
