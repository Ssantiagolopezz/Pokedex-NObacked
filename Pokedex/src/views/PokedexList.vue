<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import { PokemonPinia } from '@/stores/counter.js'


const listadoPokemon = ref([])
const piniaStore = PokemonPinia()

function Elegir(pokemon) {
  piniaStore.elegirPokemon(pokemon)

}


async function Mostrar() {
  try {
    const respuesta = await axios.get('https://pokeapi.co/api/v2/pokemon?limit=151')
    listadoPokemon.value = respuesta.data.results.map((pokemon, index) => ({
      id: index + 1,
      name: pokemon.name,
      image: `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/${index + 1}.png`
    }))
  } catch (error) {
    console.error('Error al cargar Pokémon:', error)
  }
}


onMounted(Mostrar)
</script>

<template>
  <div class="pokedex-container">
    <h1 class="titulo">Pokédex</h1>
    <div class="pokemon-list">
      <div
        class="pokemon-card"
        v-for="i in listadoPokemon" :key="i.id"
      >
        <h2 class="pokemon-name">{{i.id}} {{ i.name }}</h2>
        <img 
          :src="i.image"
          :alt="i.name"
          class="pokemon-image"
        />
        <input type="button" value="Añadir" @click="Elegir(i)" class="btn-añadir"/>
      </div>
    </div>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');

.pokedex-container {
  background-image: url('https://wallpapers.com/images/hd/pokemon-background-5qxzfvs1cazmoi2a.jpg');
  background-size: cover;
  min-height: 100vh;
  padding: 30px;
  text-align: center;
  color: #fff;
}

.titulo {
  font-family: 'Press Start 2P', cursive;
  color: #ffde00;
  text-shadow: 3px 3px 0px #3b4cca;
  font-size: 34px;
  margin-bottom: 30px;
}

.pokemon-list {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 25px;
}

.pokemon-card {
  background: linear-gradient(140deg, #ff0000, #cc0000);
  border: 4px solid #2a2a2a;
  border-radius: 18px;
  width: 170px;
  padding: 15px;
  text-align: center;
  box-shadow: 0 6px 10px rgba(0, 0, 0, 0.4);
  transition: 0.25s;
}

.pokemon-card:hover {
  transform: scale(1.08);
  box-shadow: 0 8px 14px rgba(0, 0, 0, 0.6);
}

.pokemon-name {
  color: #ffde00;
  text-shadow: 2px 2px #2a2a2a;
  font-family: 'Press Start 2P', cursive;
  font-size: 11px;
  margin-bottom: 10px;
}

.pokemon-image {
  width: 120px;
  height: 120px;
  filter: drop-shadow(0px 0px 4px #000);
}

.btn-añadir {
  background: #ffcb05;
  border: 3px solid #3b4cca;
  padding: 6px 14px;
  font-family: 'Press Start 2P';
  border-radius: 8px;
  font-size: 9px;
  transition: 0.2s;
}

.btn-añadir:hover {
  background: #3b4cca;
  color: white;
}
</style>
