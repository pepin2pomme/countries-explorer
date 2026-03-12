<script>
export default {
    data() {
        return {
            regions: ['Africa', 'Americas', 'Asia', 'Europe', 'Oceania'],
            selectedRegion: '',
            isOpen: false // Gère l'affichage du menu
        }
    },
    methods: {
        selectRegion(region) {
            this.selectedRegion = region;
            this.isOpen = false; // Ferme le menu après sélection
            this.$emit('filter', region); // Informe le parent du changement
        }
    }
}   
</script>

<template>
    <div class="dropdown">
        <button @click="isOpen = !isOpen" class="dropbtn">
            {{ selectedRegion || 'Filter by Region' }}
        </button>

        <div v-if="isOpen" class="dropdown-content">
            <a v-for="region in regions" :key="region" href="#" @click.prevent="selectRegion(region)">
                {{ region }}
            </a>
        </div>
    </div>
</template>

<style scoped>
.dropdown {
    position: relative;
    display: inline-block;
}

.dropbtn {
    background-color: #fff;
    padding: 12px 20px;
    border: none;
    cursor: pointer;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    border-radius: 5px;
}

.dropdown-content {
    position: absolute;
    background-color: #fff;
    min-width: 160px;
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
    z-index: 1;
    margin-top: 5px;
    border-radius: 5px;
}

.dropdown-content a {
    color: black;
    padding: 12px 16px;
    text-decoration: none;
    display: block;
}

.dropdown-content a:hover {
    background-color: #f1f1f1;
}
</style>