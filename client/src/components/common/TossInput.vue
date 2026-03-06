<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  modelValue: {
    type: [String, Number],
    default: ''
  },
  type: {
    type: String,
    default: 'text'
  },
  label: {
    type: String,
    default: ''
  },
  placeholder: {
    type: String,
    default: ''
  },
  error: {
    type: String,
    default: ''
  },
  disabled: {
    type: Boolean,
    default: false
  },
  required: {
    type: Boolean,
    default: false
  },
  icon: {
    type: String,
    default: ''
  }
})

const emit = defineEmits(['update:modelValue', 'focus', 'blur'])

const isFocused = ref(false)

const inputClasses = computed(() => {
  const classes = ['toss-input']
  if (props.error) classes.push('toss-input-error')
  if (isFocused.value) classes.push('toss-input-focused')
  return classes.join(' ')
})

const updateValue = (event) => {
  emit('update:modelValue', event.target.value)
}

const handleFocus = (event) => {
  isFocused.value = true
  emit('focus', event)
}

const handleBlur = (event) => {
  isFocused.value = false
  emit('blur', event)
}
</script>

<template>
  <div class="toss-input-wrapper">
    <label v-if="label" class="toss-label">
      {{ label }}
      <span v-if="required" class="toss-required">*</span>
    </label>
    <div class="toss-input-container">
      <span v-if="icon" class="toss-input-icon">{{ icon }}</span>
      <input
        :type="type"
        :class="inputClasses"
        :placeholder="placeholder"
        :value="modelValue"
        :disabled="disabled"
        @input="updateValue"
        @focus="handleFocus"
        @blur="handleBlur"
      />
    </div>
    <span v-if="error" class="toss-input-error-message">{{ error }}</span>
  </div>
</template>

<style scoped>
.toss-input-wrapper {
  width: 100%;
}

.toss-input-container {
  position: relative;
  display: flex;
  align-items: center;
}

.toss-input-icon {
  position: absolute;
  left: 20px;  /* 16px -> 20px */
  font-family: 'TossFaceFont';
  font-size: 24px;  /* 20px -> 24px */
  color: var(--gray-500);
  pointer-events: none;
}

.toss-input-container .toss-input {
  padding-left: 56px;  /* 44px -> 56px */
}

.toss-input-container:not(:has(.toss-input-icon)) .toss-input {
  padding-left: 20px;  /* 16px -> 20px */
}

.toss-required {
  color: var(--danger);
  margin-left: 4px;
}

.toss-input-error-message {
  display: block;
  margin-top: 10px;  /* 8px -> 10px */
  font-size: 15px;  /* 14px -> 15px */
  color: var(--danger);
  font-weight: 500;  /* 굵기 추가 */
}

.toss-input-focused {
  border-color: var(--toss-blue);
}
</style>