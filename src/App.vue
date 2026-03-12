<script>
import CountryCard from './components/CountryCard.vue';
import SearchBar from './components/SearchBar.vue';
import RegionFilter from './components/RegionFilter.vue';



export default {
  computed:{
    filteredWorld(){
      return this.world.filter(
        (country) => country.name.common.toLowerCase().includes(this.searchData.toLowerCase())
      )
    }
  },
  components: {
    CountryCard,
    SearchBar,
    RegionFilter,
  },
  data() {
    return {
      world: [],
      searchData: '',
    }
  },
  methods: {
    async fetchCountry() {
      const response = await fetch('https://restcountries.com/v3.1/all?fields=name,flags')
      this.world = await response.json()
      this.world = data.filter(country => country.name.common !== 'France')
    },
  },
  created() {
    this.fetchCountry()
  },
}
</script>

<template>
  <h1>Explorateur de Pays du Monde</h1>

  <SearchBar @search="(value) => (searchData=value)"></SearchBar>
  <RegionFilter></RegionFilter>

  <h3>Nombre de Pays : {{ filteredWorld.length }}</h3>

  <div class="grid-container">
    <CountryCard v-for="(country, index) in filteredWorld" :key="index" :country="country" />
  </div>

</template>

<style scoped>
  .grid-container{
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 20px;
    padding: 20px;
  }
</style>