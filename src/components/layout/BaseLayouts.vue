<script lang="ts" setup>
import NavbarLayout from './NavbarLayout.vue'
import FooterLayout from './FooterLayout.vue'
</script>

<template>
  <NavbarLayout />
  <slot></slot>
  <FooterLayout />
</template>
