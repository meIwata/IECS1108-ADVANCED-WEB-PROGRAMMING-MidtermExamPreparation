<template>
  <div class="container">
    <div class="button-group">
      <button :class="{active: filter==='all'}" @click="filter='all'">全部圖片</button>
      <button :class="{active: filter==='nature'}" @click="filter='nature'">自然風景圖</button>
      <button :class="{active: filter==='city'}" @click="filter='city'">城市風景圖</button>
    </div>
    <div class="gallery">
      <img v-for="img in filteredImages" :key="img.src" :src="img.src" :alt="img.alt" :class="img.class" />
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      filter: 'all',
      images: [
        { src: 'https://placeholder.pics/svg/400x300/DEDEDE/555555/01%20自然風景圖', alt: '01自然風景圖', class: 'nature' },
        { src: 'https://placeholder.pics/svg/400x300/DEDEDE/555555/02%20自然風景圖', alt: '02自然風景圖', class: 'nature' },
        { src: 'https://placeholder.pics/svg/400x300/DEDEDE/555555/01%20城市風景圖', alt: '01城市風景圖', class: 'city' },
        { src: 'https://placeholder.pics/svg/400x300/DEDEDE/555555/03%20自然風景圖', alt: '03自然風景圖', class: 'nature' },
        { src: 'https://placeholder.pics/svg/400x300/DEDEDE/555555/02%20城市風景圖', alt: '02城市風景圖', class: 'city' },
        { src: 'https://placeholder.pics/svg/400x300/DEDEDE/555555/04%20自然風景圖', alt: '04自然風景圖', class: 'nature' },
        { src: 'https://placeholder.pics/svg/400x300/DEDEDE/555555/05%20自然風景圖', alt: '05自然風景圖', class: 'nature' },
        { src: 'https://placeholder.pics/svg/400x300/DEDEDE/555555/03%20城市風景圖', alt: '03城市風景圖', class: 'city' },
      ]
    }
  },
  computed: {
    filteredImages() {
      if (this.filter === 'all') return this.images;
      return this.images.filter(img => img.class === this.filter);
    }
  }
}
</script>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
}
.button-group {
  display: flex;
  justify-content: center;
  margin-bottom: 24px;
  gap: 12px;
}
.button-group button {
  padding: 8px 20px;
  border: none;
  background: #eee;
  border-radius: 6px;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.2s;
}
.button-group button.active,
.button-group button:hover {
  background: #b3d4fc;
}
.gallery {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 24px;
  max-width: 900px;
  width: 100%;
}
.gallery img {
  width: calc(25% - 24px);
  height: 160px;
  object-fit: cover;
  border-radius: 12px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.18);
  transition: transform 0.3s, box-shadow 0.3s;
}
.gallery img:hover {
  transform: scale(1.08);
  box-shadow: none;
  z-index: 1;
}
@media (max-width: 900px) {
  .gallery {
    max-width: 480px;
    gap: 16px;
  }
  .gallery img {
    width: calc(50% - 16px);
    height: 34vw;
    min-width: 140px;
    min-height: 100px;
  }
}
@media (max-width: 600px) {
  .gallery {
    flex-direction: column;
    align-items: center;
    gap: 12px;
  }
  .gallery img {
    width: 90vw;
    height: 60vw;
    min-width: 100px;
    min-height: 70px;
  }
}
</style>
