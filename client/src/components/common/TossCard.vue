<script setup>
import { computed } from 'vue'

const props = defineProps({
  clickable: {
    type: Boolean,
    default: false
  },
  shadow: {
    type: String,
    default: 'sm',
    validator: (value) => ['none', 'xs', 'sm', 'md', 'lg', 'xl'].includes(value)
  },
  padding: {
    type: String,
    default: 'lg'
  }
})

const emit = defineEmits(['click'])

const cardClasses = computed(() => {
  const classes = ['toss-card']
  if (props.clickable) classes.push('toss-card-clickable')
  classes.push(`toss-card-shadow-${props.shadow}`)
  classes.push(`toss-card-padding-${props.padding}`)
  return classes.join(' ')
})

const handleClick = (event) => {
  if (props.clickable) {
    emit('click', event)
  }
}
</script>

<template>
  <div :class="cardClasses" @click="handleClick">
    <div v-if="$slots.header" class="toss-card-header">
      <slot name="header" />
    </div>
    <div class="toss-card-body">
      <slot />
    </div>
    <div v-if="$slots.footer" class="toss-card-footer">
      <slot name="footer" />
    </div>
  </div>
</template>

<style scoped>
.toss-card {
  background: white;
  border-radius: var(--radius-lg);
  transition: all var(--transition-base);
}

.toss-card-clickable {
  cursor: pointer;
}

.toss-card-clickable:hover {
  transform: translateY(-2px);
}

.toss-card-clickable:active {
  transform: translateY(0);
}

/* Shadow variants */
.toss-card-shadow-none { box-shadow: none; }
.toss-card-shadow-xs { box-shadow: var(--shadow-xs); }
.toss-card-shadow-sm { box-shadow: var(--shadow-sm); }
.toss-card-shadow-md { box-shadow: var(--shadow-md); }
.toss-card-shadow-lg { box-shadow: var(--shadow-lg); }
.toss-card-shadow-xl { box-shadow: var(--shadow-xl); }

.toss-card-shadow-sm:hover { box-shadow: var(--shadow-md); }
.toss-card-shadow-md:hover { box-shadow: var(--shadow-lg); }

/* Padding variants */
.toss-card-padding-none .toss-card-body { padding: 0; }
.toss-card-padding-sm .toss-card-body { padding: var(--spacing-sm); }
.toss-card-padding-md .toss-card-body { padding: var(--spacing-md); }
.toss-card-padding-lg .toss-card-body { padding: var(--spacing-lg); }
.toss-card-padding-xl .toss-card-body { padding: var(--spacing-xl); }

.toss-card-header {
  padding-bottom: var(--spacing-md);
  border-bottom: 1px solid var(--gray-200);
  margin-bottom: var(--spacing-md);
}

.toss-card-footer {
  padding-top: var(--spacing-md);
  border-top: 1px solid var(--gray-200);
  margin-top: var(--spacing-md);
}
</style>