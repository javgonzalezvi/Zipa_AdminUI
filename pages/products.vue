<template>
    <div class="p-8">
        <h1 class="text-2xl font-bold mb-6">Gestión de Productos</h1>

        <!-- Formulario de registro -->
        <form @submit.prevent="agregarProducto" class="mb-8 grid grid-cols-1 md:grid-cols-4 gap-4">
            <input v-model="nuevo.nombre" type="text" placeholder="Nombre" class="border p-2 rounded" />
            <input v-model="nuevo.precio" type="number" placeholder="Precio" class="border p-2 rounded" />
            <input v-model="nuevo.categoria" type="text" placeholder="Categoría" class="border p-2 rounded" />
            <button type="submit" class="bg-green-600 text-white px-4 py-2 rounded hover:bg-green-700">
                Agregar
            </button>
        </form>

        <!-- Listado de productos -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <ProductCard v-for="p in productos" :key="p.id" :producto="p" />
        </div>
    </div>
</template>

<script setup>
import { ref } from "vue"
import ProductCard from "@/components/ProductCard.vue"

const productos = ref([
    { id: 1, nombre: "Shampoo para perros", precio: 25000, categoria: "Higiene" },
    { id: 2, nombre: "Juguete de goma", precio: 15000, categoria: "Juguetes" },
    { id: 3, nombre: "Concentrado premium", precio: 120000, categoria: "Alimentos" }
])

const nuevo = ref({ nombre: "", precio: "", categoria: "" })

function agregarProducto() {
    if (!nuevo.value.nombre || !nuevo.value.precio || !nuevo.value.categoria) return
    productos.value.push({
        id: productos.value.length + 1,
        ...nuevo.value
    })
    nuevo.value = { nombre: "", precio: "", categoria: "" }
}
</script>
