<script>
export default {
    data() {
        return {
            world: [],
            searchData: '',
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
  <input type="text" v-model="searchData" placeholder="Rechercher un pays">
</template>