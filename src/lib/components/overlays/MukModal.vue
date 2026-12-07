<template>
   <Teleport to="body">
      <transition name="modal-fade">
         <div class="muk-modal-backdrop" v-if="open" @click="close">
            <div class="muk-modal" role="dialog" aria-modal="true" :class="`muk-modal--${variant}`" @click.stop>
               <div class="muk-modal__header" v-if="title">
                  <muk-text type="muk-subheading" :variant="variant">{{ title }}</muk-text>
               </div>
               <div class="muk-modal__content" v-if="$slots.content">
                  <slot name="content"></slot>
               </div>
               <div class="muk-modal__footer" v-if="$slots.actions">
                  <slot name="actions"></slot>
               </div>
            </div>
         </div>
      </transition>
   </Teleport>
</template>

<script setup lang="ts">
import MukText from '../typography/MukText.vue';
import { onUnmounted, Teleport, Transition, watch } from 'vue';
import type { UIVariant } from '@/lib/types/ui.types.ts';

const props = withDefaults(defineProps<{
   open: boolean
   title?: string
   variant?: UIVariant
}>(), {
   variant: 'secondary'
})

const emit = defineEmits<{
   (e: 'update:open', value: boolean): void
}>()

const close = () => {
   emit('update:open', false)
}

defineSlots<{
   content?: (props: {}) => any
   actions?: (props: {}) => any
}>()


function handleKeydown(e: KeyboardEvent) {
   if (e.key === 'Escape') {
      close()
   }
}

watch(
   () => props.open,
   (isOpen) => {
      if (isOpen) {
         window.addEventListener('keydown', handleKeydown)
      } else {
         window.removeEventListener('keydown', handleKeydown)
      }
   },
   { immediate: true }
)

onUnmounted(() => {
   window.removeEventListener('keydown', handleKeydown)
})
</script>
