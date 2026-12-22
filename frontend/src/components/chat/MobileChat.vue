<script setup lang="ts">
import { computed, onBeforeUnmount, ref, watchEffect } from 'vue'
import { useElementSize } from '@vueuse/core'

defineProps<{ preview: string }>()
const emit = defineEmits<{ slide: [distance: number, dragging: boolean] }>()
const content = ref<HTMLElement>()
const { height: travel } = useElementSize(content)
const open = ref(false)
const handle = ref<HTMLButtonElement>()
const drag = ref(0)
const distance = computed(() =>
  Math.max(0, Math.min(travel.value, (open.value ? travel.value : 0) + drag.value)),
)
watchEffect(() => emit('slide', distance.value, drag.value !== 0))
onBeforeUnmount(() => emit('slide', 0, false))

let startY = 0
let moved = false

function start(event: PointerEvent) {
  if (!event.isPrimary || event.button !== 0) return
  handle.value?.setPointerCapture(event.pointerId)
  startY = event.clientY
  moved = false
}

function move(event: PointerEvent) {
  if (!handle.value?.hasPointerCapture(event.pointerId)) return
  drag.value = startY - event.clientY
  if (Math.abs(drag.value) > 6) moved = true
}

function finish() {
  if (Math.abs(drag.value) > 36) open.value = drag.value > 0
  drag.value = 0
}

function toggle(event: MouseEvent) {
  if (!moved || event.detail === 0) open.value = !open.value
}

function close() {
  open.value = false
  handle.value?.focus({ preventScroll: true })
}
</script>

<template>
  <section
    class="sheet"
    :class="{ expanded: distance > 46, dragging: drag !== 0 }"
    :style="{ transform: `translateY(-${distance}px)` }"
    @keydown.esc="close"
  >
    <button
      ref="handle"
      type="button"
      class="handle"
      :aria-expanded="open"
      :aria-label="open ? 'チャットを閉じる' : 'チャットを開く'"
      @pointerdown="start"
      @pointermove="move"
      @pointerup="finish"
      @pointercancel="drag = 0"
      @click="toggle"
    >
      <span class="preview"><strong>チャット</strong>{{ preview }}</span>
      <span class="heading">チャット<UIcon name="i-lucide-chevron-down" class="size-5" /></span>
    </button>
    <div ref="content" class="content" :inert="!open"><slot /></div>
  </section>
</template>

<style scoped>
.sheet {
  position: absolute;
  top: calc(100% - var(--chat-peek));
  width: 100%;
  height: min(100%, max(53%, 260px + env(safe-area-inset-bottom)));
  padding-bottom: env(safe-area-inset-bottom);
  overflow: hidden;
  border-radius: 22px 22px 0 0;
  background: rgb(255 255 255 / 38%);
  backdrop-filter: blur(14px) saturate(1.2);
  box-shadow:
    inset 0 1px 0 rgb(255 255 255 / 80%),
    0 -6px 24px rgb(23 63 117 / 9%);
  color: #233f69;
  transition: transform var(--chat-motion);
}
.dragging {
  transition: none;
}
.handle {
  display: grid;
  width: 100%;
  height: 58px;
  padding: 8px 16px;
  grid-template-rows: 5px 1fr;
  grid-template-columns: minmax(0, 1fr);
  gap: 6px;
  touch-action: none;
  user-select: none;
  cursor: grab;
}
.handle::before {
  content: '';
  width: 42px;
  justify-self: center;
  background: rgb(35 63 105 / 25%);
  border-radius: 999px;
}
.preview,
.heading {
  grid-area: 2 / 1;
  align-self: center;
  pointer-events: none;
  transition: opacity 130ms;
}
.preview {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  text-align: left;
  font-size: 14px;
  line-height: 22px;
}
.preview strong {
  margin-right: 10px;
  color: #245add;
}
.heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-weight: 800;
  opacity: 0;
}
.content {
  height: calc(100% - 58px);
  opacity: 0;
  transition: opacity 160ms;
}
.expanded .preview {
  opacity: 0;
}
.expanded .heading,
.expanded .content {
  opacity: 1;
}
</style>
