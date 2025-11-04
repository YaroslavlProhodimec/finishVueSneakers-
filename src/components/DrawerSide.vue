<script setup>
import DrawerHead from '/src/components/DrawerHead.vue'
import CartListItem from '/src/components/CartListItem.vue'
import InfoBlock from '/src/components/InfoBlock.vue'
import axios from 'axios'
import { computed, inject, ref } from 'vue'

const props = defineProps({
  totalPrice: Number,
  vatPrice: Number,
})

const { cart, closeDrawer } = inject('cart')
const isCreatingOrder = ref(false)
const orderId = ref(null)

const createOrder = async () => {
  try {
    isCreatingOrder.value = true
    const { data } = await axios.post('https://5ac01713d7a29def.mokky.dev/orders', {
      items: cart.value,
      totalPrice: props.totalPrice,
    })

    cart.value = []
    orderId.value = data.id
    return data
  } catch (e) {
    isCreatingOrder.value = false

    console.log(e)
  } finally {
    isCreatingOrder.value = false
  }
}
const cartIsEmpty = computed(() => cart.value.length === 0)
const disableButton = computed(() => isCreatingOrder.value || cartIsEmpty.value)


</script>
<template>
  <div class="fixed top-0 left-0 h-full w-full bg-black z-10 opacity-70"></div>
  <div class="bg-white w-96 h-full fixed right-0 top-0 z-20 p-8">
    <DrawerHead />

    <div v-if="!totalPrice || orderId" class="flex h-full items-center">

      <InfoBlock
        v-if="orderId"
        title="Заказ оформлен!"
        :description="`Ваш заказ ${orderId} скоро будет передан курьерской доставке`"
        image-url="order-success-icon.png"
      />
      <InfoBlock
        v-if="!totalPrice && !orderId"
        title="Корзина пустая"
        description="Добавьте хоть бы одну пару кроссовок, чтобы сделать заказ."
        image-url="/package-icon.png"
      />
    </div>
    <CartListItem v-if="totalPrice" />

    <div v-if="totalPrice" class="flex flex-col gap-4 mt-7">
      <div class="flex gap-3">
        <span>Итого:</span>
        <div class="flex-1 border-b border-dashed"></div>
        <b> {{ totalPrice }} руб.</b>
      </div>
      <div class="flex gap-3">
        <span>Налог 5%</span>
        <div class="flex-1 border-b border-dashed"></div>
        <b>{{ vatPrice }} руб.</b>
      </div>
      <button
        @click="createOrder"
        :disabled="disableButton"
        class="mt-4 bg-lime-500 w-full rounded-xl py-3 disabled:bg-slate-300 cursor-pointer hover:bg-lime-600 active:bg-lime-700"
      >
        Оформить заказ
      </button>
    </div>
  </div>
</template>
