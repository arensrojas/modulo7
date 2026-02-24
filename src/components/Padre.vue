<script setup>
import { ref } from "vue";
import Hijo from "./Hijo.vue";

const mensajePadre = "Hola desde el componente Padre";
const respuesta = ref("");

function recibirRespuesta(mensaje) {
  respuesta.value = mensaje;
}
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
