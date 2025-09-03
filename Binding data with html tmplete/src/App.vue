<script setup>
import resources from "./data/data.js"; // adjust path if needed
</script>

<template>
  <div>
    <h2 class="title">📚 My Learning Resources</h2>
    <section class="grid">
      <div v-for="(item, index) in resources" :key="index" class="card">
        <img :title="item.alt" :src="item.img" :alt="item.alt" />
        <h3>{{ item.title }}</h3>
        <p class="description">{{ item.description }}</p>
        <a :href="item.link" target="_blank">
          <button>Visit</button>
        </a>
      </div>
    </section>
  </div>
</template>

<style scoped>
.title {
  margin-bottom: 20px;
  color: #2c3e50;
  text-align: center;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}

.card {
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 15px;
  text-align: center;
  background: #fff;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 6px 15px rgba(0,0,0,0.15);
}

.card img {
  width: 100%;
  border-radius: 8px;
  margin-bottom: 12px;
}

h3 {
  margin: 10px 0;
  font-size: 18px;
  color: #34495e;
}

.description {
  font-size: 14px;
  color: #555;
  margin-bottom: 15px;
}

button {
  padding: 8px 18px;
  background: #3498db;
  border: none;
  border-radius: 6px;
  color: #fff;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.2s ease;
}

button:hover {
  background: #2980b9;
}
</style>
