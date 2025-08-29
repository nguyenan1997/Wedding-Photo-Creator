<script setup>
import { ref, reactive } from 'vue'
import Header from './components/Header.vue'
import UploadSection from './components/UploadSection.vue'
import ImagePreview from './components/ImagePreview.vue'
import EditingPanel from './components/EditingPanel.vue'
import ResultsSection from './components/ResultsSection.vue'

// Reactive data
const selectedImages = ref([])
const selectedStyle = ref('romantic')
const selectedTheme = ref('classic')
const isGenerating = ref(false)
const generatedImages = ref([])

const adjustments = reactive({
  brightness: 100,
  contrast: 100,
  saturation: 100
})

// Photo styles
const photoStyles = [
  { id: 'romantic', name: 'Lãng Mạn', icon: '💕' },
  { id: 'vintage', name: 'Cổ Điển', icon: '📷' },
  { id: 'modern', name: 'Hiện Đại', icon: '✨' },
  { id: 'artistic', name: 'Nghệ Thuật', icon: '🎨' }
]

// Wedding themes
const weddingThemes = [
  { id: 'classic', name: 'Cổ Điển' },
  { id: 'elegant', name: 'Sang Trọng' },
  { id: 'rustic', name: 'Đồng Quê' },
  { id: 'beach', name: 'Biển' },
  { id: 'garden', name: 'Vườn' },
  { id: 'urban', name: 'Đô Thị' }
]

// Methods
const processFiles = (files) => {
  files.forEach(file => {
    if (file.type.startsWith('image/') && file.size <= 10 * 1024 * 1024) {
      const reader = new FileReader()
      reader.onload = (e) => {
        selectedImages.value.push({
          file: file,
          preview: e.target.result
        })
      }
      reader.readAsDataURL(file)
    }
  })
}

const removeImage = (index) => {
  selectedImages.value.splice(index, 1)
}

const updateAdjustment = (type, value) => {
  adjustments[type] = parseInt(value)
}

const generateWeddingPhotos = async () => {
  if (selectedImages.value.length === 0) return
  
  isGenerating.value = true
  
  // Simulate API call
  await new Promise(resolve => setTimeout(resolve, 3000))
  
  // Mock generated images
  generatedImages.value = [
    {
      url: 'https://images.unsplash.com/photo-1519741497674-611481863552?w=400&h=300&fit=crop',
      style: 'Lãng Mạn'
    },
    {
      url: 'https://images.unsplash.com/photo-1511285560929-80b456fea0bc?w=400&h=300&fit=crop',
      style: 'Cổ Điển'
    },
    {
      url: 'https://images.unsplash.com/photo-1519225421980-715cb0215aed?w=400&h=300&fit=crop',
      style: 'Hiện Đại'
    }
  ]
  
  isGenerating.value = false
}

const downloadImage = (image) => {
  // Implement download functionality
  console.log('Downloading:', image)
}

const shareImage = (image) => {
  // Implement share functionality
  console.log('Sharing:', image)
}
</script>

<template>
  <div id="app" class="min-h-screen bg-gradient-to-br from-pink-50 via-red-50 to-orange-50">
    <!-- Header Component -->
    <Header />

    <main class="max-w-7xl mx-auto py-8 px-4 sm:px-6 lg:px-8">
      <!-- Upload Section Component -->
      <UploadSection @files-selected="processFiles" />

      <!-- Image Preview & Editor -->
      <div v-if="selectedImages.length > 0" class="mb-8">
        <h3 class="text-2xl font-bold text-gray-900 mb-6">Chỉnh Sửa Ảnh</h3>
        
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
          <!-- Image Preview Component -->
          <ImagePreview 
            :images="selectedImages" 
            @remove-image="removeImage" 
          />

          <!-- Editing Panel Component -->
          <EditingPanel 
            :selected-style="selectedStyle"
            :selected-theme="selectedTheme"
            :adjustments="adjustments"
            :is-generating="isGenerating"
            :photo-styles="photoStyles"
            :wedding-themes="weddingThemes"
            @style-selected="selectedStyle = $event"
            @theme-selected="selectedTheme = $event"
            @adjustment-changed="updateAdjustment"
            @generate="generateWeddingPhotos"
          />
        </div>
      </div>

      <!-- Results Section Component -->
      <ResultsSection 
        :generated-images="generatedImages"
        @download="downloadImage"
        @share="shareImage"
      />
    </main>
  </div>
</template>

<style scoped>
.upload-area {
  border: 2px dashed #d1d5db;
  border-radius: 0.75rem;
  padding: 3rem;
  text-align: center;
  cursor: pointer;
  transition: all 0.2s;
}

.upload-area:hover {
  border-color: #f9a8d4;
  background-color: #fdf2f8;
}

.slider::-webkit-slider-thumb {
  appearance: none;
  width: 1.5rem;
  height: 1.5rem;
  background-color: #ec4899;
  border-radius: 50%;
  cursor: pointer;
}

.slider::-moz-range-thumb {
  width: 1.5rem;
  height: 1.5rem;
  background-color: #ec4899;
  border-radius: 50%;
  cursor: pointer;
  border: 0;
}
</style>
