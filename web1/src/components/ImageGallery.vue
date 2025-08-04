<template>
  <div class="gallery">
    <ImageCard
      v-for="img in images"
      :key="img.src"
      :src="img.src"
      :alt="img.alt"
    />
  </div>
</template>

<script setup>
import ImageCard from './ImageCard.vue';
const props = defineProps({
  images: Array
});
</script>

<style scoped>
.gallery {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1.5rem;
}
@media (min-width: 900px) {
  .gallery {
    max-width: 1200px;
    margin: 0 auto;
  }
  .gallery > * {
    flex: 1 1 calc(25% - 1.5rem);
    max-width: calc(25% - 1.5rem);
  }
}
@media (max-width: 899px) and (min-width: 600px) {
  .gallery > * {
    flex: 1 1 calc(50% - 1.5rem);
    max-width: calc(50% - 1.5rem);
  }
}
@media (max-width: 599px) {
  .gallery > * {
    flex: 1 1 100%;
    max-width: 100%;
  }
}
</style>

