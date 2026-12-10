<template>
   <div class="muk-chart">
      <div v-if="title" class="muk-chart__header">
         <muk-text variant="muted" type="muk-subheading">{{ title }}</muk-text>
      </div>
      <div v-if="loading" class="muk-chart__loading" :style="{ height: resolvedHeight }">
         <muk-skeleton width="100%" height="100%" />
      </div>
      <div v-else-if="isEmpty" class="muk-chart__empty" :style="{ height: resolvedHeight }">
         <muk-empty-state height="100%" width="100%" :title="emptyTitle" :description="emptyDescription" />
      </div>
      <div v-else class="muk-chart__wrapper" :style="{ height: resolvedHeight }">
         <canvas ref="canvasRef"></canvas>
      </div>
   </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, watch, onUnmounted, nextTick } from 'vue'
import { Chart, registerables, type ChartData, type ChartOptions, type ChartType } from 'chart.js';
import MukText from '../typography/MukText.vue';
import MukSkeleton from '../feedback/MukSkeleton.vue';
import MukEmptyState from '../feedback/MukEmptyState.vue';

Chart.register(...registerables)

interface Props {
   title?: string
   loading?: boolean
   height?: string
   emptyTitle?: string
   emptyDescription?: string
   type?: ChartType
   data: ChartData | null
   options?: ChartOptions
}

const props = withDefaults(defineProps<Props>(), {
   loading: false,
   height: '300px',
   type: 'bar',
})

defineSlots<Record<string, never>>()

const canvasRef = ref<HTMLCanvasElement | null>(null)
let chartInstance: Chart | null = null
let activeType: ChartType | null = null
const resolvedHeight = computed(() =>
   typeof props.height === 'number' ? `${props.height}px` : props.height
)

const isEmpty = computed(() => {
   if (!props.data || !props.data.datasets || props.data.datasets.length === 0) return true
   return props.data.datasets.every((dataset) => !dataset.data || dataset.data.length === 0)
})

function buildOptions(): ChartOptions {
   const defaultOptions: ChartOptions = {
      responsive: true,
      maintainAspectRatio: false,
   }
   return { ...defaultOptions, ...props.options }
}

function initChart() {
   if (!canvasRef.value || !props.data || isEmpty.value) return

   destroyChart()

   chartInstance = new Chart(canvasRef.value, {
      type: props.type,
      data: props.data,
      options: buildOptions(),
   })
   activeType = props.type
}

function destroyChart() {
   if (chartInstance) {
      chartInstance.destroy()
      chartInstance = null
   }
}

onMounted(() => {
   if (!props.loading && !isEmpty.value) {
      initChart()
   }
})

watch(
   () => [props.loading, isEmpty.value],
   async () => {
      if (props.loading || isEmpty.value) {
         destroyChart()
         return
      }
      await nextTick()
      if (!chartInstance) {
         initChart()
      }
   }
)

watch(
   () => props.type,
   async () => {
      if (props.loading || isEmpty.value) return
      await nextTick()
      initChart()
   }
)

watch(
   () => props.data,
   async (newData) => {
      if (props.loading || isEmpty.value || !newData) {
         destroyChart()
         return
      }
      await nextTick()
      if (chartInstance && activeType === props.type) {
         chartInstance.data = newData
         chartInstance.update()
      } else {
         initChart()
      }
   },
   { deep: true }
)

watch(
   () => props.options,
   () => {
      if (!chartInstance || props.loading || isEmpty.value) return
      chartInstance.options = buildOptions()
      chartInstance.update()
   },
   { deep: true }
)

onUnmounted(() => {
   destroyChart()
})
</script>
