<script setup>
defineProps({
  task: {
    type: Object,
    required: true
  }
})

const priorityClasses = {
  Low: 'bg-green-50 text-green-700',
  Medium: 'bg-yellow-50 text-yellow-700',
  High: 'bg-red-50 text-red-700'
}

const statusClasses = {
  Pending: 'bg-orange-50 text-orange-700',
  'In Progress': 'bg-blue-50 text-blue-700',
  Completed: 'bg-green-50 text-green-700'
}
</script>

<template>
  <div class="rounded-xl border border-gray-200 bg-white p-5 shadow-sm transition hover:shadow-md">

    <!-- Task Title and Status -->
    <div class="flex flex-wrap items-start justify-between gap-3">

      <div>
        <h3 class="text-lg font-semibold text-gray-800">
          {{ task.title }}
        </h3>

        <p class="mt-2 text-sm leading-6 text-gray-500">
          {{ task.description }}
        </p>
      </div>

      <!-- Status -->
      <span
        :class="statusClasses[task.status]"
        class="rounded-full px-3 py-1 text-xs font-semibold"
      >
        {{ task.status }}
      </span>

    </div>

    <!-- Task Information -->
    <div class="mt-5 flex flex-wrap items-center justify-between gap-3 border-t border-gray-100 pt-4">

      <!-- Due Date -->
      <div>
        <p class="text-xs text-gray-400">
          Due Date
        </p>

        <p class="mt-1 text-sm font-medium text-gray-700">
          {{ task.dueDate }}
        </p>
      </div>

      <!-- Priority -->
      <div>
        <p class="text-xs text-gray-400">
          Priority
        </p>

        <span
          :class="priorityClasses[task.priority]"
          class="mt-1 inline-block rounded-full px-3 py-1 text-xs font-semibold"
        >
          {{ task.priority }}
        </span>
      </div>

    </div>

  </div>
</template>