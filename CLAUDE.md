# CLAUDE.md

## Project Overview

**get-distance** — A React single-page application that calculates distances between two points on a grid and visualizes them with a line chart. The app lives entirely inside the `appjs/` subdirectory.

## Repository Structure

```
applabs/
├── CLAUDE.md
└── appjs/                  # React application root
    ├── package.json
    ├── .eslintrc.js         # ESLint config (Airbnb)
    ├── public/
    │   └── index.html       # HTML template (loads Bootstrap 4 via CDN)
    ├── src/
    │   ├── App.js           # Main component — all business logic lives here
    │   ├── App.test.js      # Smoke test (renders without crashing)
    │   ├── App.css           # Component styles
    │   ├── index.js          # Entry point, mounts <App /> to DOM
    │   ├── index.css         # Global styles
    │   ├── logo.svg          # React logo asset
    │   └── registerServiceWorker.js  # PWA service worker registration
    └── build/               # Production build output (generated)
```

## Tech Stack

- **React 16.2** — Class components (pre-hooks era)
- **react-scripts 1.0.17** — Create React App tooling
- **Recharts 1.0.0-beta.6** — Line chart visualization
- **Bootstrap 4.0.0-beta** — UI styling (loaded via CDN in `public/index.html`)
- **ESLint + Airbnb config** — Code linting

## Development Commands

All commands must be run from the `appjs/` directory:

```bash
cd appjs

# Install dependencies
npm install

# Start development server (localhost:3000)
npm start

# Run tests
npm test

# Production build
npm run build
```

## Code Conventions

- **Linting**: Airbnb ESLint config (`appjs/.eslintrc.js`)
- **Components**: Class-based (`extends Component`), not functional/hooks
- **State management**: Component-level `this.state` / `this.setState()`
- **Naming**: camelCase for methods and variables, PascalCase for components
- **Imports**: ES6 modules (`import`/`export default`)
- **Tests**: Colocated with source files, `*.test.js` naming, Jest + ReactDOM
- **Comments**: Written in Spanish explaining algorithm logic

## Architecture Notes

- **Single-component app**: `App.js` contains all UI rendering and distance calculation logic
- **DOM access**: Uses `document.getElementById()` to read input values (not React refs)
- **No backend/API**: Purely client-side; no HTTP calls, no database
- **No routing**: Single view with a form and chart

## Key File

`appjs/src/App.js` is the core file. It contains:
- `proccessPoints()` — reads two point inputs, resets state, triggers distance calculation
- `getDistance(input1, input2, index)` — calculates grid-based distance for a given axis
- `render()` — form with two text inputs, a result display, and a `<LineChart>`

Input format for points: space-separated coordinates (e.g., `0.3 5`).
