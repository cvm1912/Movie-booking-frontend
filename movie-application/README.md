## React project setup

- npm create vite@latest
- Project name: movie-app
- Framework: React
- Variant: JavaScript
- change directory ( cd movie-app )
- npm install


## Install Tailwind CSS
- npm install tailwindcss @tailwindcss/vite
- update vite.config.js
- update src/index.css @import "tailwindcss";


## vite.config.js
```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

## src/index.js
```js
@import "tailwindcss";
```



