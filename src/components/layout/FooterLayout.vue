<script lang="ts" setup></script>
<template>
  <footer class="w-full h-[570px] mt-96 p-20 bg-[#222C1D]">
    <div class="grid grid-cols-3 justify-items-center gap-32">
      <div class="grid gap-11">
        <div class="flex items-end gap-3">
          <img src="/plant.png" alt="Plant Logo" class="w-24 aspect-square" />
          <h2 class="text-[58px] font-extrabold">Planto.</h2>
        </div>
        <p class="text-3xl font-light">
          Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt
          ut labore et dolore magna aliqua.
        </p>
      </div>
      <div class="">
        <h3 class="mb-12 text-3xl font-extrabold">Quick Link's</h3>
        <ul class="grid gap-6">
          <li class="text-2xl font-medium">Home</li>
          <li class="text-2xl font-medium">Type's Of Plant's</li>
          <li class="text-2xl font-medium">Contact</li>
          <li class="text-2xl font-medium">Privacy</li>
        </ul>
      </div>
      <div class="relative">
        <h3 class="mb-12 text-3xl font-extrabold">For Every Update.</h3>
        <form
          action=""
          class="flex items-center gap-5 w-[562px] p-1 rounded-lg border border-white"
        >
          <input
            type="text"
            placeholder="Enter Email"
            class="w-full p-4 border-none outline-none"
          />
          <button class="w-fit h-full p-4 text-2xl text-black font-bold rounded-lg bg-white">
            SUBSCRIBE
          </button>
        </form>
        <p class="absolute -bottom-28 text-2xl font-medium">planto &copy; all rights reserved</p>
      </div>
    </div>
  </footer>
</template>
<style lang=""></style>
