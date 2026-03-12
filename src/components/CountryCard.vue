<script setup>
const props = defineProps({
  country: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <div class="card">
    <img :src="country.flags.svg" alt="Drapeau">
    <h3>{{ country.name.common }}</h3>
  </div>
</template>

<style scoped>  
    .card{
        padding: 16px;
        background-color: #f3f6fb;
        border-radius: 8px;
        box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .card img{
        width: 100%;
        height: 150px;
        object-fit: contain;
        border-radius: 4px;
    }
</style>