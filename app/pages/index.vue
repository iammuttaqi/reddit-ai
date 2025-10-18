<script setup lang="ts">
import { GoogleGenAI } from '@google/genai';

const question = ref('')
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

    // Step 1: Search Reddit for relevant posts
    const searchQuery = current_question.replace(/\s+/g, '+')
    const redditResponse = await fetch(`http://www.reddit.com/search/.json?q=${searchQuery}&limit=5`)
    const redditData = await redditResponse.json()

    // Step 2: Extract posts and fetch their comments
    const posts = redditData.data.children
    let redditContext = ''

    for (const post of posts.slice(0, 10)) { // Get top 10 posts
      const postData = post.data
      const postTitle = postData.title
      const postText = postData.selftext
      const postUrl = postData.permalink

      redditContext += `\n\nPost: ${postTitle}\n${postText}\n`

      // Fetch comments for this post
      try {
        const commentsResponse = await fetch(`http://www.reddit.com${postUrl}.json?limit=5`)
        const commentsData = await commentsResponse.json()

        if (commentsData[1]?.data?.children) {
          const comments = commentsData[1].data.children
          comments.forEach((comment: any) => {
            if (comment.data.body) {
              redditContext += `Comment: ${comment.data.body}\n`
            }
          })
        }
      } catch (e) {
        console.log('Error fetching comments:', e)
      }
    }

    // Step 3: Send to Gemini with Reddit context
    const ai = new GoogleGenAI({ apiKey: 'AIzaSyCQgHfZYj-UfBqATSjNuuleMj8loJS4tX4' });

    const prompt =
      `Based on the following Reddit posts and comments, please answer this question: "${current_question}".
      Please provide a comprehensive answer based on the information below:
      ${redditContext}`

    const response = await ai.models.generateContentStream({
      model: "gemini-2.0-flash",
      contents: prompt,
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
    answer.value = 'An error occurred while fetching the answer. Please try again.'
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

    <div v-if="status === 'streaming'" class="px-5 text-xs text-gray-400">Searching Reddit and generating answer...
    </div>
    <MDC class="bg-elevated/50 p-4 rounded-lg" :value="answer" v-if="answer" />
  </div>
</template>
