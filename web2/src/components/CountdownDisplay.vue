<template>
  <div class="display">
    <span>{{ formattedTime }}</span>
  </div>
</template>

<script setup>
import { computed } from 'vue';
const props = defineProps({
  time: {
    type: Number,
    required: true
  }
});

function pad(n) {
  return n.toString().padStart(2, '0');
}

const formattedTime = computed(() => {
  const t = Math.max(0, props.time);
  const h = Math.floor(t / 3600);
  const m = Math.floor((t % 3600) / 60);
  const s = t % 60;
  return `${pad(h)}:${pad(m)}:${pad(s)}`;
});
</script>

<style scoped>
.display {
  font-size: 3rem;
  font-weight: bold;
  text-align: center;
  margin: 2rem 0;
}
</style>

