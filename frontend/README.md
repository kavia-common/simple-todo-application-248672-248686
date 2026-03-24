# Frontend (React)

This is the frontend web UI for the project. It is a Create React App (CRA) application.

At the moment, the application renders a simple page with a light/dark theme toggle. It does not yet implement todo CRUD (add/complete/delete) or filtering.

## Features

The current implemented features are:

- A single-page React UI rendered by CRA.
- Light/dark theme toggle that sets the `data-theme` attribute on the root `<html>` element.
- Basic responsive styling for the theme toggle button.

## Setup

### Prerequisites

You need:

- Node.js (LTS recommended)
- npm

### Install dependencies

From the `frontend/` directory:

```bash
npm install
```

### Run the app (development)

```bash
npm start
```

Then open:

- http://localhost:3000

## Available scripts

All scripts are defined in `frontend/package.json`.

### `npm start`

Runs the app in development mode using `react-scripts start`.

### `npm test`

Runs tests using `react-scripts test`.

Note that CRA runs the test runner in watch mode by default.

### `npm run build`

Builds the app for production to the `build/` folder using `react-scripts build`.

### `npm run eject`

Ejects CRA configuration using `react-scripts eject`. This is generally not reversible.

## Usage

When the application is running:

1. Use the theme toggle button in the top-right corner of the page to switch between light and dark mode.
2. The selected theme is applied by updating the `data-theme` attribute on the document root element.

## Environment variables

Create React App only exposes environment variables to the browser bundle when they are prefixed with `REACT_APP_`.

This container defines the following environment variables (as per the `.env` contract for this frontend). The current UI does not necessarily use them yet, but they are documented here so they can be configured consistently across environments.

### API and URL configuration

- `REACT_APP_API_BASE`: Base URL for HTTP API calls if/when the frontend integrates with an API.
- `REACT_APP_BACKEND_URL`: Backend base URL, if a backend service exists in your deployment.
- `REACT_APP_FRONTEND_URL`: Public base URL where this frontend is hosted.
- `REACT_APP_WS_URL`: WebSocket URL, if/when realtime features are added.

### Runtime and build flags

- `REACT_APP_NODE_ENV`: Environment indicator for the frontend build/runtime. (CRA also provides `NODE_ENV` internally, but this documents the container contract.)
- `REACT_APP_NEXT_TELEMETRY_DISABLED`: Reserved flag typically used to disable Next.js telemetry. This CRA app does not use Next.js, but the variable may be present in shared deployment environments.
- `REACT_APP_ENABLE_SOURCE_MAPS`: Toggle source map generation/availability depending on your build pipeline.

### Server/hosting configuration

- `REACT_APP_PORT`: Port you intend the frontend to run on in your environment. (CRA development server usually uses `3000` unless overridden.)
- `REACT_APP_TRUST_PROXY`: Proxy trust configuration for certain hosting setups (typically relevant when the app is behind a reverse proxy).

### Observability and diagnostics

- `REACT_APP_LOG_LEVEL`: Logging verbosity level intended for the frontend’s logging behavior.
- `REACT_APP_HEALTHCHECK_PATH`: A path intended for health checks (commonly relevant to a hosting platform or reverse proxy).

### Feature management

- `REACT_APP_FEATURE_FLAGS`: Serialized feature flags (format depends on the consuming code, e.g., JSON string) to toggle frontend features.
- `REACT_APP_EXPERIMENTS_ENABLED`: Boolean-like flag to enable experimental features.

### Example `.env`

```bash
REACT_APP_API_BASE=http://localhost:8080
REACT_APP_FRONTEND_URL=http://localhost:3000
REACT_APP_WS_URL=ws://localhost:8080
REACT_APP_LOG_LEVEL=info
```

## Notes

- CRA requires the `REACT_APP_` prefix for variables to be available in the browser bundle.
- Changes to `.env` typically require restarting the dev server (`npm start`) to take effect.
