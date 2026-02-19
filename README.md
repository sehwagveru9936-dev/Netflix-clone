# Netflix Clone

A React-based Netflix-style app with login/signup, movie search, and OMDB integration. Built with Vite, Tailwind CSS, and React Router.

## Deploy as a website

The app is built as a static site. After running `npm run build`, the **`dist`** folder contains your website.

### Option 1: Netlify
1. Push the project to GitHub.
2. Go to [netlify.com](https://netlify.com) → **Add new site** → **Import an existing project**.
3. Connect the repo. Build command: `npm run build`, Publish directory: `dist`.
4. Deploy. All routes (e.g. `/login`, `/signup`) will work.

### Option 2: Vercel
1. Push the project to GitHub.
2. Go to [vercel.com](https://vercel.com) → **New Project** → import the repo.
3. Leave defaults (Vercel will use `vercel.json`). Deploy.

### Option 3: Preview the built site locally
```bash
npm run build
npm run preview
```
Then open the URL shown (e.g. `http://localhost:4173`).

---

## React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
