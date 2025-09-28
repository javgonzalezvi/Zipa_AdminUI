<template>
    <div class="p-4 border rounded-lg shadow hover:shadow-lg transition">
        <h3 class="text-lg font-semibold">{{ producto.nombre }}</h3>
        <p class="text-gray-600">Categoría: {{ producto.categoria }}</p>
        <p class="text-green-700 font-bold mt-2">${{ producto.precio }}</p>
    </div>
</template>

<script setup>
defineProps({
    producto: {
        type: Object,
        required: true
    }
})
</script>