<template>
  <div class="space-y-6">
    <h4 class="text-lg font-semibold text-gray-800">Tùy Chọn Chỉnh Sửa</h4>
    
    <!-- Style Selection -->
    <div class="card">
      <h5 class="font-semibold text-gray-800 mb-3">Phong Cách Ảnh</h5>
      <div class="grid grid-cols-2 gap-3">
        <button 
          v-for="style in photoStyles" 
          :key="style.id"
          @click="$emit('style-selected', style.id)"
          :class="[
            'style-button',
            selectedStyle === style.id ? 'active' : 'style-button-inactive'
          ]"
        >
          <div class="text-center">
            <div class="text-2xl mb-2">{{ style.icon }}</div>
            <div class="text-sm font-medium">{{ style.name }}</div>
          </div>
        </button>
      </div>
    </div>

    <!-- Color Adjustments -->
    <div class="card">
      <h5 class="font-semibold text-gray-800 mb-3">Điều Chỉnh Màu Sắc</h5>
      <div class="space-y-4">
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            <BsSun class="w-4 h-4 inline mr-2" />
            Độ Sáng
          </label>
          <input 
            type="range" 
            min="0" 
            max="200" 
            :value="adjustments.brightness"
            @input="$emit('adjustment-changed', 'brightness', $event.target.value)"
            class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer slider"
          />
          <div class="text-sm text-gray-600 text-center">{{ adjustments.brightness }}%</div>
        </div>
        
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            <BsBrightnessHigh class="w-4 h-4 inline mr-2" />
            Độ Tương Phản
          </label>
          <input 
            type="range" 
            min="0" 
            max="200" 
            :value="adjustments.contrast"
            @input="$emit('adjustment-changed', 'contrast', $event.target.value)"
            class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer slider"
          />
          <div class="text-sm text-gray-600 text-center">{{ adjustments.contrast }}%</div>
        </div>

        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            <BsPalette class="w-4 h-4 inline mr-2" />
            Độ Bão Hòa
          </label>
          <input 
            type="range" 
            min="0" 
            max="200" 
            :value="adjustments.saturation"
            @input="$emit('adjustment-changed', 'saturation', $event.target.value)"
            class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer slider"
          />
          <div class="text-sm text-gray-600 text-center">{{ adjustments.saturation }}%</div>
        </div>
      </div>
    </div>

    <!-- Wedding Theme -->
    <div class="card">
      <h5 class="font-semibold text-gray-800 mb-3">Chủ Đề Cưới</h5>
      <div class="grid grid-cols-3 gap-2">
        <button 
          v-for="theme in weddingThemes" 
          :key="theme.id"
          @click="$emit('theme-selected', theme.id)"
          :class="[
            'theme-button',
            selectedTheme === theme.id ? 'active' : 'theme-button-inactive'
          ]"
        >
          {{ theme.name }}
        </button>
      </div>
    </div>

    <!-- Generate Button -->
    <button 
      @click="$emit('generate')"
      :disabled="isGenerating"
      class="w-full btn-primary text-lg py-3 disabled:opacity-50 disabled:cursor-not-allowed"
    >
      <span v-if="isGenerating" class="flex items-center justify-center">
        <BsArrowClockwise class="animate-spin -ml-1 mr-3 h-5 w-5 text-white" />
        Đang xử lý...
      </span>
      <span v-else>
        <BsStars class="w-5 h-5 mr-2 inline" />
        Tạo Ảnh Cưới
      </span>
    </button>
  </div>
</template>

<script setup>
import { 
  BsSun, 
  BsBrightnessHigh, 
  BsPalette, 
  BsArrowClockwise, 
  BsStars 
} from '@kalimahapps/vue-icons'

const props = defineProps({
  selectedStyle: {
    type: String,
    default: 'romantic'
  },
  selectedTheme: {
    type: String,
    default: 'classic'
  },
  adjustments: {
    type: Object,
    default: () => ({
      brightness: 100,
      contrast: 100,
      saturation: 100
    })
  },
  isGenerating: {
    type: Boolean,
    default: false
  },
  photoStyles: {
    type: Array,
    default: () => []
  },
  weddingThemes: {
    type: Array,
    default: () => []
  }
})

defineEmits([
  'style-selected', 
  'theme-selected', 
  'adjustment-changed', 
  'generate'
])
</script>
