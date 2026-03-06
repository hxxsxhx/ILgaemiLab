<script setup>
import { computed } from 'vue'

const props = defineProps({
  clickable: {
    type: Boolean,
    default: false
  },
  noPadding: {
    type: Boolean,
    default: false
  },
  variant: {
    type: String,
    default: 'elevated',
    validator: (value) => ['elevated', 'flat', 'tonal', 'outlined', 'text', 'plain'].includes(value)
  }
})

const emit = defineEmits(['click'])

const cardClasses = computed(() => ({
  'toss-card--clickable': props.clickable,
  'toss-card--no-padding': props.noPadding
}))

const handleClick = (event) => {
  if (props.clickable) {
    emit('click', event)
  }
}
</script>

<template>
  <v-card
    :class="cardClasses"
    :variant="variant"
    @click="handleClick"
    class="toss-v-card"
  >
    <slot />
  </v-card>
</template>

<style scoped>
.toss-v-card {
  font-family: 'Pretendard', system-ui, -apple-system, sans-serif;
  border-radius: 16px !important;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06) !important;
  transition: all 0.2s ease;
}

.toss-card--clickable {
  cursor: pointer;
}

.toss-card--clickable:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08) !important;
}

.toss-card--no-padding :deep(.v-card-text) {
  padding: 0 !important;
}
</style>

