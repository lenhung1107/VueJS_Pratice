<script setup>
import { reactive, ref, computed } from "vue";

const state = reactive({
  count: 0,
});
function increaseCount() {
  state.count++;
}
const firstName = ref("Nhung");
const lastName = ref("Le");
const fullName = computed(() => `${firstName.value} ${lastName.value}`);

const user = reactive({
  name: "",
  age: "",
  email: "",
});
function submitForm() {
  console.log("User Info:", user);
}
const color= ref("black");
const background = ref("yellow");
const style = reactive({
 border:"none",
 borderRadius:"5px",
 width:"500px",
  height:"50px",
});
</script>
<template>
  <button @click="increaseCount">increase</button>
  <p>Count: {{ state.count }}</p>

  <p>Full Name: {{ fullName }}</p>
  <input v-model="firstName" placeholder="First Name" />
  <input v-model="lastName" placeholder="Last Name" />
  <!-- Form để dùng reactive và computed properties -->
  <h2>Form thông tin người dùng</h2>

  <label>
    Tên:
    <input v-model="user.name" placeholder="Nhập tên..." />
  </label>
  <br />

  <label>
    Tuổi:
    <input v-model="user.age" type="number" placeholder="Nhập tuổi..." />
  </label>
  <br />

  <label>
    Email:
    <input v-model="user.email" type="email" placeholder="Nhập email..." />
  </label>
  <br />

  <button @click="submitForm">Gửi</button>

  <h3>Xem trước:</h3>
  <p>Tên: {{ user.name }}</p>
  <p>Tuổi: {{ user.age }}</p>
  <p>Email: {{ user.email }}</p>
<!-- Binding Style trong Vuejs -->

  <h2>Binding Style</h2>
  <div :style="[{ color, background }, style]">
    Đây là một đoạn văn bản với style binding.
  </div>
</template>
