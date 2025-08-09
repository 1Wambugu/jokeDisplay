<template>
  <div id="app">
    <h1>Joke API App</h1>
    <JokeDisplay />
  </div>
</template>

<script>
import JokeDisplay from "./components/JokeDisplay.vue";

export default {
  name: "App",
  components: {
    JokeDisplay,
  },
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 40px;
}
</style>
