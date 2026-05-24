<script setup>
import { ref, onMounted } from "vue";

const products = ref([]);
const showModal = ref(false);

const selectedProduct = ref({
  id: null,
  name: "",
  price: 0,
  stock: 0,
});

const newProduct = ref({
  name: "",
  price: 0,
  stock: 0,
});

// GET PRODUCTS
const fetchProducts = async () => {
  const response = await $fetch("http://localhost:8080/products");
  products.value = response;
};

// ADD PRODUCT
const addProduct = async () => {
  await $fetch("http://localhost:8080/products", {
    method: "POST",
    body: newProduct.value,
  });

  newProduct.value = {
    name: "",
    price: 0,
    stock: 0,
  };

  fetchProducts();
};

// DELETE PRODUCT
const deleteProduct = async (id) => {
  await $fetch(`http://localhost:8080/products/${id}`, {
    method: "DELETE",
  });

  fetchProducts();
};

// OPEN EDIT
const openEdit = (product) => {
  selectedProduct.value = { ...product };
  showModal.value = true;
};

// SAVE EDIT
const saveEdit = async () => {
  await $fetch(
    `http://localhost:8080/products/${selectedProduct.value.id}`,
    {
      method: "PUT",
      body: selectedProduct.value,
    }
  );

  showModal.value = false;
  fetchProducts();
};

onMounted(() => {
  fetchProducts();
});
</script>

<template>
  <div class="min-h-screen bg-gray-100 p-10">
    
    <!-- HEADER -->
    <div class="mb-8">
      <h1 class="text-3xl font-bold text-gray-800">POS Product Management</h1>
      <p class="text-gray-500">Manage your products easily</p>
    </div>

    <!-- ADD PRODUCT -->
    <div class="bg-white p-6 rounded-xl shadow mb-6">
      <h2 class="text-xl font-semibold mb-4">Add Product</h2>

      <!-- NAME -->
      <div class="mb-3">
        <label class="text-sm text-gray-600">Product Name</label>
        <input
          v-model="newProduct.name"
          placeholder="Enter product name"
          class="w-full mt-1 p-3 border rounded-lg focus:outline-none focus:ring-2 focus:ring-black"
        />
      </div>

      <!-- PRICE -->
      <div class="mb-3">
        <label class="text-sm text-gray-600">Price (Rp)</label>
        <input
          type="number"
          v-model="newProduct.price"
          placeholder="Enter product price"
          class="w-full mt-1 p-3 border rounded-lg focus:outline-none focus:ring-2 focus:ring-black"
        />
      </div>

      <!-- STOCK -->
      <div class="mb-4">
        <label class="text-sm text-gray-600">Stock</label>
        <input
          type="number"
          v-model="newProduct.stock"
          placeholder="Enter stock quantity"
          class="w-full mt-1 p-3 border rounded-lg focus:outline-none focus:ring-2 focus:ring-black"
        />
      </div>

      <button
        @click="addProduct"
        class="bg-black text-white px-4 py-3 rounded-lg w-full hover:bg-gray-800"
      >
        Add Product
      </button>
    </div>

    <!-- TABLE -->
    <div class="bg-white p-6 rounded-xl shadow">
      <table class="w-full">
        <thead>
          <tr class="bg-gray-100 text-left">
            <th class="p-3">ID</th>
            <th class="p-3">Name</th>
            <th class="p-3">Price</th>
            <th class="p-3">Stock</th>
            <th class="p-3">Action</th>
          </tr>
        </thead>

        <tbody>
          <tr
            v-for="product in products"
            :key="product.id"
            class="border-b"
          >
            <td class="p-3">{{ product.id }}</td>
            <td class="p-3">{{ product.name }}</td>
            <td class="p-3">Rp {{ product.price }}</td>
            <td class="p-3">{{ product.stock }}</td>

            <td class="p-3 flex gap-2">
              <button
                @click="openEdit(product)"
                class="bg-blue-600 text-white px-3 py-1 rounded"
              >
                Edit
              </button>

              <button
                @click="deleteProduct(product.id)"
                class="bg-red-600 text-white px-3 py-1 rounded"
              >
                Delete
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- MODAL -->
    <div
      v-if="showModal"
      class="fixed inset-0 bg-black/40 flex items-center justify-center"
    >
      <div class="bg-white w-[400px] p-6 rounded-xl shadow-lg">
        <h2 class="text-xl font-semibold mb-4">Edit Product</h2>

        <div class="space-y-3">
          <input
            v-model="selectedProduct.name"
            class="w-full p-3 border rounded-lg"
          />

          <input
            type="number"
            v-model="selectedProduct.price"
            class="w-full p-3 border rounded-lg"
          />

          <input
            type="number"
            v-model="selectedProduct.stock"
            class="w-full p-3 border rounded-lg"
          />
        </div>

        <div class="flex gap-2 mt-4">
          <button
            @click="saveEdit"
            class="bg-green-600 text-white px-4 py-2 rounded w-full"
          >
            Save
          </button>

          <button
            @click="showModal = false"
            class="bg-gray-400 text-white px-4 py-2 rounded w-full"
          >
            Cancel
          </button>
        </div>
      </div>
    </div>

  </div>
</template>