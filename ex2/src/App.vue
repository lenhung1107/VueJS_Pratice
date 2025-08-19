<script setup>
import { ref } from 'vue'

const message = 'Hello, Vue!'
const rawHtml = '<span style="color: red">This should be red.</span>'
const button = 'button1'
const buttonClass = 'btn-primary btn'
const idButtonDisabled = true
const count = ref(0)
count.value++
const objectOfAttrs = {
  id: 'container',
  class: 'wrapper'
}
const increaseCount = () => {
  count.value++
}
</script>
<template>
  <h1>Syntax</h1>
  <p>{{ message }}</p>
  <p>Using text interpolation: {{ rawHtml }}</p>
  <p>Using v-html directive: <span v-html="rawHtml"></span></p>
  <button :id="button" :class="buttonClass" :disabled="idButtonDisabled">click here</button>
  <button v-bind="objectOfAttrs">test</button>
  <p>{{ count }}</p>
  <button @click="increaseCount">increase</button>
</template>
<style scoped>
.wrapper {
  display: block;
  margin-top: 20px;
  border: 1px solid #ccc;
  padding: 16px;
  cursor: pointer;
}
</style>