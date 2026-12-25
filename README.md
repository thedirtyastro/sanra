# Sanra

A photography and creative showcase with an interactive 3D camera and a gallery of work.

## Features

- 3D camera model on the opening banner
- "My Works" gallery
- Scroll and text animations

## Tech stack

React 18, Vite, Three.js with React Three Fiber, Tailwind CSS and Framer Motion.

## Run it

```bash
git clone https://github.com/thedirtyastro/sanra.git
cd sanra
npm install
npm run dev
```

Vite prints the address to open.

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build in `dist/` |
| `npm run preview` | Serves the production build |

## Project structure

```
src/App.jsx                    Page layout
src/components/Banner.jsx      Opening banner and 3D camera
src/components/MyWorks.jsx     Gallery
src/assets/                    Images, video, textures and the camera model
```
