# Portfolio Project (Astro + Tailwind)

This is a portfolio project built with [Astro](https://astro.build), featuring [Tailwind CSS](https://tailwindcss.com) v4 and the [Geist](https://vercel.com/font) font family.

## 🚀 Project Structure

The project follows a standard Astro structure:

- `src/components/`: Reusable UI components (like `myprojects.astro`).
- `src/assets/`: Static assets and images.
- `src/pages/`: Application routes.
- `public/`: Public static files.

## 🛠️ Tech Stack

- **Framework**: Astro 5
- **Styling**: Tailwind CSS 4
- **Typography**: Geist Font
- **Icons**: FontAwesome (via CDN/Integration)

## 🧞 Commands

All commands are run from the root of the project:

| Command           | Action                                       |
| :---------------- | :------------------------------------------- |
| `npm install`     | Installs dependencies                        |
| `npm run dev`     | Starts local dev server at `localhost:4321`  |
| `npm run build`   | Build your production site to `./dist/`      |
| `npm run preview` | Preview your build locally, before deploying |

## 📦 Data Management

Project data is managed in `src/assets/myprojects/myprojects.json`.
Images for projects are located in `src/assets/myprojects/`.
To add a new project:

1. Add the project image to `src/assets/myprojects/`.
2. Add an entry to `myprojects.json` with the corresponding `image` filename.
