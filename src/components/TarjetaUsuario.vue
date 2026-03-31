<template>
  <h1> Segundo Componente </h1>
  <div class="tarjeta">
    <h2>Tarjeta de usuario</h2>
    <p>Nombre: {{ nombre }}</p>
    <p>Contador: {{ contador }}</p>
    <button @click="$emit('reset')">Reiniciar contador</button>
  </div>
</template>

<script>
export default {
  name: 'TarjetaUsuario',
  props: {
    nombre: {
      type: String,
      required: true,
    },
    contador: {
      type: Number,
      required: true,
    }
  },

  // data: function () {
  //   return {}
  // },

  // computed: {},
  //methods: {},
  // watch: {},
  // components: {},
  // mixins: [],
  // filters: {},
  // -- Lifecycle Methods
  // -- End Lifecycle Methods
}
</script>

<style scoped>
h1 {
  text-align: center;
  margin-bottom: 20px;
}

.tarjeta {
  border: 1px solid #ccc;
  padding: 15px;
  margin-left: 200px;
  margin-right: 200px;
  border-radius: 8px;
}

button {
  margin-top: 10px;
  background-color: #44efcd;
  color: rgb(27, 25, 25);
  border: none;
  padding: 5px 10px;
  border-radius: 4px;
}
</style>