<template>
  <div class="img-card">
    <img :src="src" :alt="alt" />
  </div>
</template>

<script setup>
defineProps({
  src: String,
  alt: String
});
</script>

<style scoped>
.img-card {
  box-shadow: 0 4px 16px rgba(0,0,0,0.15);
  border-radius: 12px;
  overflow: hidden;
  background: #fff;
  transition: box-shadow 0.3s, transform 0.3s;
}
.img-card img {
  width: 100%;
  display: block;
  transition: transform 0.3s;
}
.img-card:hover {
  box-shadow: none;
  transform: scale(1.05);
}
.img-card:hover img {
  transform: scale(1.08);
}
</style>
