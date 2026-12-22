<script setup lang="ts">
import { computed, ref } from 'vue'
import type { Message } from '@/api/schema'
import { apiClient } from '@/api/apiClient'
import { useRoomWebSocketStore } from '@/stores/roomWebSocket'

const { roomId } = defineProps<{ roomId: string }>()
const emit = defineEmits<{ sent: [message: Message, origin?: DOMRect] }>()
const input = ref<HTMLTextAreaElement>()
const room = useRoomWebSocketStore()
const newMessage = ref('')
const sending = ref(false)
const errorMessage = ref('')
const composing = ref(false)
let compositionEndedAt = -Infinity

function endComposition(event: CompositionEvent) {
  composing.value = false
  compositionEndedAt = event.timeStamp
}

function handleEnter(event: KeyboardEvent) {
  if (composing.value || event.isComposing || event.keyCode === 229) return
  event.preventDefault()
  // Safari では変換確定の keydown より先に compositionend が届くことがある。
  if (event.repeat || event.timeStamp - compositionEndedAt < 30) return
  input.value?.form?.requestSubmit()
}

const messageLength = computed(() => Array.from(newMessage.value).length)
const canSend = computed(
  () => newMessage.value.trim().length > 0 && !sending.value && !composing.value,
)

const post = async () => {
  if (!canSend.value) return
  if (messageLength.value > 500) {
    errorMessage.value = `現在 ${messageLength.value} 文字です。500文字以内にしてください。`
    return
  }
  input.value?.focus({ preventScroll: true })
  const content = newMessage.value
  // 通信中も押した瞬間に反応させ、成功したら縮んだ位置から吹き出しを飛ばす。
  const press = window.matchMedia('(prefers-reduced-motion: reduce)').matches
    ? undefined
    : input.value?.form?.animate([{ transform: 'scale(1)' }, { transform: 'scale(.982)' }], {
        duration: 60,
        easing: 'ease-out',
        fill: 'forwards',
      })
  sending.value = true
  errorMessage.value = ''
  newMessage.value = ''
  try {
    const response = await apiClient.POST('/api/rooms/{roomId}/chats', {
      params: { path: { roomId } },
      body: { content },
    })
    if (response.error) throw new Error(`HTTP Error: ${response.error}`)
    await press?.finished
    const origin =
      !newMessage.value && !composing.value ? input.value?.form?.getBoundingClientRect() : undefined
    if (response.data) emit('sent', response.data, origin)
  } catch (error) {
    console.error('Error', error)
    if (!newMessage.value && !composing.value) newMessage.value = content
    errorMessage.value = '送信できませんでした。時間をおいて再度お試しください。'
  } finally {
    press?.cancel()
    sending.value = false
  }
}
</script>

<template>
  <p v-if="room.roomState === 'finished'" role="status" class="chat-closed">
    <UIcon name="i-lucide-lock-keyhole" aria-hidden="true" class="size-4" />
    ゲームが終了したため送信できません
  </p>
  <template v-else>
    <p v-if="errorMessage" role="alert" class="send-error">{{ errorMessage }}</p>
    <form class="composer" @submit.prevent="post">
      <textarea
        ref="input"
        v-model="newMessage"
        rows="1"
        placeholder="メッセージを入力"
        aria-label="メッセージ"
        enterkeyhint="send"
        @input="errorMessage = ''"
        @compositionstart="composing = true"
        @compositionend="endComposition"
        @keydown.enter.exact="handleEnter"
      />
      <span v-if="messageLength >= 450" class="count" :class="{ over: messageLength > 500 }"
        >{{ messageLength }}/500</span
      >
      <UChatPromptSubmit
        aria-label="送信"
        icon="i-lucide-arrow-up"
        :disabled="!canSend"
        :loading="sending"
        class="send"
        @mousedown.prevent
      />
    </form>
  </template>
</template>

<style scoped>
.chat-closed {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  flex: 0 0 48px;
  border-top: 1px solid #e2e8f0;
  background: #f8fafc;
  color: #475569;
  font-size: 14px;
  font-weight: 600;
}

.send-error {
  flex: none;
  margin: 4px 14px 0;
  padding: 6px 12px;
  border-radius: 10px;
  background: #fff1f2;
  color: #a31939;
  font-size: 13px;
  line-height: 1.5;
}

.composer {
  min-height: 50px;
  display: flex;
  align-items: flex-end;
  gap: 6px;
  margin: 10px 14px 14px;
  padding: 5px 5px 5px 16px;
  border-radius: 25px;
  background: #f3f6fb;
  border: 1px solid #dfe6f1;
  transition:
    border-color 0.16s,
    box-shadow 0.16s;
}
.composer:focus-within {
  background: white;
  border-color: #719bfd;
  box-shadow: 0 0 0 3px #245add12;
}
textarea {
  field-sizing: content;
  resize: none;
  flex: 1;
  align-self: stretch;
  min-width: 0;
  max-height: 120px;
  line-height: 24px;
  padding: 7px 0;
  font-size: 16px;
  outline: none;
  color: #192e50;
}
textarea::placeholder {
  color: #64748b;
  font-size: 14px;
}
.count {
  font: 12px/38px system-ui;
  color: #526580;
}
.over {
  color: #bf2645;
}
.send {
  width: 38px;
  height: 38px;
  justify-content: center;
  border-radius: 50%;
  background: #245add;
  color: white;
  transition:
    background 0.15s,
    transform 0.15s;
}
.send:enabled:hover {
  background: #1548bf;
}
.send:enabled:active {
  transform: scale(0.92);
}
.send:disabled {
  background: #dce4f1;
  color: #607592;
  opacity: 1;
}
</style>
