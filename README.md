# Componentes - Práctica Vue 3 + Vite

Este proyecto demuestra la comunicación entre componentes usando **Props**, **Eventos personalizados ($emit)** y **Hooks del ciclo de vida** en Vue 3 con `<script setup>`.

---

## 1️⃣ Paso de datos con Props

Las **props** permiten enviar datos desde el componente **Padre** hacia el componente **Hijo**.

### En el Padre:

```vue
<HijoComponente :mensaje="mensajePadre" />
```

* `mensaje` → nombre de la prop en el hijo.
* `mensajePadre` → variable del padre.
* `:` → indica binding dinámico.

### En el Hijo:

```js
defineProps({
  mensaje: String
})
```

Las props son **solo lectura** en el componente hijo.

---

## 2️⃣ Emisión de eventos con $emit

Para enviar información del **Hijo al Padre**, se utilizan eventos personalizados.

### En el Hijo:

```js
const emit = defineEmits(['respuestaHijo'])

function enviarRespuesta() {
  emit('respuestaHijo', 'Mensaje desde el hijo')
}
```

* `defineEmits` declara los eventos que el componente puede emitir.
* `emit('nombreEvento', dato)` envía información al padre.

### En el Padre:

```vue
<HijoComponente @respuestaHijo="recibirRespuesta" />
```

* `@respuestaHijo` escucha el evento.
* `recibirRespuesta` es la función que recibe el dato enviado.

---

## 3️⃣ Hooks del ciclo de vida utilizados

Se utilizaron los siguientes hooks en el componente Padre:

### 🔹 onMounted

Se ejecuta cuando el componente ya fue montado en el DOM.

Uso típico:

* Llamadas a APIs
* Inicialización de datos

---

### 🔹 onUpdated

Se ejecuta cada vez que cambia el estado reactivo y el componente se vuelve a renderizar.

Ejemplo:

* Cuando cambia una variable `ref`.

---

### 🔹 onBeforeUnmount

Se ejecuta justo antes de que el componente sea eliminado del DOM.

Uso típico:

* Limpiar timers
* Cancelar suscripciones
* Liberar recursos

---

## 📌 Resumen

* **Props** → Comunicación Padre ➝ Hijo.
* **$emit** → Comunicación Hijo ➝ Padre.
* **Hooks** → Permiten reaccionar a distintas etapas del ciclo de vida del componente.

Este proyecto demuestra la comunicación bidireccional básica entre componentes en Vue 3.
