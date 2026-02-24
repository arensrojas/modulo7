<script setup>
const props = defineProps({
  mensaje: String,
});

const emit = defineEmits(["respuestaHijo"]);

function enviarRespuesta() {
  emit("respuestaHijo", "¡Hola desde el componente Hijo!");
}
</script>

<template>
  <div>
    <h3>Componente Hijo</h3>
    <p>Mensaje recibido del Padre: {{ mensaje }}</p>
    <button @click="enviarRespuesta">
      Enviar Respuesta al Padre
    </button>
  </div>
</template>
