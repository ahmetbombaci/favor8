<script setup lang="ts">
import type { Favorite } from '../types'

defineProps<{
  item: Favorite
}>()

const emit = defineEmits<{
  vote: [id: number, delta: number]
  remove: [id: number]
}>()
</script>

<template>
  <li class="flex items-center gap-4 p-4 bg-gray-100 dark:bg-gray-700 rounded-lg">
    <div class="flex flex-col items-center gap-1">
      <button
        @click="emit('vote', item.id, 1)"
        class="w-8 h-6 text-xs bg-gray-200 dark:bg-gray-600 text-gray-600 dark:text-gray-300 rounded hover:bg-green-100 dark:hover:bg-green-800 hover:text-green-700 dark:hover:text-green-300 transition-colors"
      >
        ▲
      </button>
      <span class="font-bold text-lg min-w-[2rem] text-center text-gray-900 dark:text-white">{{ item.votes }}</span>
      <button
        @click="emit('vote', item.id, -1)"
        class="w-8 h-6 text-xs bg-gray-200 dark:bg-gray-600 text-gray-600 dark:text-gray-300 rounded hover:bg-red-100 dark:hover:bg-red-800 hover:text-red-700 dark:hover:text-red-300 transition-colors"
      >
        ▼
      </button>
    </div>
    <span class="flex-1 text-left text-gray-900 dark:text-white">{{ item.name }}</span>
    <button
      @click="emit('remove', item.id)"
      class="w-8 h-8 text-xl text-gray-500 dark:text-gray-400 hover:bg-red-100 dark:hover:bg-red-800 hover:text-red-700 dark:hover:text-red-300 rounded transition-colors"
    >
      ×
    </button>
  </li>
</template>
