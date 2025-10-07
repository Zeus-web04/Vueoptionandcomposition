<template>
  <div class="container">
    <h1>Vue Count Example</h1>

    <section>
      <h2>Options API Count</h2>
      <p class="counter">Count: {{ countOptions }}</p>
      <button @click="countOptions++">Increment</button>
      <button @click="countOptions--">Decrement</button>
    </section>

    <section>
      <h2>Composition API Count</h2>
      <p class="counter">Count: {{ countComposition }}</p>
      <button @click="incrementComposition">Increment</button>
      <button @click="decrementComposition">Decrement</button>
    </section>
  </div>
</template>

<script>
import { ref } from 'vue'

export default {
  name: 'App',
  setup() {
    // Composition API
    const countComposition = ref(0)
    const incrementComposition = () => countComposition.value++
    const decrementComposition = () => countComposition.value--

    return { countComposition, incrementComposition, decrementComposition }
  },
  data() {
    return {
      // Options API
      countOptions: 0,
    }
  },
}
</script>

<style scoped>
.container {
  max-width: 400px;
  margin: 50px auto;
  text-align: center;
  background: #f9fafb;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}
h1 {
  color: #42b883;
}
h2 {
  color: #35495e;
}
.counter {
  font-size: 1.5rem;
  font-weight: bold;
  margin: 10px 0;
}
button {
  padding: 8px 14px;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: 0.2s;
  margin: 0 5px;
}
button:hover {
  background: #2a9d74;
}
section {
  margin-top: 30px;
}
</style>
