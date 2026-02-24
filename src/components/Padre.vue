<script setup>
import { ref, onMounted, onUpdated, onBeforeUnmount } from "vue";
import Hijo from "./Hijo.vue";

const mensajePadre = "Hola desde el componente Padre";
const respuesta = ref("");

function recibirRespuesta(mensaje) {
  respuesta.value = mensaje;
}

/* 🔹 Hooks */

onMounted(() => {
  console.log("Padre montado");
});

onUpdated(() => {
  console.log("Padre actualizado");
});

onBeforeUnmount(() => {
  console.log("Padre se va a desmontar");
});
</script>




<template>
  <div>
    <h2>Componente Padre</h2>

    <Hijo
      :mensaje="mensajePadre"
      @respuestaHijo="recibirRespuesta"
    />

    <p v-if="respuesta">
      Respuesta del Hijo: {{ respuesta }}
    </p>
  </div>
</template>
