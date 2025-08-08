<template>
  <div class="todo-list">
    <h2>Todo List</h2>
    <form @submit.prevent="addTodo">
      <input v-model="newTodo" placeholder="Add a new todo" />
      <button type="submit">Add</button>
    </form>
    <ul>
      <li v-for="(todo, index) in todos" :key="index">
        <input type="checkbox" v-model="todo.done" />
        <span :class="{ done: todo.done }">{{ todo.text }}</span>
        <button @click="removeTodo(index)">Remove</button>
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

interface Todo {
  text: string;
  done: boolean;
}

const newTodo = ref('');
const todos = ref<Todo[]>([]);

function addTodo() {
  if (newTodo.value.trim()) {
    todos.value.push({ text: newTodo.value, done: false });
    newTodo.value = '';
  }
}

function removeTodo(index: number) {
  todos.value.splice(index, 1);
}
</script>

<style scoped>
.todo-list {
  max-width: 400px;
  margin: 2rem auto;
  padding: 1rem;
  border: 1px solid #ccc;
  border-radius: 8px;
  background: #fafafa;
}
.todo-list h2 {
  margin-bottom: 1rem;
}
.todo-list ul {
  list-style: none;
  padding: 0;
}
.todo-list li {
  display: flex;
  align-items: center;
  margin-bottom: 0.5rem;
}
.todo-list input[type="text"] {
  flex: 1;
  margin-right: 0.5rem;
}
.todo-list .done {
  text-decoration: line-through;
  color: #888;
}
.todo-list button {
  margin-left: 0.5rem;
}
</style>
