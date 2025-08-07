<script lang="ts" setup>
import BaseButton from '../atom/BaseButton.vue'
</script>
<template>
  <section class="grid grid-cols-2 justify-items-center w-full h-full pt-72 p-14">
    <div class="">
      <h1 class="text-[7.4rem] font-semibold">Breath Natureal</h1>
      <p class="mb-5 text-2xl font-medium">
        Lorem ipsum, dolor sit amet consectetur adipisicing elit. Harum aliquam incidunt quo quia
        porro, illum impedit neque ratione vitae qui amet, unde facere nisi possimus voluptatem
        nobis minima, consectetur ea?
      </p>
      <div class="flex items-center gap-9">
        <BaseButton>Explore</BaseButton>
        <div class="flex justify-center items-center gap-4">
          <img src="/play.svg" alt="play icon" class="p-3.5 rounded-full border border-white" />
          <span>Live Demo...</span>
        </div>
      </div>
    </div>
    <div
      class="relative w-[32rem] py-10 rounded-[77px] backdrop-blur-xl shadow-[0px_9px_18.4px_0px_rgba(0,0,0,0.25)]"
    >
      <img src="/dieffenbachia.png" alt="Calethea Flower" class="-mt-44 mx-auto object-cover" />
      <div class="grid gap-5 px-16">
        <p class="text-2xl">Trendy House Plant</p>
        <h2 class="text-4xl">Dieffenbachia Plant</h2>
        <BaseButton class="w-fit py-3.5 px-14 rounded-xl border border-white">Buy Now</BaseButton>
        <div class="flex justify-center items-center gap-3 mt-4">
          <span class="inline-block w-5 h-1.5 rounded-full bg-white" />
          <span class="inline-block w-1.5 aspect-square rounded-full bg-white" />
          <span class="inline-block w-1.5 aspect-square rounded-full bg-white" />
        </div>
      </div>
    </div>
    <div
      class="grid justify-self-start gap-5 w-[25.5rem] py-11 px-8 rounded-[45px] backdrop-blur-xl shadow-[0px_9px_18.4px_0px_rgba(0,0,0,0.25)]"
    >
      <div class="flex items-center gap-7">
        <img src="/profile-1.jpg" alt="" class="w-16 aspect-square rounded-full object-cover" />
        <div class="">
          <h2>Alena Patel</h2>
          <span>⭐⭐⭐⭐⭐</span>
        </div>
      </div>
      <p>
        Lorem ipsum dolor sit amet consectetur adipisicing elit. Fuga distinctio mollitia minima
        harum?
      </p>
    </div>
  </section>
</template>
<style></style>
