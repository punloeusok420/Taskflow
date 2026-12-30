<script setup>
import { ref } from 'vue'
import { useState } from '#app'
import { sampleTasks } from '../data/tasks.js'

// Shared task data
const tasks = useState('taskflow-tasks', () => [...sampleTasks])

// Form data
const form = ref({
  title: '',
  description: '',
  dueDate: '',
  priority: '',
  status: 'Pending'
})

// Validation errors
const errors = ref({})

// Success message
const successMessage = ref('')

// Add new task
function addTask() {
  errors.value = {}
  successMessage.value = ''

  // Validate required fields
  if (!form.value.title.trim()) {
    errors.value.title = 'Task title is required.'
  }

  if (!form.value.dueDate) {
    errors.value.dueDate = 'Due date is required.'
  }

  if (!form.value.priority) {
    errors.value.priority = 'Please select a priority.'
  }

  // Stop if validation fails
  if (Object.keys(errors.value).length > 0) {
    return
  }

  // Create new task
  const newTask = {
    id: Date.now(),
    title: form.value.title.trim(),
    description: form.value.description.trim(),
    dueDate: form.value.dueDate,
    priority: form.value.priority,
    status: form.value.status
  }

  // Add to shared task array
  tasks.value.unshift(newTask)

  // Reset form
  form.value = {
    title: '',
    description: '',
    dueDate: '',
    priority: '',
    status: 'Pending'
  }

  successMessage.value = 'Your task has been added successfully!'
}
</script>

<template>
  <div class="min-h-screen bg-gray-50">

    <AppHeader />

    <div class="flex flex-col md:flex-row">

      <AppSidebar />

      <main class="min-w-0 flex-1 p-6 lg:p-8">

        <div class="mx-auto max-w-3xl">

          <!-- Page Heading -->
          <div class="mb-8">
            <h1 class="text-3xl font-bold text-gray-800">
              Add New Task
            </h1>

            <p class="mt-2 text-gray-500">
              Create a new task and organize your activities.
            </p>
          </div>

          <!-- Success Message -->
          <div
            v-if="successMessage"
            class="mb-6 rounded-lg border border-green-200 bg-green-50 p-4 text-green-700"
          >
            ✅ {{ successMessage }}

            <NuxtLink
              to="/tasks"
              class="ml-2 font-semibold underline"
            >
              View Tasks
            </NuxtLink>
          </div>

          <!-- Add Task Form -->
          <form
            @submit.prevent="addTask"
            class="rounded-2xl border border-gray-200 bg-white p-6 shadow-sm"
          >

            <!-- Task Title -->
            <div class="mb-5">
              <label class="mb-2 block text-sm font-semibold text-gray-700">
                Task Title *
              </label>

              <input
                v-model="form.title"
                type="text"
                placeholder="Enter task title"
                class="w-full rounded-lg border border-gray-200 px-4 py-3 outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-100"
              />

              <p v-if="errors.title" class="mt-2 text-sm text-red-500">
                {{ errors.title }}
              </p>
            </div>

            <!-- Description -->
            <div class="mb-5">
              <label class="mb-2 block text-sm font-semibold text-gray-700">
                Task Description
              </label>

              <textarea
                v-model="form.description"
                rows="4"
                placeholder="Describe your task..."
                class="w-full rounded-lg border border-gray-200 px-4 py-3 outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-100"
              ></textarea>
            </div>

            <!-- Due Date -->
            <div class="mb-5">
              <label class="mb-2 block text-sm font-semibold text-gray-700">
                Due Date *
              </label>

              <input
                v-model="form.dueDate"
                type="date"
                class="w-full rounded-lg border border-gray-200 px-4 py-3 outline-none focus:border-blue-500"
              />

              <p v-if="errors.dueDate" class="mt-2 text-sm text-red-500">
                {{ errors.dueDate }}
              </p>
            </div>

            <!-- Priority -->
            <div class="mb-5">
              <label class="mb-2 block text-sm font-semibold text-gray-700">
                Priority *
              </label>

              <select
                v-model="form.priority"
                class="w-full rounded-lg border border-gray-200 bg-white px-4 py-3 outline-none focus:border-blue-500"
              >
                <option value="" disabled>Select priority</option>
                <option value="Low">Low</option>
                <option value="Medium">Medium</option>
                <option value="High">High</option>
              </select>

              <p v-if="errors.priority" class="mt-2 text-sm text-red-500">
                {{ errors.priority }}
              </p>
            </div>

            <!-- Status -->
            <div class="mb-7">
              <label class="mb-2 block text-sm font-semibold text-gray-700">
                Task Status
              </label>

              <select
                v-model="form.status"
                class="w-full rounded-lg border border-gray-200 bg-white px-4 py-3 outline-none focus:border-blue-500"
              >
                <option value="Pending">Pending</option>
                <option value="In Progress">In Progress</option>
                <option value="Completed">Completed</option>
              </select>
            </div>

            <!-- Buttons -->
            <div class="flex flex-wrap justify-end gap-3">

              <NuxtLink
                to="/"
                class="rounded-lg border border-gray-300 px-5 py-3 font-medium text-gray-600 hover:bg-gray-50"
              >
                Cancel
              </NuxtLink>

              <button
                type="submit"
                class="rounded-lg bg-blue-600 px-6 py-3 font-semibold text-white transition hover:bg-blue-700"
              >
                + Add Task
              </button>

            </div>

          </form>

        </div>

      </main>

    </div>
  </div>
</template>