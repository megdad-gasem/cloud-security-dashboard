# Aegis Frontend — Cloud Security Center

React 18 + Vite 5 + Tailwind CSS 3.4 single-page app: dashboard, infrastructure topology, monitoring, security findings, IAM, incidents, logs, compliance, and reports, with global dark/light theming.

> **Data status:** the UI currently runs on the mock datasets in `src/data/`. `src/services/api.js` already calls the FastAPI backend for events, instances, and alerts when it is running, and falls back to mocks otherwise; infrastructure and monitoring resolve from local mocks until their API endpoints land. See the [root README](../README.md) for the full picture.

## Run it

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production bundle -> dist/
npm run preview  # serve the production build locally
```

## Structure

```
src/
  App.jsx            # fixed-viewport shell: Sidebar + TopBar + state-based page router
  index.css          # theme tokens (dark default, light via html.light), logo swap
  data/              # mock datasets: mockData, infrastructureData, monitoringMockData, pagesData
  services/api.js    # fetch layer for the FastAPI backend + mock fallbacks
  store/             # navigation/app state (securityCenter, transitions, actionTypes)
  utils/             # refreshBus
  components/        # dashboard widgets, infrastructure/, monitoring/, pages/
public/
  aegis-logo-dark.svg / aegis-logo-light.svg   # theme-aware sidebar logos
```

## Layout note

The shell is a fixed viewport (`h-screen`, no page scroll) designed for 1440×900 and up; smaller viewports compress rather than scroll.
