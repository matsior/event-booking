<script setup>
import { computed } from 'vue'
import SectionCard from '@/components/SectionCard.vue'
import RoundButton from '@/components/RoundButton.vue'
import { Check, LoaderCircle } from 'lucide-vue-next'

const props = defineProps({
  eventTitle: String,
  status: String,
})

const pending = computed(() => props.status === 'pending')
const icon = computed(() => (pending.value ? LoaderCircle : Check))

defineEmits(['canceled'])
</script>

<template>
  <SectionCard>
    <div class="flex justify-between">
      <div class="flex space-x-2">
        <div>{{ eventTitle }}</div>
        <div>
          <component :is="icon" :class="{'animate-spin' : pending}"/>
        </div>
      </div>
      <RoundButton variant="danger" @click="$emit('canceled')">Cancel</RoundButton>
    </div>
  </SectionCard>
</template>
