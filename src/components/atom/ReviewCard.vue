<script lang="ts" setup>
const { image, name, review, stars } = defineProps(['image', 'name', 'review', 'stars'])
</script>
<template>
  <div
    class="grid justify-self-start gap-5 w-[25.5rem] py-11 px-8 rounded-[45px] backdrop-blur-xl shadow-[0px_9px_18.4px_0px_rgba(0,0,0,0.25)]"
  >
    <div class="flex items-center gap-7">
      <img :src="image" alt="" class="w-16 aspect-square rounded-full object-cover" />
      <div class="">
        <h2>{{ name }}</h2>
        <span>{{ stars }}</span>
      </div>
    </div>
    <p>{{ review }}</p>
  </div>
</template>
<style lang=""></style>
