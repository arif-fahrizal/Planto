<script lang="ts" setup>
import BaseButton from '../atom/BaseButton.vue'
</script>
<template>
  <div class="grid gap-32 px-14">
    <h2 class="text-6xl text-center font-semibold">Our Trendy Plants</h2>
    <div
      class="grid grid-cols-2 place-items-center rounded-[151px] backdrop-blur-xl shadow-[0px_9px_18.4px_0px_rgba(0,0,0,0.25)]"
    >
      <img src="/calathea.png" alt="Calethea Flower" class="-mt-52" />
      <div class="grid gap-6 px-28">
        <h3 class="text-4xl font-semibold">For Small Decs Ai Plat</h3>
        <p class="text-xl font-semibold">
          Lorem ipsum dolor sit amet consectetur adipisicing elit. Laborum ipsum facilis id labore
          molestias impedit dignissimos quam enim sed natus.
        </p>
        <span class="text-4xl font-semibold">$50/-</span>
        <div class="flex gap-8">
          <BaseButton class="text-2xl">Expolore</BaseButton>
          <BaseButton class="w-fit"
            ><img src="/bag.png" alt="Bag Icon" class="w-8 aspect-square"
          /></BaseButton>
        </div>
      </div>
    </div>
    <div
      class="grid grid-cols-2 place-items-center rounded-[151px] backdrop-blur-xl shadow-[0px_9px_18.4px_0px_rgba(0,0,0,0.25)]"
    >
      <div class="grid gap-6 px-28">
        <h3 class="text-4xl font-semibold">For Small Decs Ai Plat</h3>
        <p class="text-xl font-semibold">
          Lorem ipsum dolor sit amet consectetur adipisicing elit. Laborum ipsum facilis id labore
          molestias impedit dignissimos quam enim sed natus.
        </p>
        <span class="text-4xl font-semibold">$50/-</span>
        <div class="flex gap-8">
          <BaseButton class="text-2xl">Expolore</BaseButton>
          <BaseButton class="w-fit"
            ><img src="/bag.png" alt="Bag Icon" class="w-8 aspect-square"
          /></BaseButton>
        </div>
      </div>
      <img src="/haworthia.png" alt="Haworthia Flower" class="-mt-52" />
    </div>
  </div>
</template>
<style lang=""></style>
