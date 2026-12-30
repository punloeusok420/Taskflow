<script setup>
import { ref, computed, watch } from 'vue'
import { useState, useRoute } from '#app'
import { sampleTasks } from '../data/tasks.js'

// Shared task data
const tasks = useState('taskflow-tasks', () => [...sampleTasks])

const route = useRoute()

// Search and filters
const searchQuery = ref('')
const selectedStatus = ref(
  ['Pending', 'In Progress', 'Completed'].includes(route.query.status)
    ? route.query.status
    : 'All'
)

const selectedPriority = ref('All')

// Keep status filter synchronized with URL
watch(
  () => route.query.status,
  (status) => {
    selectedStatus.value =
      ['Pending', 'In Progress', 'Completed'].includes(status)
        ? status
        : 'All'
  }
)

// Filter tasks
const filteredTasks = computed(() => {
  return tasks.value.filter(task => {

    const matchesSearch = task.title
      .toLowerCase()
      .includes(searchQuery.value.toLowerCase().trim())

    const matchesStatus =
      selectedStatus.value === 'All' ||
      task.status === selectedStatus.value

    const matchesPriority =
      selectedPriority.value === 'All' ||
      task.priority === selectedPriority.value

    return matchesSearch && matchesStatus && matchesPriority

  })
})

// Update task status
function updateTaskStatus({ id, status }) {
  const task = tasks.value.find(task => task.id === id)

  if (task) {
    task.status = status
  }
}
</script>

<template>
  <div class="min-h-screen bg-gray-50">

    <AppHeader />

    <div class="flex flex-col md:flex-row">

      <AppSidebar />

      <main class="min-w-0 flex-1 p-6 lg:p-8">

        <div class="mx-auto max-w-7xl">

          <!-- Heading -->
          <div class="mb-8 flex flex-wrap items-center justify-between gap-4">

            <div>
              <h1 class="text-3xl font-bold text-gray-800">
                My Tasks
              </h1>

              <p class="mt-2 text-gray-500">
                View and manage all your tasks.
              </p>
            </div>

            <NuxtLink
              to="/add-task"
              class="rounded-lg bg-blue-600 px-5 py-3 font-semibold text-white hover:bg-blue-700"
            >
              + Add New Task
            </NuxtLink>

          </div>

          <!-- Filters -->
          <div class="mb-6">
            <TaskFilters
              v-model:searchQuery="searchQuery"
              v-model:selectedStatus="selectedStatus"
              v-model:selectedPriority="selectedPriority"
            />
          </div>

          <!-- Results -->
          <div class="mb-4 text-sm text-gray-500">
            Showing {{ filteredTasks.length }} of {{ tasks.length }} tasks
          </div>

          <!-- Task Cards -->
          <TaskList
            :tasks="filteredTasks"
            @update-status="updateTaskStatus"
          />

        </div>

      </main>

    </div>
  </div>
</template>