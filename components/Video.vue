<script setup lang="ts">
import { computed } from 'vue'
import { useNav } from '@slidev/client'

// Vidéo intégrée : le lecteur en présentation, la capture à l'export
// (un lecteur qui charge en continu fait expirer l'export Playwright)
const props = defineProps<{ src: string; poster: string; title: string; alt?: string }>()
const { isPrintMode } = useNav()
const posterSrc = computed(() => props.poster.startsWith('/') ? import.meta.env.BASE_URL + props.poster.slice(1) : props.poster)
</script>

<template>
  <div class="video">
    <img class="video__poster" :src="posterSrc" :alt="alt ?? ''" />
    <iframe v-if="!isPrintMode" :src="src" :title="title" allow="autoplay; fullscreen; encrypted-media" allowfullscreen loading="lazy"></iframe>
  </div>
</template>
