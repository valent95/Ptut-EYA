<template>
  <div 
    :class="[
      'p-6 rounded-[24px] shadow-sm transition-all duration-300 relative overflow-hidden group',
      variant === 'primary' ? 'bg-[#2f0d73] text-white shadow-purple-900/10' : 
      variant === 'danger' ? 'bg-[#fff5f5] border border-red-100' : 
      'bg-white border border-[#e4e0eb66]'
    ]"
  >
    <div class="relative z-10">
      <div class="flex justify-between items-start mb-4">
        <span 
          :class="[
            'text-sm font-medium',
            variant === 'primary' ? 'opacity-80' : 'text-[#5f527a]'
          ]"
        >
          {{ title }}
        </span>
        
        <div 
          :class="[
            'p-2 rounded-lg',
            variant === 'primary' ? 'bg-white/10 text-white' : 
            variant === 'danger' ? 'bg-white text-red-400' : 
            'bg-[#f8f7fa] text-[#2f0d73]'
          ]"
        >
          <component :is="icon" class="h-5 w-5" />
        </div>
      </div>

      <div 
        :class="[
          'text-3xl font-bold mb-1',
          variant === 'primary' ? '' : 'text-[#1c0845]'
        ]"
      >
        {{ value }}
      </div>
      
      <p 
        :class="[
          'text-[10px] font-medium mb-3',
          variant === 'primary' ? 'opacity-70' : 'text-[#5f527a]'
        ]"
      >
        {{ subtext }}
      </p>

      <div 
        v-if="trendValue" 
        :class="[
          'flex items-center gap-1 text-xs font-bold',
          variant === 'primary' ? 'text-emerald-400' : 
          variant === 'danger' ? 'text-red-500' : 'text-emerald-500'
        ]"
      >
        <TrendingUp v-if="!isTrendDown" class="h-3 w-3" />
        <TrendingDown v-else class="h-3 w-3" />
        
        <span>
          {{ trendValue }} 
          <span 
            :class="[
              'font-normal',
              variant === 'primary' ? 'opacity-70 text-white' : 'text-[#5f527a]'
            ]"
          >
            {{ trendLabel }}
          </span>
        </span>
      </div>
    </div>

    <div 
      v-if="variant === 'primary'" 
      class="absolute -right-4 -bottom-4 w-24 h-24 bg-white/5 rounded-full group-hover:scale-125 transition-transform"
    ></div>
  </div>
</template>

<script setup>
import { TrendingUp, TrendingDown } from "lucide-vue-next";

defineProps({
  title: String,
  value: [String, Number],
  subtext: String,
  icon: Object, // Composant Lucide
  variant: {
    type: String,
    default: 'white' // 'primary', 'white', 'danger'
  },
  trendValue: String,
  trendLabel: String,
  isTrendDown: {
    type: Boolean,
    default: false
  }
});
</script>