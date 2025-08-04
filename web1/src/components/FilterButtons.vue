<template>
  <div class="filter-btns">
    <button
      v-for="type in types"
      :key="type.value"
      :class="{ active: current === type.value }"
      @click="$emit('update:filter', type.value)"
    >
      {{ type.label }}
    </button>
  </div>
</template>

<script setup>
const props = defineProps({
  current: String
});
const types = [
  { label: '全部圖片', value: 'all' },
  { label: '自然風景圖', value: 'nature' },
  { label: '城市風景圖', value: 'city' }
];
</script>

<style scoped>
.filter-btns {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
}
button {
  padding: 0.5rem 1.5rem;
  border: none;
  border-radius: 20px;
  background: #eee;
  cursor: pointer;
  font-size: 1rem;
  transition: background 0.2s, color 0.2s;
}
button.active {
  background: dodgerblue;
  color: #fff;
}
button:hover {
  background: #bbb;
}
</style>

