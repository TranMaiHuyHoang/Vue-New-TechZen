<template>
  <div>
    <h1>Tuổi của bạn là : {{ age }}</h1>
    <h2>hello</h2>
  </div>
  <button @click="changeage()">Tăng tuổi</button>
</template>

<script setup>
import { ref } from 'vue'
const age = ref(0)
const changeage = () => {
  age.value = age.value + 1
}


</script>

<style>
button {
  padding: auto;
  background-color: yellow;
}
</style>
// <!-- <template>
//   <div>
//     <button @click="hello">Bấm vào đây</button>
//   </div>
// </template>

// <script setup>
// const hello = () => {
//   console.log('Xin chào')
// }
// hello();
// </script> -->
