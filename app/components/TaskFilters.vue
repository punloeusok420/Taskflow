<script setup>
defineProps({
  searchQuery: {
    type: String,
    default: ''
  },
  selectedStatus: {
    type: String,
    default: 'All'
  },
  selectedPriority: {
    type: String,
    default: 'All'
  }
})

const emit = defineEmits([
  'update:searchQuery',
  'update:selectedStatus',
  'update:selectedPriority'
])
</script>

<template>
  <div class="rounded-xl border border-gray-200 bg-white p-5">

    <div class="mb-4">
      <h3 class="font-semibold text-gray-800">
        Search & Filters
      </h3>

      <p class="mt-1 text-sm text-gray-500">
        Find your tasks quickly.
      </p>
    </div>

    <div class="grid grid-cols-1 gap-4 md:grid-cols-3">

      <!-- Search -->
      <div>
        <label class="mb-2 block text-sm font-medium text-gray-700">
          Search Tasks
        </label>

        <input
          :value="searchQuery"
          @input="emit('update:searchQuery', $event.target.value)"
          type="search"
          placeholder="Search by task title..."
          class="w-full rounded-lg border border-gray-200 px-4 py-2.5 outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-100"
        />
      </div>

      <!-- Status Filter -->
      <div>
        <label class="mb-2 block text-sm font-medium text-gray-700">
          Filter by Status
        </label>

        <select
          :value="selectedStatus"
          @change="emit('update:selectedStatus', $event.target.value)"
          class="w-full rounded-lg border border-gray-200 bg-white px-4 py-2.5 outline-none focus:border-blue-500"
        >
          <option value="All">All Statuses</option>
          <option value="Pending">Pending</option>
          <option value="In Progress">In Progress</option>
          <option value="Completed">Completed</option>
        </select>
      </div>

      <!-- Priority Filter -->
      <div>
        <label class="mb-2 block text-sm font-medium text-gray-700">
          Filter by Priority
        </label>

        <select
          :value="selectedPriority"
          @change="emit('update:selectedPriority', $event.target.value)"
          class="w-full rounded-lg border border-gray-200 bg-white px-4 py-2.5 outline-none focus:border-blue-500"
        >
          <option value="All">All Priorities</option>
          <option value="Low">Low</option>
          <option value="Medium">Medium</option>
          <option value="High">High</option>
        </select>
      </div>

    </div>

  </div>
</template>