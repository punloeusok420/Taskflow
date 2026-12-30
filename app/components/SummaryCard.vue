<script setup>
defineProps({
  title: {
    type: String,
    required: true
  },
  count: {
    type: Number,
    required: true
  },
  description: {
    type: String,
    default: ''
  },
  icon: {
    type: String,
    required: true
  },
  iconBg: {
    type: String,
    default: 'bg-blue-50'
  },
  iconColor: {
    type: String,
    default: 'text-blue-600'
  }
})
</script>

<template>
  <div class="rounded-2xl border border-gray-200 bg-white p-6 shadow-sm">

    <div class="flex items-center justify-between">

      <!-- Card Information -->
      <div>
        <p class="text-sm font-medium text-gray-500">
          {{ title }}
        </p>

        <h2 class="mt-2 text-3xl font-bold text-gray-800">
          {{ count }}
        </h2>
      </div>

      <!-- Card Icon -->
      <div
        :class="[iconBg, iconColor]"
        class="flex h-12 w-12 items-center justify-center rounded-xl text-2xl"
      >
        {{ icon }}
      </div>

    </div>

    <p class="mt-4 text-sm text-gray-500">
      {{ description }}
    </p>

  </div>
</template>