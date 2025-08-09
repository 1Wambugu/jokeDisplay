// src/components/JokeDisplay.vue
<template>
  <div class="flex flex-col items-center mt-12">
    <transition name="fade">
      <div
        v-if="joke"
        key="joke"
        class="text-2xl mb-8 min-h-[3rem] text-center transition-colors duration-300"
      >
        {{ joke }}
      </div>
    </transition>
    <button
      @click="getJoke"
      class="px-[1.5rem] py-[0.7rem] text-[1rem] rounded-[5px] border-none text-white cursor-pointer transition-colors duration-200 custom-joke-btn"
      style="
        box-shadow: 0 1px 3px 0 rgba(60, 60, 60, 0.15);
        font-weight: 500;
        background: #42b983;
      "
    >
      Get Another Joke
    </button>
  </div>
</template>

<script setup>
import { ref } from "vue";
const joke = ref("");

async function getJoke() {
  joke.value = "";
  const res = await fetch("https://v2.jokeapi.dev/joke/Any?type=single");
  const data = await res.json();
  joke.value = data.joke || "No joke found.";
}

getJoke();
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
.custom-joke-btn:hover {
  background: orange !important;
  color: #fff !important;
}
</style>
