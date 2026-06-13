<template>
  <div class="app-wrapper">
    <header>
      <nav>
        <RouterLink to="/">Home</RouterLink> |
        <RouterLink to="/menu">Menu</RouterLink> |
        <RouterLink to="/reservation">Reservations</RouterLink> |
        <RouterLink to="/about">About Us</RouterLink>
      </nav>
    </header>

    <main class="main-content">
      <RouterView />
    </main>
  </div>
</template>

<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<style>
/* Global Resets */
html, body {
  margin: 0 !important;
  padding: 0 !important;
  background-color: #e9d8be !important; 
  width: 100%;
  overflow-x: hidden; 
}

#app {
  max-width: 100% !important; 
  padding: 0 !important;
  margin: 0 !important;
  background-color: #e9d8be;
}

.app-wrapper {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.main-content {
  flex: 1;
  padding: 0;
}

/* Navigation Styling */
nav {
  padding: 25px;
  text-align: center;
  background-color: #222222; 
  border-bottom: 3px solid #8B0000; 
}

nav a {
  margin: 0 15px;
  text-decoration: none;
  color: #e9d8be; 
  font-family: 'Lora', serif; 
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 0.9rem;
  transition: color 0.3s ease;
}

nav a:hover, 
nav a.router-link-exact-active {
  color: #8B0000; 
}
</style>