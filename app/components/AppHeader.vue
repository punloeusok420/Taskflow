<template>
  <header class="w-full border-b border-gray-200 bg-white">
    <div class="flex items-center justify-between px-6 py-4">

      <div class="flex items-center gap-3">
        <div class="flex h-10 w-10 items-center justify-center rounded-xl bg-blue-600 text-xl font-bold text-white">
          T
        </div>

        <h1 class="text-2xl font-bold text-gray-800">
          TaskFlow
        </h1>
      </div>

      <input
        type="text"
        placeholder="Search your tasks..."
        class="w-80 rounded-lg border border-gray-200 bg-gray-50 px-4 py-2"
      />

      <div class="flex items-center gap-3">
        <span class="font-semibold text-gray-800">My Account</span>
        <div class="flex h-10 w-10 items-center justify-center rounded-full bg-blue-100 font-bold text-blue-600">
          P
        </div>
      </div>

    </div>
  </header>
</template>