# Joke API App with Vue.js

## Overview of Vue.js

Vue.js is a progressive framework for building user interfaces. It is designed to be incrementally adoptable, focusing on the view layer only, making it easy to integrate with other libraries or existing projects. Vue features a reactive data binding system, component-based architecture, and a simple, flexible API.

## Project Features

- Fetches jokes from a public API
- Animated UI for joke display
- Simple, clean interface using Vue.js

## Setup Instructions

1. **Install Node.js** (if not already installed):
   - Download from https://nodejs.org/
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Run the development server:**
   ```bash
   npm run dev
   ```
4. **Open the app:**
   - Visit the local server URL shown in the terminal (usually http://localhost:5173)

### If you encounter errors like:

> [plugin:vite:import-analysis] Failed to parse source for import analysis because the content contains invalid JS syntax. Install @vitejs/plugin-vue to handle .vue files.

Or ESM errors such as:

> "@vitejs/plugin-vue" resolved to an ESM file. ESM file cannot be loaded by `require`.

**Try the following:**

- Ensure your `package.json` includes:
  ```json
  "type": "module"
  ```
- Make sure you have compatible versions of Vite, Vue 3, and @vitejs/plugin-vue:
  ```bash
  npm install vite@^5 @vitejs/plugin-vue@^6 vue@^3
  ```
- Your `vite.config.js` should look like:
  ```js
  import { defineConfig } from "vite";
  import vue from "@vitejs/plugin-vue";
  export default defineConfig({ plugins: [vue()] });
  ```

If you still have issues, delete `node_modules` and `package-lock.json`, then reinstall:

```bash
rm -rf node_modules package-lock.json
npm install
```

## AI Prompts Used

- Key AI Prompts That Guided This Project: - “Write Vue.js code to fetch and display a random joke” - “Show error handling in Vue API calls” - “Add loading states to a Vue component”

## Learning Reflections

- Vue.js provides a gentle learning curve and excellent documentation.
- The component system and reactivity model make UI updates seamless.
- Integrating animations is straightforward with Vue's built-in transition components.

## Common Errors & Resolutions

- **Port already in use:** Stop the process using the port or change the port in `vite.config.js`.
- **API fetch errors:** Check network connection and API endpoint. Use browser dev tools for debugging.
- **Module not found:** Run `npm install` to ensure all dependencies are installed.
- **Vite/Vue plugin ESM errors:** See the troubleshooting section above for solutions.

## Reference Resources

- [Vue.js Official Guide](https://vuejs.org/guide/introduction.html)
- [Vite Documentation](https://vitejs.dev/)
- [JokeAPI](https://v2.jokeapi.dev/)
- [MDN Web Docs - Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
