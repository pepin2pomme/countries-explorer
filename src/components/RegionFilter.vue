<script>
export default {
    data() {
        return {
            regions: ['Africa', 'Americas', 'Asia', 'Europe', 'Oceania'],
            selectedRegion: '',
        }
    },
    watch:{
        searchData(value){
            this.$emit('search', value)
        }
    }
}   
</script>

<template>
    <div class="dropdown">
        <button onclick="myFunction()" class="dropbtn">Dropdown</button>
        <div id="myDropdown" class="dropdown-content">
            <a href="#">Link 1</a>
            <a href="#">Link 2</a>
            <a href="#">Link 3</a>
        </div>
    </div>
</template>

<style scoped>
</style>