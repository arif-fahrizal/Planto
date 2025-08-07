<script lang="ts" setup></script>
<template>
  <header class="fixed max-w-[2560px] w-full z-50">
    <nav class="flex items-center justify-between w-full mx-auto p-14">
      <div class="flex justify-between items-center gap-3.5">
        <img src="/plant.png" alt="Logo" class="w-12 aspect-square" />
        <h1 class="text-3xl font-extrabold">Planto.</h1>
      </div>
      <ul class="flex justify-between items-center gap-14">
        <li class="text-2xl font-medium"><router-link to="#">Home</router-link></li>
        <li class="text-2xl font-medium"><router-link to="#">Plant Type</router-link></li>
        <li class="text-2xl font-medium"><router-link to="#">More</router-link></li>
        <li class="text-2xl font-medium"><router-link to="#">Contact</router-link></li>
      </ul>
      <div class="flex justify-between items-center gap-14">
        <img src="/search.png" alt="Search Icon" class="cursor-pointer" />
        <img src="/bag.png" alt="Bag Icon" class="cursor-pointer" />
        <img src="/menu.png" alt="Menu Icon" class="cursor-pointer" />
      </div>
    </nav>
  </header>
</template>
<style lang=""></style>
