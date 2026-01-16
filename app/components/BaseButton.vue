<template>
  <button
    :type="type"
    :disabled="disabled || loading"
    class="px-6 py-3 rounded-lg font-semibold transition-all transform focus:outline-none focus:ring-2 focus:ring-offset-2 disabled:opacity-50 disabled:cursor-not-allowed"
    :class="buttonClasses"
    @click="handleClick"
  >
    <span v-if="loading" class="inline-flex items-center">
      <svg class="animate-spin -ml-1 mr-3 h-5 w-5" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
        <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
        <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
      </svg>
      {{ loadingText || 'Carregando...' }}
    </span>
    <span v-else class="inline-flex items-center justify-center">
      <slot />
    </span>
  </button>
</template>

<script setup lang="ts">
interface Props {
  type?: 'button' | 'submit' | 'reset'
  variant?: 'primary' | 'secondary' | 'danger' | 'outline'
  disabled?: boolean
  loading?: boolean
  loadingText?: string
  fullWidth?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  type: 'button',
  variant: 'primary',
  disabled: false,
  loading: false,
  fullWidth: false
})

const emit = defineEmits<{
  click: [event: MouseEvent]
}>()

const buttonClasses = computed(() => {
  const classes = []
  
  // Largura
  if (props.fullWidth) {
    classes.push('w-full')
  }
  
  // Variantes
  switch (props.variant) {
    case 'primary':
      classes.push(
        'bg-gradient-to-r from-blue-500 to-purple-600',
        'text-white',
        'hover:from-blue-600 hover:to-purple-700',
        'focus:ring-blue-500',
        'shadow-lg hover:shadow-xl',
        'hover:scale-105'
      )
      break
    case 'secondary':
      classes.push(
        'bg-gray-200',
        'text-gray-800',
        'hover:bg-gray-300',
        'focus:ring-gray-400'
      )
      break
    case 'danger':
      classes.push(
        'bg-red-600',
        'text-white',
        'hover:bg-red-700',
        'focus:ring-red-500',
        'shadow-lg hover:shadow-xl'
      )
      break
    case 'outline':
      classes.push(
        'border-2 border-blue-500',
        'text-blue-500',
        'hover:bg-blue-50',
        'focus:ring-blue-500'
      )
      break
  }
  
  return classes.join(' ')
})

const handleClick = (event: MouseEvent) => {
  if (!props.disabled && !props.loading) {
    emit('click', event)
  }
}
</script>
