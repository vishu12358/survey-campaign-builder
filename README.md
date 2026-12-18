# Survey Campaign Builder

A responsive React + Vite implementation of the AppVersal **Simplified Survey Campaign Builder** frontend assignment.

## Features

- Content and Styling editor tabs with a live mobile survey preview.
- Introduction screen configuration and dynamic question count (1–20).
- Dynamic question title, description and answer options (minimum two options per question).
- Additional comments toggle per question.
- Simplified conditional redirect logic (next question, thank-you screen or end survey).
- Configurable submit button and optional thank-you page.
- PNG, JPG, JPEG and GIF upload for the thank-you screen.
- Live appearance controls for backdrop, typography, option states, spacing, CTA button, close button and thank-you media.
- Responsive dashboard layout for desktop and smaller screens.

## Tech stack

- React 18
- JavaScript (ES modules)
- Vite 6
- CSS
- Lucide React icons

## Run locally

Requirements: Node.js 18+ and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

## Production build

```bash
npm run build
npm run preview
```

The production-ready static site is generated in `dist/` and can be deployed to Vercel, Netlify or other static hosting providers.

## Folder structure

```text
survey-campaign-builder/
├── index.html
├── package.json
├── README.md
└── src/
    ├── App.jsx          # Dashboard, content editor and live preview
    ├── main.jsx         # React entry point
    └── styles.css       # Responsive application styling
```

## Deployment

No deployment URL has been created yet. Deploy the project folder to Vercel or Netlify after installing dependencies and verifying the production build.
