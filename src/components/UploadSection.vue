<template>
  <div class="mb-8">
    <div class="text-center mb-8">
      <h2 class="text-3xl font-bold text-gray-900 mb-4">
        Tạo Ảnh Cưới Đẹp Mắt
      </h2>
      <p class="text-xl text-gray-600 max-w-2xl mx-auto">
        Upload ảnh của bạn và để AI giúp tạo ra những bức ảnh cưới tuyệt vời
      </p>
    </div>

    <!-- Upload Area -->
    <div 
      class="upload-area"
      :class="{ 'border-pink-400 bg-pink-50': isDragOver }"
      @drop="handleDrop"
      @dragover.prevent="isDragOver = true"
      @dragleave.prevent="isDragOver = false"
      @click="triggerFileInput"
    >
      <input
        ref="fileInput"
        type="file"
        accept="image/*"
        multiple
        class="hidden"
        @change="handleFileSelect"
      />
      
      <div class="text-center">
        <div class="text-pink-500 mb-4">
          <BsCloudArrowUp class="w-16 h-16 mx-auto" />
        </div>
        <h3 class="text-xl font-semibold text-gray-900 mb-2">
          Kéo thả ảnh vào đây hoặc click để chọn
        </h3>
        <p class="text-gray-600 mb-4">
          Hỗ trợ: JPG, PNG, GIF (Tối đa 10MB mỗi ảnh)
        </p>
        <button class="btn-primary">
          <BsFolder2Open class="w-4 h-4 mr-2 inline" />
          Chọn Ảnh
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { BsCloudArrowUp, BsFolder2Open } from '@kalimahapps/vue-icons'

const emit = defineEmits(['files-selected'])

const fileInput = ref(null)
const isDragOver = ref(false)

const triggerFileInput = () => {
  fileInput.value.click()
}

const handleFileSelect = (event) => {
  const files = Array.from(event.target.files)
  emit('files-selected', files)
}

const handleDrop = (event) => {
  event.preventDefault()
  isDragOver.value = false
  const files = Array.from(event.dataTransfer.files)
  emit('files-selected', files)
}
</script>
