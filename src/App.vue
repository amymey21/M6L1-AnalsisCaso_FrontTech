<template>
  <div>
    <h1> Análisis de caso - Frontech</h1>
    <!-- Componente Usuario -->
    <Usuario :nombre="nombre" :contador="contador" @sumar="contador++" @update:nombre="nombre = $event" />
    <!-- Componente Tarjeta -->
    <TarjetaUsuario :nombre="nombre" :contador="contador" @reset="contador = 0" />
  </div>
</template>

<script>
import Usuario from './components/Usuario.vue'
import TarjetaUsuario from './components/TarjetaUsuario.vue'

export default {
  name: 'App',
  // props: {},
  data: function () {
    return {
      nombre: '', //Podría ir un string vacío o un valor por defecto.
      contador: 0
    }
  },
  // computed: {},
  methods: {
    incrementar() {
      this.contador++;
    }
  },
  // watch: {},
  components: {
    Usuario,
    TarjetaUsuario
  },
  // mixins: [],
  // filters: {},
  // -- Lifecycle Methods
  // -- End Lifecycle Methods
}
</script>

<style scoped>
div {
  text-align: center;
}

h1 {
  text-align: center;
  margin-bottom: 20px;
}
</style>