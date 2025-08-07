<script lang="ts" setup>
import BaseLayouts from '@/components/layout/BaseLayouts.vue'
import HeroSection from '@/components/ui/HeroSection.vue'
import TrendySection from '@/components/ui/TrendySection.vue'
import BestSeller from '@/components/ui/BestSeller.vue'
import CustomerReview from '@/components/ui/CustomerReview.vue'
import BestO2 from '@/components/ui/BestO2.vue'
</script>

<template>
  <main class="w-full h-full mx-auto text-white bg-base bg-cover bg-center bg bg-no-repeat">
    <div class="max-w-[2560px] w-full h-full mx-auto">
      <BaseLayouts>
        <HeroSection />
        <TrendySection />
        <BestSeller />
        <CustomerReview />
        <BestO2 />
      </BaseLayouts>
    </div>
  </main>
</template>
