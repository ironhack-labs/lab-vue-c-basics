
<script setup>
import { ref, computed } from 'vue'
import Navbar from './components/Navbar.vue'
import Footer from './components/Footer.vue'

// 1. MATH EXPRESSION USING COMPUTED
const numberOne = ref(2)
const numberTwo = ref(2)

const result = computed(() => {
  return numberOne.value + numberTwo.value
})

// 2. STRING MANIPULATION USING COMPUTED
const firstWord = ref('Hello')
const secondWord = ref('Vue')

const fullMessage = computed(() => {
  return `${firstWord.value} ${secondWord.value}!`
})

// 3. CONDITIONAL RENDERING
const showMessage = ref(true)

// 4. POSTS USING REF
const posts = ref([
  {
    id: 1,
    title: 'Introduction to Vue.js',
    description: 'Learn the basics of Vue.js.',
    content: 'Vue.js is a JavaScript framework used to build user interfaces.'
  },
  {
    id: 2,
    title: 'Vue Composition API',
    description: 'Understand ref and computed.',
    content: 'The Composition API helps organize reusable component logic.'
  },
  {
    id: 3,
    title: 'Vue Directives',
    description: 'Learn v-if and v-for.',
    content: 'Vue directives allow you to add dynamic behavior to templates.'
  }
])

// 5. BONUS: DYNAMIC BACKGROUND
const changeBackground = ref(false)

function toggleBackground() {
  changeBackground.value = !changeBackground.value
}
</script>

<template>
  <div>
    <Navbar />

    <main
      id="home"
      :class="{ 'alternate-background': changeBackground }"
    >
      <h1>Welcome to My Vue.js Lab!</h1>
      <p>Learning Vue.js Composition API</p>

      <!-- Math Expression -->
      <section id="calculation" class="section">
        <h2>Math Expression</h2>

        <p>{{ numberOne }} + {{ numberTwo }} = {{ result }}</p>
      </section>

      <!-- String Manipulation -->
      <section class="section">
        <h2>String Manipulation</h2>

        <p>{{ fullMessage }}</p>
      </section>

      <!-- Conditional Rendering -->
      <section class="section">
        <h2>Conditional Rendering</h2>

        <button @click="showMessage = !showMessage">
          Toggle Message
        </button>

        <p v-if="showMessage">
          Hello! This message is visible.
        </p>

        <p v-else>
          The message is currently hidden.
        </p>
      </section>

      <!-- Posts List -->
      <section id="posts" class="section">
        <h2>My Posts</h2>

        <div class="posts-container">
          <article
            v-for="post in posts"
            :key="post.id"
            class="post-card"
          >
            <h3>{{ post.title }}</h3>
            <p><strong>{{ post.description }}</strong></p>
            <p>{{ post.content }}</p>
          </article>
        </div>
      </section>

      <!-- Bonus Dynamic Background -->
      <section class="section">
        <h2>Bonus: Dynamic Background</h2>

        <button @click="toggleBackground">
          Change Background
        </button>
      </section>
    </main>

    <Footer />
  </div>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
}

main {
  text-align: center;
  padding: 40px 20px;
  background-color: #f5f7fa;
  min-height: 75vh;
  transition: background-color 0.3s ease;
}

main.alternate-background {
  background-color: #d7f5e8;
}

h1 {
  color: #35495e;
}

.section {
  margin: 35px auto;
  max-width: 900px;
}

button {
  background-color: #42b883;
  color: white;
  border: none;
  padding: 12px 20px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 15px;
}

button:hover {
  background-color: #35495e;
}

.posts-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.post-card {
  background-color: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  text-align: left;
}

.post-card h3 {
  color: #42b883;
}
</style>
