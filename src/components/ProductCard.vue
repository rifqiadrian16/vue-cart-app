<template>
  <div class="product-card">
    <div class="image-container">
      <img :src="product.image" :alt="product.name" />
    </div>

    <h3>{{ product.name }}</h3>
    <p>Harga: Rp {{ product.price.toLocaleString("id-ID") }}</p>

    <button @click="addToCart" :disabled="isAdded">
      {{ isAdded ? "Berhasil Ditambah!" : "Tambah ke Keranjang" }}
    </button>
  </div>
</template>

<script setup>
import { ref } from "vue";

const props = defineProps({
  product: {
    type: Object,
    required: true,
  },
});

const emit = defineEmits(["add-to-cart"]);
const isAdded = ref(false);

function addToCart() {
  emit("add-to-cart", props.product);

  isAdded.value = true;
  setTimeout(() => {
    isAdded.value = false;
  }, 1000);
}
</script>

<style scoped>
.product-card {
  border: 1px solid #ddd;
  padding: 16px;
  border-radius: 8px;
  width: 220px;
  text-align: center;
  background: #fff;
}

.image-container img {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 4px;
}

button {
  width: 100%;
  margin-top: 10px;
}

button:disabled {
  background-color: #4caf50;
  color: white;
  cursor: default;
}
</style>
