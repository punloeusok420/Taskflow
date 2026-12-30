<template>
<aside
  class="w-full shrink-0 border-b border-gray-200 bg-white p-5
  md:min-h-screen md:w-64 md:border-b-0 md:border-r"
>

    <p class="mb-5 text-xs font-semibold uppercase tracking-wider text-gray-400">
      Workspace
    </p>

    <nav class="flex flex-wrap gap-2 md:flex-col">

      <!-- Dashboard -->
      <NuxtLink
        to="/"
        exact-active-class="bg-blue-50 text-blue-600"
        class="flex items-center gap-3 rounded-lg px-4 py-3 font-medium text-gray-600 hover:bg-gray-100"
      >
        🏠 Dashboard
      </NuxtLink>

      <!-- My Tasks -->
      <NuxtLink
        to="/tasks"
        exact-active-class="bg-blue-50 text-blue-600"
        class="flex items-center gap-3 rounded-lg px-4 py-3 font-medium text-gray-600 hover:bg-gray-100"
      >
        📋 My Tasks
      </NuxtLink>

      <!-- Completed -->
      <NuxtLink
        to="/tasks?status=Completed"
        class="flex items-center gap-3 rounded-lg px-4 py-3 font-medium text-gray-600 hover:bg-gray-100"
      >
        ✅ Completed
      </NuxtLink>

      <!-- Pending -->
      <NuxtLink
        to="/tasks?status=Pending"
        class="flex items-center gap-3 rounded-lg px-4 py-3 font-medium text-gray-600 hover:bg-gray-100"
      >
        ⏳ Pending
      </NuxtLink>

      <!-- Add Task -->
      <NuxtLink
        to="/add-task"
        active-class="bg-blue-50 text-blue-600"
        class="flex items-center gap-3 rounded-lg px-4 py-3 font-medium text-gray-600 hover:bg-gray-100"
      >
        ➕ Add New Task
      </NuxtLink>

    </nav>

  </aside>
</template>