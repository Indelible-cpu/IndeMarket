# Deployment & Operations Guide

This document describes how to build, test, and deploy IndeMarket across development and production environments.

---

## 1. Local Development Setup

### Installation
Clone the repository and install project packages:
```bash
npm install
```

### Environment Configuration
Create a `.env` file at the root:
```env
GEMINI_API_KEY="your-google-ai-studio-api-key"
APP_URL="http://localhost:3000"
NODE_ENV="development"
PORT=3000
```

### Running Locally
```bash
npm run dev
```
The application runs as a hybrid Vite + Express server. Changes to React components hot-reload instantly.

---

## 2. Production Build Pipeline

To compile the application for production:
```bash
npm run build
```
This script executes two primary operations:
1. `vite build`: Compiles all TypeScript, React JSX, and Tailwind CSS assets into optimized static bundles under `/dist`.
2. `esbuild server.ts`: Bundles the Express server and its Node dependencies into a single CommonJS artifact (`dist/server.cjs`).

### Starting the Production Server
```bash
npm start
```
The production server serves static client files from `/dist` and exposes `/api` routes on port `3000`.

---

## 3. Firebase Hosting & CI/CD Deployment

IndeMarket is preconfigured for continuous deployment to Firebase Hosting via GitHub Actions.

### Workflows
Located under `.github/workflows/`:
1. **`firebase-hosting-pull-request.yml`**:
   - Triggers on pull requests targeting `main`.
   - Runs `npm run build`.
   - Provisions an ephemeral Firebase preview URL to verify changes.
2. **`firebase-hosting-merge.yml`**:
   - Triggers when commits merge into `main`.
   - Builds assets and deploys directly to the live Firebase production channel.

### Manual Firebase Deployment
If you have the Firebase CLI configured with administrative access:
```bash
npm run deploy:hosting
```

---

## 4. Operational Monitoring & Diagnostics

- **Health Check Endpoint**: Continuous monitoring tools (e.g. UptimeRobot, Cloud Monitoring) can poll `GET /api/health` to confirm process responsiveness.
- **Log Inspection**: Server logs output to stdout. In cloud environments, runtime errors and unhandled exceptions are surfaced via Firebase / Cloud Run console output.
