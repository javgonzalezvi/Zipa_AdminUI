<template>
  <div>
    <!-- Aquí puedes poner cosas globales como un header o un footer -->
    <header class="bg-blue-600 text-white p-4">
      <nav class="flex gap-4">
        <NuxtLink to="/" class="hover:underline">Inicio</NuxtLink>
        <NuxtLink to="/productos" class="hover:underline">Productos</NuxtLink>
      </nav>
    </header>

    <!-- Renderiza la página actual -->
    <NuxtPage />

    <footer class="bg-gray-100 text-center p-4 mt-8">
      <p class="text-sm text-gray-600">Veterinaria © 2025</p>
    </footer>
  </div>
</template>
