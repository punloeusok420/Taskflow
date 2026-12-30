<script setup>
defineProps({
  tasks: {
    type: Array,
    required: true
  }
})
</script>

<template>
  <div>

    <!-- Display Tasks -->
    <div
  v-if="tasks.length > 0"
  class="grid grid-cols-1 gap-5 xl:grid-cols-2"
>

      <TaskCard
        v-for="task in tasks"
        :key="task.id"
        :task="task"
      />

    </div>

    <!-- No Results -->
    <div
      v-else
      class="rounded-xl border border-gray-200 bg-white p-12 text-center"
    >
      <div class="mb-3 text-4xl">
        🔍
      </div>

      <h3 class="font-semibold text-gray-800">
        No tasks found
      </h3>

      <p class="mt-2 text-sm text-gray-500">
        Try changing your search or filters.
      </p>
    </div>

  </div>
</template>