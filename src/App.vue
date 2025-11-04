<script setup>
import AppHeader from '@/components/AppHeader.vue'
import { computed, provide, ref, watch } from 'vue'
import axios from 'axios'
import DrawerSide from '@/components/DrawerSide.vue'
// import DrawerSide from '@/components/DrawerSide.vue'
const cart = ref([])

const addToCart = (item) => {
  cart.value.push(item)
  item.isAdded = true
}


const removeFromCart = (item) => {
  cart.value.splice(cart.value.indexOf(item), 1)
  item.isAdded = false
}


const drawerOpen = ref(false)
const closeDrawer = () => {
  drawerOpen.value = false
}
const openDrawer = () => {
  drawerOpen.value = true
}

watch(
  cart,
  () => {
    localStorage.setItem('cart', JSON.stringify(cart.value))
  },
  { deep: true },
)

provide('cart', {
  cart,
  removeFromCart,
  closeDrawer,
  openDrawer,
  addToCart
})

const totalPrice = computed(() => cart.value.reduce((acc, item) => acc + item.price, 0))
const vatPrice = computed(() => Math.round((totalPrice.value * 5) / 100))
</script>

<template>
  <div class="w-4/5 m-auto h-screen rounded-xl shadow-xl mt-14">
    <AppHeader :total-price="totalPrice" @open-drawer="openDrawer" />
    <DrawerSide
      v-if="drawerOpen"
      :total-price="totalPrice"
      :vat-price="vatPrice"
    />
    <div class="p-10">
      <router-view/>
    </div>
  </div>
</template>

<style scoped></style>
