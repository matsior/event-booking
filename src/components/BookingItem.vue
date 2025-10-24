<script setup>
import SectionCard from '@/components/SectionCard.vue'
import RoundButton from '@/components/RoundButton.vue'
defineProps({
  eventTitle: String
})
</script>

<template>
  <SectionCard>
    <div class="flex justify-between">
      <div>{{ eventTitle }}</div>
      <RoundButton variant="danger">Cancel</RoundButton>
    </div>
  </SectionCard>
</template>
