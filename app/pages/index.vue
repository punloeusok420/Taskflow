<script setup>
import { ref, computed } from 'vue'
import { useState } from '#app'
import { sampleTasks } from '../data/tasks.js'

const tasks = useState('taskflow-tasks', () => [...sampleTasks])

// Search and filter states
const searchQuery = ref('')
const selectedStatus = ref('All')
const selectedPriority = ref('All')

// Dashboard summary
const totalTasks = computed(() => tasks.value.length)

const completedTasks = computed(() =>
  tasks.value.filter(task => task.status === 'Completed').length
)

const pendingTasks = computed(() =>
  tasks.value.filter(task => task.status === 'Pending').length
)

// Search and filter tasks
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

          <!-- Welcome Section -->
          <section class="mb-8">
            <h1 class="text-3xl font-bold text-gray-800">
              Welcome back! 👋
            </h1>

            <p class="mt-2 text-gray-500">
              Here is an overview of your tasks today.
            </p>
          </section>

          <!-- Summary Cards -->
          <section>
            <h2 class="mb-5 text-xl font-semibold text-gray-800">
              Overview
            </h2>

            <div class="grid grid-cols-1 gap-6 sm:grid-cols-2 xl:grid-cols-3">

              <SummaryCard
                title="Total Tasks"
                :count="totalTasks"
                description="All tasks in your workspace"
                icon="📋"
                icon-bg="bg-blue-50"
                icon-color="text-blue-600"
              />

              <SummaryCard
                title="Completed Tasks"
                :count="completedTasks"
                description="Tasks you have completed"
                icon="✅"
                icon-bg="bg-green-50"
                icon-color="text-green-600"
              />

              <SummaryCard
                title="Pending Tasks"
                :count="pendingTasks"
                description="Tasks waiting to be completed"
                icon="⏳"
                icon-bg="bg-orange-50"
                icon-color="text-orange-600"
              />

            </div>
          </section>

          <!-- Task List Section -->
          <section class="mt-10">

            <div class="mb-5">
              <h2 class="text-xl font-semibold text-gray-800">
                My Tasks
              </h2>

              <p class="mt-1 text-sm text-gray-500">
                Manage and monitor your daily activities.
              </p>
            </div>

            <!-- Search and Filters -->
            <div class="mb-6">
              <TaskFilters
                v-model:searchQuery="searchQuery"
                v-model:selectedStatus="selectedStatus"
                v-model:selectedPriority="selectedPriority"
              />
            </div>

            <!-- Task Count -->
            <div class="mb-4 text-sm text-gray-500">
              Showing {{ filteredTasks.length }} of {{ totalTasks }} tasks
            </div>

            <!-- Display Tasks -->
            <TaskList
              :tasks="filteredTasks"
              @update-status="updateTaskStatus"
            />

          </section>

          <!-- Footer -->
          <footer class="mt-10 border-t border-gray-200 py-6 text-center text-sm text-gray-500">
            © 2026 TaskFlow. All rights reserved.
          </footer>

        </div>

      </main>
    </div>

  </div>
</template>