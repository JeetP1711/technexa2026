# TechNexa '26

The event website for Tech Nexa '26, a two-day innovation hackathon organized by third-year IT students at JG University.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=white)

## What's on the site

- **About** the event and its focus on original, on-site work
- **Event structure**, from registration and screening to the final presentation
- **Rules**, team composition and roles
- **Evaluation criteria** used by the faculty panel
- **Registration** through a linked Google Form
- Responsive layout with dark and light themes

## Getting started

```bash
git clone https://github.com/JeetP1711/technexa2026.git
cd technexa2026
npm install
npm run dev
```

| Command | Purpose |
| --- | --- |
| `npm run build` | Production build |
| `npm run lint` | Run ESLint |
| `npm run test` | Run Vitest |

## Project structure

```text
src/
  components/   One file per page section, plus shadcn/ui components
  hooks/        Theme handling
  pages/        Landing page and 404
```

Event details such as team size, fees and rules are plain arrays at the top of each section file, so they can be changed without touching the layout.

## Tech stack

React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui and Framer Motion.

---

Built by [Jeet Patel](https://github.com/JeetP1711)
