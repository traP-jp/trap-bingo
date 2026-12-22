<script setup lang="ts">
import { nextTick, ref, watch } from 'vue'
import { useChatScroll } from './useChatScroll'
import type { Message, RoomId } from '@/api/schema'
import ChatPost from './ChatPost.vue'
import MessageContainer from './MessageContainer.vue'
import PostMessage from './PostMessage.vue'

type ChatEntry = Message & {
  notificationType?: 'reach' | 'bingo' | 'notice'
  users?: string[]
}
const { messages, roomId, drawer, display } = defineProps<{
  messages: ChatEntry[]
  roomId: RoomId | null
  drawer?: boolean
  display?: boolean
}>()
const emit = defineEmits<{ sent: [message: Message] }>()
const { log, rows, arrivedState, latest, reducedMotion } = useChatScroll(() => messages)

const panel = ref<HTMLElement>()
let clearFlight: (() => void) | undefined

// 途中で別の投稿が届いたら、実際の吹き出しに戻して履歴と一緒に動かす。
watch(
  () => messages.at(-1)?.messageId,
  () => clearFlight?.(),
)

async function sent(message: Message, origin?: DOMRect) {
  const alreadyVisible = messages.some((item) => item.messageId === message.messageId)
  emit('sent', message)
  // WebSocket で先に届いた投稿は履歴に保存し、読んでいる位置を変えない。
  if (alreadyVisible) return
  await nextTick()
  latest()
  // useChatScroll が新着分の移動を設定してから残りの距離を測る。
  await nextTick()
  if (!origin || !panel.value || !rows.value || reducedMotion.value === 'reduce') return
  const bubble = rows.value.querySelector<HTMLElement>(
    `[data-message-id="${CSS.escape(message.messageId)}"]`,
  )
  if (!bubble) return

  // 履歴のスクロール領域をまたぐ間だけ、吹き出しのコピーをパネル上で動かす。
  clearFlight?.()
  const reveal = panel.value.querySelector('form')?.animate(
    [
      { opacity: 0, transform: 'translateY(4px)' },
      { opacity: 1, transform: 'none' },
    ],
    { delay: 90, duration: 220, easing: 'ease-out', fill: 'backwards' },
  )
  const container = panel.value.getBoundingClientRect()
  const target = bubble.getBoundingClientRect()
  // 短文は入力欄の右端が大きく移動するので、実際の吹き出し幅に応じてゆっくり縮める。
  const travel = 250 + Math.round(120 * Math.max(0, 1 - (2 * target.width) / origin.width))
  // 新着時に履歴全体が上がる分を除き、移動後の位置に着地させる。
  const transform = getComputedStyle(rows.value).transform
  const shift = transform === 'none' ? 0 : new DOMMatrixReadOnly(transform).m42
  // 現在位置から吹き出しに少し先行して場所を空ける。
  if (shift > 0) {
    for (const animation of rows.value.getAnimations()) animation.cancel()
    rows.value.animate([{ transform: `translateY(${shift}px)` }, { transform: 'none' }], {
      duration: travel,
      easing: 'cubic-bezier(.25,.5,.32,1)',
    })
  }
  const copy = bubble.cloneNode(true) as HTMLElement
  copy.removeAttribute('data-message-id')
  copy.setAttribute('aria-hidden', 'true')
  Object.assign(copy.style, {
    position: 'absolute',
    pointerEvents: 'none',
    overflow: 'hidden',
    left: `${target.left - container.left - panel.value.clientLeft}px`,
    top: `${target.top - shift - container.top - panel.value.clientTop}px`,
    width: `${target.width}px`,
    height: `${target.height}px`,
  })
  panel.value.append(copy)
  const duration = travel + 70
  const easing = 'cubic-bezier(.28,.38,.32,1)'
  const hidden = bubble.animate({ opacity: [0, 0] }, duration)
  copy.animate(
    [
      {
        width: `${origin.width}px`,
        height: `${origin.height}px`,
        borderRadius: '25px',
        backgroundColor: 'white',
        boxShadow: 'inset 0 0 0 1px #719bfd, 0 0 0 3px #245add12',
        padding: '13px 50px 13px 17px',
        fontSize: '16px',
      },
      {},
    ],
    { duration: travel, easing },
  )
  const copyAnimation = copy.animate(
    [
      {
        transform: `translate(${origin.left - target.left}px, ${origin.top - target.top + shift}px)`,
        easing,
      },
      { transform: 'translateY(-1px)', offset: travel / duration, easing: 'ease-in-out' },
      { transform: 'none' },
    ],
    duration,
  )
  clearFlight = () => {
    copyAnimation.onfinish = null
    copyAnimation.cancel()
    copy.remove()
    reveal?.cancel()
    hidden.cancel()
    clearFlight = undefined
  }
  copyAnimation.onfinish = clearFlight
}
</script>

