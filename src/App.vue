<script setup>
import { ref } from 'vue'
const contador = ref(5)
function incrementar(numeroInc) {
  contador.value += numeroInc
  if (contador.value >= 10) {
    contador.value = 10
  }
}

function decrementar(numeroInc) {
  contador.value -= numeroInc
  if (contador.value <= 0) {
    contador.value = 0
  }
}
</script>

<template>
  <main>
    <h3>Contador: {{ contador }}</h3>
    <label>Valor a incrementar/decrementar: </label>
    <input type="number" v-model="numeroInc" max="10" min="1" />
    <div>
      <button @click="incrementar(Number(numeroInc))" :disabled="contador >= 10">Incrementar</button>
      <button @click="decrementar(Number(numeroInc))" :disabled="contador <= 0">Decrementar</button>
    </div>
    <div class="aviso" v-if="contador >= 10">
      <p>Contador está no máximo!</p>
    </div>
    <div class="aviso" v-if="contador <= 0">
      <p>Contador está no mínimo!</p>
    </div>
  </main>
</template>

<style scoped>
header {
  line-height: 1.5;
}

div.aviso {
  background-color: red;
  text-align: center;
  margin: 0 auto;
}

input {
  width: 50px;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}
</style>