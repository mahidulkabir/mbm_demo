<template>
  <header class="navbar">
    <div class="logo">
      <img src="../assets/images/mbm-garments-ltd-reversed.webp" alt="" width="150px">
    </div>

    <nav>
      <a href="#">Who We Are</a>
      <a href="#">Business Units</a>
      <a href="#">Design Studio</a>
      <a href="#">Our Products</a>
      <a href="#">Innovation</a>
      <a href="#">ESG</a>
      <a href="#">Gallery</a>
    </nav>
  </header>
</template>

<style scoped>
.navbar {
  position: fixed;
  top: 20px;
  left: 50%;
  transform: translateX(-50%);
  width: 80%;
  padding: 10px 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  /* backdrop-filter: blur(10px); */
  /* background: rgba(0, 0, 0, 0.4); */
  border-radius: 40px;
  z-index: 100;
}

.logo {
  font-weight: bold;
  color: #d4af37;
  font-size: 20px;
}

nav a {
  margin-left: 20px;
  color: white;
  text-decoration: none;
  font-size: 14px;
  
}
nav a:hover{
  color:#d4af37;
}
</style>
