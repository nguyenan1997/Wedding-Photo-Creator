<template>
  <div v-if="generatedImages.length > 0" class="mb-8">
    <h3 class="text-2xl font-bold text-gray-900 mb-6">Kết Quả</h3>
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <div 
        v-for="(image, index) in generatedImages" 
        :key="index"
        class="card group"
      >
        <img 
          :src="image.url" 
          :alt="`Generated ${index + 1}`"
          class="w-full h-48 object-cover rounded-lg mb-4"
        />
        <div class="flex justify-between items-center">
          <span class="text-sm text-gray-600">{{ image.style }}</span>
          <div class="flex space-x-2">
            <button 
              @click="$emit('download', image)"
              class="text-blue-600 hover:text-blue-800 text-sm font-medium"
            >
              <BsDownload class="w-4 h-4 inline mr-1" />
              Tải xuống
            </button>
            <button 
              @click="$emit('share', image)"
              class="text-pink-600 hover:text-pink-800 text-sm font-medium"
            >
              <BsShare class="w-4 h-4 inline mr-1" />
              Chia sẻ
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { BsDownload, BsShare } from '@kalimahapps/vue-icons'

defineProps({
  generatedImages: {
    type: Array,
    default: () => []
  }
})

defineEmits(['download', 'share'])
</script>