<template>
  <section ref="panel" class="conversation" :class="{ drawer, display }">
    <header v-if="!drawer">
      <h2>チャット</h2>
    </header>
    <div class="feed">
      <div ref="log" class="timeline" role="log" aria-label="チャット履歴">
        <div class="chat-stack">
          <p v-if="!messages.length" class="empty">まだメッセージはありません</p>

          <div v-else ref="rows" class="chat-rows">
            <div v-for="message in messages" :key="message.messageId">
              <MessageContainer
                v-if="message.notificationType"
                :notification-type="message.notificationType"
                :content="message.content"
                :users="message.users"
                :display="display"
              />
              <ChatPost v-else :message="message" />
            </div>
          </div>
        </div>
      </div>
      <UButton v-if="!arrivedState.bottom" class="jump" icon="i-lucide-arrow-down" @click="latest"
        >最新へ</UButton
      >
    </div>
    <PostMessage v-if="roomId" :room-id="roomId" @sent="sent" />
  </section>
</template>

<style scoped>
.conversation {
  position: relative;
  display: flex;
  flex-direction: column;
  height: 100%;
  color: #192e50;
  --header-height: 50px;
  --chat-bubble: rgb(255 255 255 / 0.8);
  --chat-meta: #465c78;
  --chat-time: #546881;
  background: rgb(255 255 255 / 0.44);
  border: 1px solid rgb(255 255 255 / 0.65);
  border-radius: 20px;
  backdrop-filter: blur(14px) saturate(1.25);
  box-shadow:
    inset 0 1px 0 #ffffff80,
    0 18px 45px #14376e24;
  overflow: hidden;
}
.drawer {
  --header-height: 0px;
  background: transparent;
  backdrop-filter: none;
  box-shadow: none;
  border: none;
  border-radius: 0;
  height: 100%;
  min-height: 0;
}
header {
  position: absolute;
  inset: 0 0 auto;
  z-index: 1;
  pointer-events: none;
  display: flex;
  align-items: center;
  padding: 0 18px 14px;
  height: calc(var(--header-height) + 14px);
  font-weight: 800;
  letter-spacing: 0.03em;
  background: rgb(255 255 255 / 0.5);
  backdrop-filter: blur(14px) saturate(1.4);
  mask-image: linear-gradient(to bottom, black 70%, transparent);
}
.feed {
  flex: 1;
  min-height: 0;
  position: relative;
}
.drawer .feed {
  /* 長文とエラーが同時に表示されても、入力欄と高さを分け合う。 */
  flex-basis: 88px;
}
.timeline {
  height: 100%;
  overflow-y: auto;
  overflow-anchor: none;
  overscroll-behavior: contain;
  scrollbar-width: none;
  padding: calc(var(--header-height) + 14px) 16px 10px;
}
.timeline::-webkit-scrollbar {
  display: none;
}
.chat-stack {
  overflow: clip;
  display: flex;
  min-height: 100%;
  flex-direction: column;
  justify-content: flex-end;
}
.display .timeline {
  padding-bottom: 16px;
}
.chat-rows {
  display: flex;
  flex-direction: column;
  gap: 13px;
}
.empty {
  text-align: center;
  color: #63758a;
  font-size: 13px;
  margin-block: auto;
}
.jump {
  position: absolute;
  bottom: 8px;
  left: 50%;
  transform: translateX(-50%);
  border-radius: 24px;
  background: #192e50;
  color: white;
  padding: 8px 15px;
  box-shadow: 0 3px 12px #192e5030;
}
.jump:hover {
  background: #245add;
}
@media (prefers-reduced-motion: no-preference) {
  .chat-rows > :last-child,
  .jump {
    animation: arrive 0.2s ease-out;
  }
  @keyframes arrive {
    from {
      opacity: 0;
    }
  }
}
</style>
