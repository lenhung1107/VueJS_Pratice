<script setup>
import { ref, reactive } from "vue";
const newTodo = ref("");
const todos = ref([
  { id: 1, text: "Buy groceries", completed: false },
  { id: 2, text: "Walk the dog", completed: true },
  { id: 3, text: "Read a book", completed: false },
]);
const addTodo = () => {
  const todo = {
    id: todos.value.length + 1,
    text: newTodo.value,
    completed: false,
  };
  todos.value.push(todo);
  newTodo.value = "";
};
</script>
<template>
  <h2>To Do List</h2>
  <input
    type="text"
    v-model="newTodo"
    @keyup.enter="addTodo"
    placeholder="Add a new todo"
  />
  <button @click="addTodo">Add Todo</button>
  <ul>
    <li v-for="todo in todos" :key="todo.id">
      <input type="checkbox" v-model="todo.completed" />
      <span
        :style="{ textDecoration: todo.completed ? 'line-through' : 'none' }"
      >
        {{ todo.text }}
      </span>
    </li>
  </ul>
  <span>List công việc chưa hoàn thành</span>
  <ul>
    <li v-for="todo in todos.filter((t) => !t.completed)" :key="todo.id">
      {{ todo.text }}
    </li>
  </ul>
</template>
