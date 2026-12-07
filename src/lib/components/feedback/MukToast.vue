<template>
   <div class="muk-toast" :class="`muk-toast--${toast.variant}`" @mouseenter="pause" @mouseleave="resume">
      <div class="muk-toast__wrapper">
         <div class="muk-toast__message">
            <muk-text type="muk-body-text" :variant="toast.variant">{{ toast.message }}</muk-text>
         </div>
         <muk-icon-button @click="remove" :variant="toast.variant" aria-label="close toast">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 -960 960 960">
               <path
                  d="m256-200-56-56 224-224-224-224 56-56 224 224 224-224 56 56-224 224 224 224-56 56-224-224-224 224Z" />
            </svg>
         </muk-icon-button>
      </div>
      <div class="muk-toast__progress" :style="{ width: progress + '%' }"></div>
   </div>
</template>

<script setup lang="ts">
/* VUE */
import { ref, onMounted, onUnmounted } from 'vue';

/* Components */
import MukIconButton from '../buttons/MukIconButton.vue';
import MukText from '../typography/MukText.vue';

/* shared state */
import { useMukToast, type Toast } from './useMukToast.ts'

/* props */
const props = defineProps<{ toast: Toast }>()

/* remove toast */
const { removeToast } = useMukToast()

/* variables */
const progress = ref(100)
let interval: number | null = null
let remaining = props.toast.duration
let startTime = Date.now()


function remove() {
   if (interval) clearInterval(interval)
   removeToast(props.toast.id)
}


function tick() {
   const elapsed = Date.now() - startTime
   const timeLeft = Math.max(0, remaining - elapsed)

   progress.value = (timeLeft / props.toast.duration) * 100

   if (timeLeft <= 0) {
      remove()
   }
}

function pause() {
   if (interval) {
      clearInterval(interval)
      interval = null
   }

   remaining = Math.max(0, remaining - (Date.now() - startTime))
}


function resume() {
   if (interval) clearInterval(interval)
   startTime = Date.now()
   interval = window.setInterval(tick, 16)
}

onMounted(() => {
   resume()
})

onUnmounted(() => {
   if (interval) clearInterval(interval)
})
</script>
