<script setup>
import { ref } from 'vue'

// 1. STATE (Data)
// This is where we store our information.
const tasks = ref(['Learn Vue3', 'Build TaskBuddy', 'Deploy']) // List of tasks
const newTaskInput = ref('') // What the user is currently typing
const count = ref(0) // The number at the bottom

// 2. METHODS (Actions)
// These are the "rules" for what happens when we click buttons.

// Function to add a new task
const addTask = () => {
  if (newTaskInput.value.trim() !== '') {
    tasks.value.push(newTaskInput.value)
    newTaskInput.value = '' // Clear the box after adding
  }
}

// Function to delete a task using its index
const deleteTask = (index) => {
  tasks.value.splice(index, 1)
}

// Function to increase the counter
const increaseCount = () => {
  count.value++
}
</script>

<template>
  <div id="app">
    <!-- Header -->
    <h1 class="title">TaskBuddy</h1>

    <!-- Input Section -->
    <div class="input-group">
      <input 
        v-model="newTaskInput" 
        class="input-field" 
        type="text" 
        placeholder="New Task"
        @keyup.enter="addTask"
      >
      <button @click="addTask" class="btn-add">Add Task</button>
    </div>

    <!-- Task List -->
    <div class="task-list">
      <div v-for="(task, index) in tasks" :key="index" class="task-item">
        <span class="task-text">{{ task }}</span>
        <div class="task-actions">
          <span class="btn-complete">Complete</span>
          <span @click="deleteTask(index)" class="btn-delete">Delete</span>
        </div>
      </div>
    </div>

    <!-- Counter Section -->
    <div class="counter-section">
      <p class="count-text">Count: {{ count }}</p>
      <button @click="increaseCount" class="btn-increase">Increase +</button>
    </div>
  </div>
</template>

<style scoped>
/* Scoped styles are handled in style.css for better clarity or can be added here if needed. */
</style>
