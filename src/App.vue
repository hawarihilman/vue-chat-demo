<script setup lang="ts">
import { ref, onUnmounted, nextTick } from 'vue'

interface Message {
  user: string
  text: string
}

const isConnecting = ref(false)
const loginError = ref('')
const messages = ref<Message[]>([])
const input = ref('')
const username = ref('')
const connected = ref(false)
let socket: WebSocket

const chatContainer = ref<HTMLElement | null>(null)

function connect() {
  if (!username.value.trim() || isConnecting.value) return

  loginError.value = ''
  isConnecting.value = true

  socket = new WebSocket('ws://3.24.229.28:8080')

  let hasConnected = false

  socket.onopen = () => {
    hasConnected = true
    isConnecting.value = false
    connected.value = true
  }

  socket.onmessage = async (event) => {
    const parsed: Message = JSON.parse(event.data)
    const shouldScroll = isAtBottom()

    messages.value.push(parsed)
    await nextTick()

    if (shouldScroll) {
      setTimeout(scrollToBottom, 50)
    }
  }

  socket.onerror = () => {
    if (!hasConnected) {
      loginError.value = 'Server is offline. Please try again.'
      isConnecting.value = false
    }
  }

  socket.onclose = () => {
    if (!hasConnected) {
      loginError.value = 'Unable to connect to server.'
      isConnecting.value = false
    }
  }

  setTimeout(() => {
    if (!hasConnected) {
      loginError.value = 'Connection timeout. Server might be offline.'
      isConnecting.value = false
      socket.close()
    }
  }, 4000)
}

function sendMessage() {
  if (!input.value.trim()) return

  const msg: Message = {
    user: username.value,
    text: input.value,
  }

  socket.send(JSON.stringify(msg))
  input.value = ''
}

function scrollToBottom() {
  if (chatContainer.value) {
    chatContainer.value.scrollTop = chatContainer.value.scrollHeight
  }
}
function isAtBottom(): boolean {
  const el = chatContainer.value
  if (!el) return false

  return el.scrollTop + el.clientHeight >= el.scrollHeight - 5
}

onUnmounted(() => {
  socket?.close()
})
</script>

<template>
  <div class="chat-wrapper">
    <div v-if="!connected" class="login">
      <h2>Enter Your Name</h2>
      <input v-model="username" placeholder="Your name..." />

      <button @click="connect" :disabled="isConnecting">
        <span v-if="isConnecting">Connecting...</span>
        <span v-else>Join Chat</span>
      </button>

      <p v-if="loginError" class="login-error">
        {{ loginError }}
      </p>
    </div>

    <div v-else class="chat">
      <div class="header"># general</div>
      <div class="messages" ref="chatContainer">
        <TransitionGroup name="message" tag="div">
          <div
            v-for="(msg, index) in messages"
            :key="index"
            :class="['message-row', msg.user === username ? 'own' : 'other']"
          >
            <div class="avatar">
              {{ msg.user.charAt(0).toUpperCase() }}
            </div>

            <div class="bubble">
              <div class="name">{{ msg.user }}</div>
              <div>{{ msg.text }}</div>
            </div>
          </div>
        </TransitionGroup>
      </div>

      <div class="input-area">
        <input v-model="input" @keyup.enter="sendMessage" placeholder="Type a message..." />
        <button @click="sendMessage">➤</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
body {
  background: #111;
  display: flex;
  justify-content: center;
}

.chat-wrapper {
  width: 900px;
  max-width: 900px;
}

.chat {
  width: 100%;
  height: 600px;
  display: flex;
  flex-direction: column;
  border-radius: 12px;
  overflow: hidden;
}

.login {
  text-align: center;
}

.login input {
  padding: 10px;
  margin-right: 10px;
}

.login button {
  padding: 10px 16px;
}

.header {
  padding: 16px;
  background: #f5f5f5;
  font-weight: bold;
}

.messages {
  flex: 1;
  padding: 16px;
  overflow-y: auto;
  background: #fafafa;
}

.message-row {
  display: flex;
  margin-bottom: 12px;
  align-items: flex-start;
}

.message-row.own {
  flex-direction: row-reverse;
}

.avatar {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: #4f46e5;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  margin: 0 8px;
}

.bubble {
  max-width: 70%;
  padding: 10px 14px;
  border-radius: 16px;
  background: white;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
}

.message-row.own .bubble {
  background: #2563eb;
  color: white;
}

.name {
  font-size: 12px;
  opacity: 0.6;
  margin-bottom: 4px;
}

.input-area {
  display: flex;
  padding: 12px;
  border-top: 1px solid #eee;
}

.input-area input {
  flex: 1;
  padding: 10px;
  border-radius: 8px;
  border: 1px solid #ddd;
}

.input-area button {
  margin-left: 10px;
  padding: 10px 16px;
  border: none;
  border-radius: 8px;
  background: #2563eb;
  color: white;
  cursor: pointer;
}
/* Message enter animation */
.message-enter-from {
  opacity: 0;
  transform: translateY(10px);
}

.message-enter-active {
  transition: all 0.25s ease;
}

.message-enter-to {
  opacity: 1;
  transform: translateY(0);
}
.input-area button {
  margin-left: 10px;
  padding: 10px 16px;
  border: none;
  border-radius: 8px;
  background: #2563eb;
  color: white;
  cursor: pointer;
  transition: all 0.2s ease;
}

.input-area button:hover {
  background: #1e40af;
  transform: translateY(-2px);
}

.input-area button:active {
  transform: scale(0.95);
}

.bubble {
  max-width: 70%;
  padding: 10px 14px;
  border-radius: 16px;
  background: white;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
  transition: transform 0.2s ease;
}

.message-row:hover .bubble {
  transform: scale(1.02);
}
.login button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
