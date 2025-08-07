<script lang="ts" setup>
import { CUSTOMER_REVIEW } from '@/utils/customer-review'
import ReviewCard from '../atom/ReviewCard.vue'
</script>
<template>
  <h2 class="my-56 text-6xl text-center font-semibold">Customer Review</h2>
  <div class="flex justify-center items-center gap-8">
    <ReviewCard
      v-for="customer in CUSTOMER_REVIEW"
      :key="customer.name"
      :image="customer.image"
      :name="customer.name"
      :review="customer.review"
      :stars="customer.star"
      class=""
    />
  </div>
</template>
<style lang=""></style>
