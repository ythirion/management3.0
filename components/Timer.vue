<script setup lang="ts">
import { computed, onUnmounted, ref } from 'vue'

// Minuteur d'activité : clic pour lancer / mettre en pause, ↺ pour remettre à zéro.
const props = withDefaults(defineProps<{ minutes: number; label?: string }>(), { label: '' })

const total = Math.round(props.minutes * 60)
const left = ref(total)
const running = ref(false)
let handle: ReturnType<typeof setInterval> | undefined

function stop() {
  running.value = false
  clearInterval(handle)
}
function tick() {
  left.value = Math.max(0, left.value - 1)
  if (left.value === 0) stop()
}
function start() {
  if (left.value === 0) left.value = total
  running.value = true
  handle = setInterval(tick, 1000)
}
function toggle() {
  running.value ? stop() : start()
}
function reset() {
  stop()
  left.value = total
}
onUnmounted(stop)

const display = computed(() => {
  const m = String(Math.floor(left.value / 60)).padStart(2, '0')
  const s = String(left.value % 60).padStart(2, '0')
  return `${m}:${s}`
})
const status = computed(() => {
  if (left.value === 0) return 'Temps écoulé'
  if (running.value) return props.label || 'En cours'
  return props.label || 'Clic pour lancer'
})
</script>

<template>
  <div class="timer" :class="{ 'is-running': running, 'is-done': left === 0 }">
    <button type="button" class="timer__time" :aria-label="running ? 'Mettre le minuteur en pause' : 'Lancer le minuteur'" @click.stop="toggle">{{ display }}</button>
    <span class="timer__label" aria-live="polite">{{ status }}</span>
    <button type="button" class="timer__reset" aria-label="Remettre le minuteur à zéro" @click.stop="reset">↺</button>
  </div>
</template>
