<template>
  <section class="hero">
    <div class="overlay"></div>

    <div class="content">
      <img src="../assets/images/tagline.webp" alt="Tagline" class="tagline-img">

      <p class="font-bold text-4xl">Premier Fashion Atelier</p>
    </div>
  </section>
</template>

<style scoped>
.hero {
  height: 100vh;
  background-image: url('@/assets/images/prod-10.webp');
  background-size: cover;
  background-position: center;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
}

.content {
  position: relative;
  text-align: center;
  color: #d4af37;
}

h1 {
  font-size: 80px;
  line-height: 1;
  font-weight: 300;
}

p {
  color: white;
  font-style: italic;
  margin-top: 20px;
  font-size: 30px;
}
.tagline-img {
  width: 100%;
  max-width: 600px; 
  height: auto;

  object-fit: contain;
  object-position: center;
  display: block;
  margin: 20px auto;
}

</style>
