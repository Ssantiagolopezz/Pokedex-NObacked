<template>
  <div class="wrapper">

    <nav class="menu">
      <RouterLink class="menu-item" to="/EquipoView">Equipo</RouterLink>
      <RouterLink class="menu-item" to="/PokedexList">Pokédex</RouterLink>
    </nav>

    <RouterView />
  </div>
</template>

<style scoped>
.menu {
  background: #cc0000;
  padding: 15px;
  display: flex;
  justify-content: center;
  gap: 20px;
  border-bottom: 5px solid #2a2a2a;
}

.menu-item {
  font-family: "Press Start 2P", cursive;
  color: #fff;
  padding: 10px 15px;
  background: #3b4cca;
  border-radius: 8px;
  font-size: 10px;
  text-decoration: none;
  border: 2px solid #ffde00;
  transition: 0.2s;
}

.menu-item:hover {
  background: #ffde00;
  color: #3b4cca;
}
</style>
