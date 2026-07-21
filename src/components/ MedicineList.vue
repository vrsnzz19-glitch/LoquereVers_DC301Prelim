<template>
  <div>
    <h2>Medicines</h2>

    <ul>
      <li v-for="medicine in medicines" :key="medicine">
        {{ medicine }}
      </li>
    </ul>
  </div>
</template>

<script setup>
defineProps({
  medicines: Array
})
</script>
