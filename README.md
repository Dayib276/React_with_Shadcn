# Student Feedback Tracker

A modern React application for collecting and managing student feedback, styled with Tailwind CSS and powered by Vite.

## Features
- Add, view, and delete student feedback entries
- Instant toast notifications using [sonner](https://sonner.emilkowal.ski/)
- Clean, responsive UI with reusable components
- Built with React 19, Vite, and Tailwind CSS

## Project Structure
```
student-feedback/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── FeedbackForm.jsx
│   │   ├── FeedbackList.jsx
│   │   ├── FeedbackItem.jsx
│   │   └── ui/
│   │       ├── alert.jsx
│   │       ├── button.jsx
│   │       ├── card.jsx
│   │       ├── input.jsx
│   │       └── textarea.jsx
│   ├── lib/
│   │   └── utils.js
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── package.json
├── vite.config.js
└── README.md
```

## Getting Started

1. **Install dependencies:**
	```sh
	pnpm install
	```
2. **Start the development server:**
	```sh
	pnpm run dev
	```
3. Open [http://localhost:5173](http://localhost:5173) in your browser.

## Scripts
- `pnpm run dev` — Start the Vite development server
- `pnpm run build` — Build for production
- `pnpm run preview` — Preview the production build
- `pnpm run lint` — Lint the codebase

## Dependencies
- [React](https://react.dev/)
- [Vite](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [sonner](https://sonner.emilkowal.ski/) (toast notifications)

## License

MIT License