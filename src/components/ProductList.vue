<template>
  <div>
    <h2>Daftar Produk</h2>

    <div class="products">
      <ProductCard
        v-for="item in products"
        :key="item.id"
        :product="item"
        @add-to-cart="handleAddToCart"
      />
    </div>

    <div class="cart-section">
      <h3>Keranjang Belanja</h3>

      <ul v-if="cartitems.length > 0">
        <li v-for="(item, idx) in cartitems" :key="item.id">
          {{ item.name }}
          <span class="qty">x{{ item.quantity }}</span>
          = Rp {{ (item.price * item.quantity).toLocaleString("id-ID") }}
        </li>
      </ul>
      <p v-else>Keranjang masih kosong.</p>

      <h4 v-if="cartitems.length > 0">
        Total: Rp {{ totalPrice.toLocaleString("id-ID") }}
      </h4>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";
import ProductCard from "./ProductCard.vue";

const products = ref([
  {
    id: 1,
    name: "Kemeja Oxford",
    price: 150000,
    image:
      "https://down-id.img.susercontent.com/file/id-11134207-7ra0p-mcu2biepydrr19.webp",
  },
  {
    id: 2,
    name: "Celana Jeans",
    price: 220000,
    image:
      "data:image/jpeg;base64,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",
  },
  {
    id: 3,
    name: "Sneakers White",
    price: 350000,
    image:
      "https://encrypted-tbn0.gstatic.com/shopping?q=tbn:ANd9GcSqwtHR5oM0UCnNUQ5yU4vOF8kg5YfxihtG4NFWNWP0xOH-PBwwHLL9ROPXnNKqftqkXINQ4tCgeObHXC2eq_TXnTT54RzPf2wwndU7Jx3I-HayRP2S5lmvcYIdzeuuCO56yXQ&usqp=CAc",
  },
]);

const cartitems = ref([]);

function handleAddToCart(product) {
  const existingItem = cartitems.value.find((item) => item.id === product.id);

  if (existingItem) {
    existingItem.quantity++;
  } else {
    cartitems.value.push({ ...product, quantity: 1 });
  }
}

const totalPrice = computed(() => {
  return cartitems.value.reduce((total, item) => {
    return total + item.price * item.quantity;
  }, 0);
});
</script>

<style scoped>
.products {
  display: flex;
  gap: 16px;
  margin-bottom: 24px;
  flex-wrap: wrap;
}

.cart-section {
  border-top: 2px solid #eee;
  padding-top: 16px;
}

.qty {
  font-weight: bold;
  color: #646cff;
  margin: 0 8px;
}
</style>
