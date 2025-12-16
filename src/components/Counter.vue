<template>
  <div>
    <button @click="inc">
      {{ count }}
    </button>
  </div>
</template>

<script setup lang="ts">
import { onMounted, ref } from 'vue'
const count = ref(0)
onMounted(() => {
  console.log({ count })
})
function inc() {
  count.value++
}
</script>

<style scoped>
div {
  color: red;
}
</style>
