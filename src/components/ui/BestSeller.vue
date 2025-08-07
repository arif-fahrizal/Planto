<script lang="ts" setup>
import { TOP_SELLING_PLANT } from '@/utils/top-selling'
import PlantCard from '../atom/PlantCard.vue'
</script>
<template>
  <div class="">
    <h2 class="my-56 text-6xl text-center font-semibold">Out Top Selling</h2>
    <div class="flex flex-wrap justify-center gap-y-28 gap-x-10">
      <PlantCard
        v-for="plant in TOP_SELLING_PLANT"
        :key="plant.title"
        :image="plant.image"
        :title="plant.title"
        :description="plant.description"
        :price="plant.price"
      />
    </div>
  </div>
</template>
<style lang=""></style>
