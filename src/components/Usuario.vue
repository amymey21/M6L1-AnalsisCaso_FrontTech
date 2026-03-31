<template>
  <!-- View -->
  <h1 class=""> Primer componente </h1>
  <div>
    <h2>Usuario: {{ nombre }}</h2>
    <input v-model="localNombre" @input="$emit('update:nombre', localNombre)" placeholder="Editar nombre" />
    <!--Se usa localNombre para no modificar el nombre directamente, sino emitir un evento para actualizarlo en el padre.-->
    <p>Contador: {{ contador }}</p>
    <button @click="incrementar">Sumar</button>
  </div>
</template>

<script>
export default {
  name: 'Usuario',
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
  data: function () { // MODEL (Copia local del nombre para editar con v-model)
    return {
      localNombre: this.nombre
    }
  },

  // computed: {},
  methods: { //ViewModel
    incrementar() {
      this.$emit('sumar')
    }
  },

  watch: {
    nombre(newVal) {
      this.localNombre = newVal;
    }
  },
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
</style>