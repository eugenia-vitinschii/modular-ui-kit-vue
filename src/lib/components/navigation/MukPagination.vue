<template>
   <div class="muk-pagination">
      <muk-icon-button :disabled="page <= 1" @click="$emit('change', page - 1)" aria-label="Previous page">
         <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960" aria-hidden="true">
            <path d="M400-80 0-480l400-400 71 71-329 329 329 329-71 71Z" />
         </svg>
      </muk-icon-button>
      <div class="muk-pagination__desktop">
         <muk-icon-button :aria-current="item === page ? 'page' : undefined" v-for="(item, idx) in pages"
            :key="typeof item === 'number' ? `page-${item}` : `dots-${idx}`" :disabled="item === '...'"
            :class="{ 'is-active': item === page }" @click="typeof item === 'number' && $emit('change', item)">
            <muk-text>{{ item }}</muk-text>
         </muk-icon-button>
      </div>
      <div class="muk-pagination__mobile">
         <muk-text>{{ page }} / {{ totalPages }}</muk-text>
      </div>
      <muk-icon-button :disabled="totalPages <= 1 || page >= totalPages" @click="$emit('change', page + 1)"
         aria-label="Next page">
         <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960" aria-hidden="true">
            <path d="m321-80-71-71 329-329-329-329 71-71 400 400L321-80Z" />
         </svg>
      </muk-icon-button>
   </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';
import MukIconButton from '../buttons/MukIconButton.vue';
import MukText from '../typography/MukText.vue';

const props = defineProps<{
   page: number
   totalPages: number
}>()

const emit = defineEmits<{
   (e: 'change', page: number): void
}>()

defineSlots<Record<string, never>>()

const pages = computed(() => {
   const total = props.totalPages
   const current = props.page
   const pageSize = 5 //amout of pages for one line

   const startPage = Math.floor((current - 1) / pageSize) * pageSize + 1
   const endPage = Math.min(total, startPage + pageSize - 1)

   const range: (number | string)[] = []

   if (startPage > 1) { // add ... after pageSize
      range.push(1)
      if (startPage > 2) {
         range.push('...')
      }
   }

   for (let i = startPage; i <= endPage; i++) {
      range.push(i) //show current page numbers
   }

   if (endPage < total) {// add ... before pageSize
      if (endPage < total - 1) {
         range.push('...')
      }
      range.push(total)
   }
   return range
})
</script>
