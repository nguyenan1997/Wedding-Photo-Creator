<template>
  <div class="space-y-4">
    <h4 class="text-lg font-semibold text-gray-800">Xem Trước</h4>
    <div class="space-y-4">
      <div 
        v-for="(image, index) in images" 
        :key="index"
        class="relative group"
      >
        <img 
          :src="image.preview" 
          :alt="`Image ${index + 1}`"
          class="w-full h-64 object-cover rounded-lg shadow-md"
        />
        <button 
          @click="$emit('remove-image', index)"
          class="absolute top-2 right-2 bg-red-500 text-white rounded-full w-8 h-8 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity"
        >
          <BsX class="w-5 h-5" />
        </button>
        <div class="mt-2 text-sm text-gray-600">
          {{ image.file.name }} ({{ formatFileSize(image.file.size) }})
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { BsX } from '@kalimahapps/vue-icons'

defineProps({
  images: {
    type: Array,
    default: () => []
  }
})

defineEmits(['remove-image'])

const formatFileSize = (bytes) => {
  if (bytes === 0) return '0 Bytes'
  const k = 1024
  const sizes = ['Bytes', 'KB', 'MB', 'GB']
  const i = Math.floor(Math.log(bytes) / Math.log(k))
  return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i]
}
</script>
