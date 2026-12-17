# Cards Project

A responsive React + Vite job-card interface that displays company logos, job roles, employment types, experience levels, salaries, and locations.

## Features

- Displays multiple job cards dynamically
- Uses reusable React card components
- Responsive flex layout
- Company logos with image fallback
- Lucide React icons
- Built with React 19 and Vite 8

## Tech Stack

- React
- Vite
- JavaScript
- CSS
- Lucide React

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
npm install
```

### Run Locally

```bash
npm run dev
```

Open the local URL displayed by Vite, usually:

```text
http://localhost:5173/
```

## Build for Production

```bash
npm run build
```

To preview the production build:

```bash
npm run preview
```

## Project Structure

```text
src/
├── App.jsx             # Job data and card rendering
├── components/
│   └── Card.jsx        # Reusable job card component
├── index.css           # Global styles
├── main.jsx            # React entry point
└── assets/             # Images and static assets
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build |
| `npm run preview` | Preview builds locally |
| `npm run lint` | Runs ESLint |
