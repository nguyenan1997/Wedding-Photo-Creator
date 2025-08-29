<template>
  <nav class="bg-white/80 backdrop-blur-md shadow-lg border-b border-pink-200 sticky top-0 z-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between h-16">
        <div class="flex items-center">
          <div class="text-pink-600 mr-3">
            <BsImage class="w-8 h-8" />
          </div>
          <h1 class="text-2xl font-bold text-gray-900">Wedding Photo Creator</h1>
        </div>
        <div class="flex items-center space-x-4">
          <button class="btn-primary">
            <BsQuestionCircle class="w-4 h-4 mr-2 inline" />
            Help
          </button>
        </div>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { BsImage, BsQuestionCircle } from '@kalimahapps/vue-icons'
</script>
