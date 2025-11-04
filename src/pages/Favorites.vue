<script setup >
import { onMounted, ref } from 'vue'
import axios from 'axios'
// import CartListItem from '@/components/CartListItem.vue'
import SneakersCardList from '@/components/SneakersCardList.vue'


const favorites = ref([])
onMounted(async () => {
  try {
    const { data } = await axios.get(
      'https://5ac01713d7a29def.mokky.dev/favorites?_relations=items',
    )

    favorites.value = data.map((obj) => obj.item)
  } catch (error) {
    console.log('Error fetching favorites...', error)
  }
})
</script>

<template>
  <div>Мои избранные</div>
  <SneakersCardList :items="favorites" :isFavorites="true" />
</template>
