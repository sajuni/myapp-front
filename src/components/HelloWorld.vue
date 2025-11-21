<script setup>
import { ref } from 'vue'
import api from '../api/axios'

defineProps({
  msg: String,
})

const count = ref(0)



</script>

<template>
  <h1>테스트</h1>

  <button type="button" @click=""></button>

  <div class="card">
    <button type="button" @click="count++">count is {{ count }}</button>
    <p>
      Edit
      <code>components/HelloWorld.vue</code> to test HMR
    </p>
  </div>
</template>
