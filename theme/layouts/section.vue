<script setup lang="ts">
const props = defineProps<{ number?: string | number; value?: string | number; eyebrow?: string; ecueil?: string | number }>()
// `value` : ancien nom de la prop, gardé pour les slides existantes
const label = String(props.number ?? props.value ?? '').padStart(2, '0')
// `ecueil` : la partie traite un des écueils annoncés en partie 02 (couleur dédiée)
</script>
<template>
  <div class="slidev-layout gc-dark gc-section" :class="{ 'gc-section--ecueil': ecueil }">
    <div class="num-box" aria-hidden="true">{{ label }}</div>
    <div>
      <div v-if="ecueil" class="ecueil-tag">Écueil {{ ecueil }}</div>
      <div v-if="eyebrow" class="eyebrow">{{ eyebrow }}</div>
      <slot />
    </div>
  </div>
</template>
