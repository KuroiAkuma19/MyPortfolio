# Arnold's Portfolio (`MyPortfolio`)

A modern, responsive personal portfolio website featuring an interactive **Three.js** animated 3D backdrop, built with **React 19**, **Vite 8**, and **Tailwind CSS v4**, and deployed to **GitHub Pages**.

<p>
  <a href="https://kuroiakuma19.github.io/MyPortfolio/">
    <img src="https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-v4-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/Three.js-0.184-000000?style=flat-square&logo=three.js&logoColor=white" alt="Three.js" />
</p>

**Live Site:** [kuroiakuma19.github.io/MyPortfolio](https://kuroiakuma19.github.io/MyPortfolio/)

---

## Features

- **Interactive 3D Backdrop:** Real-time WebGL scene rendered with Three.js (`src/components/ThreeBackdrop.jsx`).
- **Modern Styling:** Built with Tailwind CSS v4 via the `@tailwindcss/vite` plugin.
- **Fast Builds & HMR:** Powered by Vite 8 with chunk size tuning (`vite.config.js`).
- **Responsive Layout:** Designed for desktop, tablet, and mobile screens.
- **One-Command GitHub Pages Deploy:** Preconfigured with `base: "/MyPortfolio/"` and `gh-pages`.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Frontend | React 19 (`react`, `react-dom`) |
| 3D Graphics | Three.js (`three`) |
| Styling | Tailwind CSS v4 (`@tailwindcss/vite`) |
| Build Tool | Vite 8 |
| Linting | ESLint 10 |
| Deployment | GitHub Pages (`gh-pages`) |

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) v18 or higher
- npm

### Installation & Local Development

```bash
git clone https://github.com/KuroiAkuma19/MyPortfolio.git
cd MyPortfolio

npm install
npm run dev
```

Open the local URL printed in your terminal (typically `http://localhost:5173`).

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the repository |
| `npm run deploy` | Build (`predeploy`) and publish `dist/` to GitHub Pages |

---

## Project Structure

```text
MyPortfolio/
├── public/
├── src/
│   ├── components/
│   │   └── ThreeBackdrop.jsx   # Interactive Three.js background scene
│   ├── App.jsx                 # Main portfolio layout and sections
│   ├── index.css               # Tailwind CSS entry & global styles
│   └── main.jsx                # React root entry point
├── eslint.config.js
├── index.html
├── package.json
└── vite.config.js              # Base path set to "/MyPortfolio/"
```

---

## Deployment

This project is deployed to **GitHub Pages** using `gh-pages`:

```bash
npm run deploy
```

> **Note:** For a full-stack version of this portfolio with a Django REST API contact backend deployed on Vercel + Render, see [Personal_Portfolio](https://github.com/KuroiAkuma19/Personal_Portfolio).

---

## Author

**Arnold Wilson Fernandes** ([@KuroiAkuma19](https://github.com/KuroiAkuma19))  
[LinkedIn](https://www.linkedin.com/in/arnoldfernandes1945) · [Email](mailto:arnoldfern.1945@gmail.com)
