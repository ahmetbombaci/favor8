<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import FavoriteItem from './components/FavoriteItem.vue'
import type { Favorite } from './types'

const favorites = ref<Favorite[]>([])
const newItem = ref('')

onMounted(() => {
  const saved = localStorage.getItem('favorites')
  if (saved) {
    favorites.value = JSON.parse(saved)
  }
})

const save = () => {
  localStorage.setItem('favorites', JSON.stringify(favorites.value))
}

const addFavorite = () => {
  const trimmed = newItem.value.trim()
  if (!trimmed) return

  favorites.value.push({
    id: Date.now(),
    name: trimmed,
    votes: 0
  })
  newItem.value = ''
  save()
}

const vote = (id: number, delta: number) => {
  const item = favorites.value.find(f => f.id === id)
  if (item) {
    item.votes += delta
    save()
  }
}

const remove = (id: number) => {
  favorites.value = favorites.value.filter(f => f.id !== id)
  save()
}

const sortedFavorites = computed(() => {
  return [...favorites.value].sort((a, b) => b.votes - a.votes)
})
</script>

<template>
  <div class="w-full max-w-xl">
    <h1 class="text-4xl font-bold mb-1 text-gray-900 dark:text-white">Favorites</h1>
    <p class="text-gray-600 dark:text-gray-400 mb-8">Add anything you love and vote for your favorites</p>

    <form @submit.prevent="addFavorite" class="flex gap-2 mb-8">
      <input
        v-model="newItem"
        type="text"
        placeholder="Add a favorite (movie, food, song, anything...)"
        class="flex-1 px-4 py-3 text-base border-2 border-gray-300 dark:border-gray-600 rounded-lg bg-white dark:bg-gray-800 text-gray-900 dark:text-white placeholder-gray-500 dark:placeholder-gray-400 focus:outline-none focus:border-indigo-500"
      />
      <button
        type="submit"
        class="px-6 py-3 bg-indigo-600 text-white font-semibold rounded-lg hover:bg-indigo-500 transition-colors"
      >
        Add
      </button>
    </form>

    <div v-if="sortedFavorites.length === 0" class="text-gray-600 dark:text-gray-400 py-8">
      No favorites yet. Add something above!
    </div>

    <ul class="space-y-2">
      <FavoriteItem
        v-for="item in sortedFavorites"
        :key="item.id"
        :item="item"
        @vote="vote"
        @remove="remove"
      />
    </ul>
  </div>
</template>
