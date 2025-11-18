<script setup>
import { PokemonPinia } from '@/stores/counter.js'
import axios from 'axios' 

const piniaStore = PokemonPinia()

import { ref, onMounted } from 'vue'
var equipo = ref('')

var listadoPokemon = ref([])

async function guardar() {
  const MiEquipo = {
    nombre : equipo.value,
    pokemones: piniaStore.seleccionado.map(p=>p.name)

  }
  try {
    const respuesta = await axios.post('http:localhost:3000/api/guardar', MiEquipo)
    if(respuesta.data.succes){
      listadoPokemon.value.push(MiEquipo)
      console.log("Agregado correctamente")
    }else{
      console.log("Error de la api")
    }
  } catch (error) {
    console.error('Error al cargar Pokémon:', error)
  }
}

async function MostrarEquipo() {
  try {
    const respuesta = await axios.get('http://localhost:3000/api/listado')
    listadoPokemon.value = respuesta.data
  } catch (error) {
    console.error('Error al cargar Pokémon:', error)
  }
}

onMounted(MostrarEquipo)
</script>

<template>
  <div class="seleccionados-container">
    <h1 class="titulo">Pokémon Seleccionados</h1>

    <div v-if="piniaStore.seleccionado.length > 0" class="pokemon-list">
      <div
        class="pokemon-card"
        v-for="pokemon in piniaStore.seleccionado"
        :key="pokemon.id"
      >
        <h2 class="pokemon-name">{{ pokemon.id }} {{ pokemon.name }}</h2>
        <img
          :src="pokemon.image"
          :alt="pokemon.name"
          class="pokemon-image"
        />
      </div>
    </div>

    <div v-else class="vacio">
      <p>No has seleccionado ningún Pokémon todavía.</p>
    </div>
  </div>

  <form action="" @submit="guardar()">
    <label for="">Nombre del equipo</label>
    <input type="text" v-model="equipo"/>
    <input type="submit" value="Guardar equipo" />
  </form>

  <div>
    
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');

.seleccionados-container {
  background-image: url('https://wallpapers.com/images/hd/pokemon-stadium-background-w0xs26ym21.jpg');
  background-size: cover;
  padding: 40px;
  min-height: 100vh;
  color: white;
  text-align: center;
}

.titulo {
  font-family: 'Press Start 2P', cursive;
  font-size: 30px;
  color: #ffde00;
  text-shadow: 3px 3px #3b4cca;
  margin-bottom: 25px;
}

.pokemon-list {
  display: flex;
  gap: 25px;
  justify-content: center;
  flex-wrap: wrap;
}

.pokemon-card {
  background: linear-gradient(140deg, #3b4cca, #2a75bb);
  border: 4px solid #ffde00;
  border-radius: 15px;
  padding: 18px;
  width: 170px;
  box-shadow: 0 5px 10px rgba(0,0,0,0.4);
  transition: 0.25s;
}

.pokemon-card:hover {
  transform: scale(1.08);
}

.pokemon-name {
  color: #ffde00;
  text-shadow: 2px 2px #2a2a2a;
  font-family: 'Press Start 2P';
  font-size: 10px;
}

.pokemon-image {
  width: 110px;
  height: 110px;
}

form {
  margin: 40px auto;
  padding: 20px;
  width: 300px;
  background: rgba(0,0,0,0.4);
  border: 3px solid #ffde00;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

input[type="text"] {
  padding: 10px;
  font-family: 'Press Start 2P';
  border-radius: 8px;
  border: 2px solid #3b4cca;
}

input[type="submit"] {
  padding: 12px;
  background: #ff0000;
  color: white;
  border-radius: 10px;
  font-family: "Press Start 2P";
  border: 3px solid #000;
  transition: 0.2s;
}

input[type="submit"]:hover {
  background: #ffde00;
  color: #000;
}

.vacio {
  font-family: 'Press Start 2P';
  font-size: 12px;
  color: #ffcb05;
  text-shadow: 2px 2px #3b4cca;
}
</style>
