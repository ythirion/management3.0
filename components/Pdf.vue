<script setup lang="ts">
import { computed } from 'vue'

// Lien vers une infographie de public/infographies, préfixé par la base
// (GitHub Pages sert les slides sous /<repo>/, que Vite ne réécrit pas dans les href)
const props = defineProps<{ name: string; cta?: boolean }>()
const href = computed(() => `${import.meta.env.BASE_URL}infographies/${props.name}.pdf`)
</script>

<template>
  <a :href="href" target="_blank" rel="noopener" :class="{ dl: cta }"><slot /></a>
</template>
