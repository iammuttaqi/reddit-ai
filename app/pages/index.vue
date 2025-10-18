<script setup lang="ts">
import { GoogleGenAI } from '@google/genai';

const question = ref('explain how universe works')
const answer = ref('')
const status = ref<'submitted' | 'streaming' | 'ready' | 'error'>('ready')
const main_container = ref<HTMLElement | null>(null)

const ask = async () => {
  status.value = 'submitted'

  const current_question = question.value
  question.value = ''
  answer.value = ''

  try {
    status.value = 'streaming'

    const ai = new GoogleGenAI({ apiKey: 'AIzaSyCQgHfZYj-UfBqATSjNuuleMj8loJS4tX4' });

    const response = await ai.models.generateContentStream({
      model: "gemini-2.0-flash",
      contents: current_question,
    });

    for await (const chunk of response) {
      answer.value += chunk.text;

      await nextTick()
      main_container.value?.scrollIntoView({ behavior: "smooth", block: "end", inline: "nearest" })
    }

    status.value = 'ready'
  } catch (error) {
    status.value = 'error'
    console.error('Error:', error)
  }
}
</script>

<template>
  <div class="container mx-auto py-8 space-y-2" ref="main_container">
    <UChatPrompt variant="soft" v-model="question" @submit="ask()" placeholder="Ask your question here...">
      <UChatPromptSubmit icon="i-lucide-arrow-down" streaming-color="primary" streaming-variant="subtle"
        streaming-icon="i-lucide-loader" submitted-color="neutral" submitted-variant="subtle"
        submitted-icon="i-lucide-square" :status="status" />
    </UChatPrompt>

    <div v-if="status === 'streaming'" class="px-5 text-xs text-gray-400">Fetching answer...</div>
    <MDC class="bg-elevated/50 p-4 rounded-lg" :value="answer" v-if="answer" />
  </div>
</template>
