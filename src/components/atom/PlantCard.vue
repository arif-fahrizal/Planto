<script lang="ts" setup>
const { id, image, title, description, price } = defineProps([
  'id',
  'image',
  'title',
  'description',
  'price',
])
</script>
<template>
  <div
    :id="id"
    class="relative w-[32rem] py-10 rounded-[77px] backdrop-blur-xl shadow-[0px_9px_18.4px_0px_rgba(0,0,0,0.25)]"
  >
    <img :src="image" :alt="title" class="w-[28.75rem] aspect-square -mt-44 mx-auto object-cover" />
    <div class="grid gap-5 px-16">
      <h2 class="text-4xl">{{ title }}</h2>
      <p class="text-2xl">{{ description }}</p>
      <div class="flex justify-between">
        <span class="text-4xl">{{ price }}</span>
        <BaseButton class="w-fit p-3.5 rounded-xl border border-white">
          <img src="/bag.png" alt="Bag Icon" />
        </BaseButton>
      </div>
    </div>
  </div>
</template>
<style lang=""></style>
