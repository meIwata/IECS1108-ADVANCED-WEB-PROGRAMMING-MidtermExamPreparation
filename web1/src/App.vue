<template>
  <div class="container">
    <FilterButtons :current="filter" @update:filter="filter = $event" />
    <ImageGallery :images="filteredImages" />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import images from './assets/images.js';
import FilterButtons from './components/FilterButtons.vue';
import ImageGallery from './components/ImageGallery.vue';

const filter = ref('all');
const filteredImages = computed(() => {
  if (filter.value === 'all') return images;
  return images.filter(img => img.class === filter.value);
});
</script>

<style>
.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 2rem 1rem;
  display: flex;
  flex-direction: column;
  align-items: center;
}
</style>

