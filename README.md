# IndeMarket 🛍️

[![Deploy to Firebase Hosting on merge](https://github.com/James-P-Dickson/IndeMarket/actions/workflows/firebase-hosting-merge.yml/badge.svg)](https://github.com/James-P-Dickson/IndeMarket/actions/workflows/firebase-hosting-merge.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![React 19](https://img.shields.io/badge/React-19.0.1-61dafb.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8.2-3178c6.svg)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.2.3-646cff.svg)](https://vitejs.dev/)
[![Tailwind CSS v4](https://img.shields.io/badge/TailwindCSS-v4.1-38bdf8.svg)](https://tailwindcss.com/)
[![Firebase](https://img.shields.io/badge/Firebase-v12-ffca28.svg)](https://firebase.google.com/)
[![Gemini AI](https://img.shields.io/badge/Google%20GenAI-Gemini%202.5%20Flash-4285f4.svg)](https://ai.google.dev/)

> **IndeMarket** is a modern, high-performance multi-vendor e-commerce platform designed to empower local merchants and independent sellers. It features intelligent AI product recommendations powered by Google Gemini, digital escrow transaction protection with automated anti-fraud validation, real-time seller messaging, and seamless Firebase cloud synchronization.

---

## 📑 Table of Contents

- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Repository Structure](#-repository-structure)
- [Quick Start & Installation](#-quick-start--installation)
- [Environment Variables](#-environment-variables)
- [Available Scripts](#-available-scripts)
- [Escrow & Security Engine](#-escrow--security-engine)
- [AI Recommendation Engine](#-ai-recommendation-engine)
- [CI/CD & Deployment](#-cicd--deployment)
- [Documentation Index](#-documentation-index)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Key Features

### 🛒 Buyer Experience
- **Smart Catalog & Filter Search**: Instant search autocomplete, multi-facet filtering (category, price range, condition, rating, seller verification status).
- **Gemini AI Product Recommendations**: Dynamic, context-aware product pairings and cross-sell insights generated in real time using Google Gemini 2.5 Flash.
- **Escrow-Protected Checkout**: Mobile money (Airtel Money, TNM Mpamba) and bank transfer support with automated verification, escrow custody tracking, and instant verifiable digital receipts.
- **Interactive Order Tracking**: Visual 4-stage order lifecycle status monitor (Escrow Confirmed → Packed → Dispatched → Delivered).
- **Interactive Buyer Tools**: Product comparison modal, price-drop alert toggles, wishlist management, seller Q&A, and authenticated customer reviews.

### 🏪 Seller Experience
- **Comprehensive Seller Dashboard**: Real-time sales analytics, revenue graphs via Recharts, inventory tracking, order dispatch queues, and customer review summaries.
- **Multi-Image Drag-and-Drop Uploader**: Fast image optimization, preview, reordering, and direct cloud storage linkage.
- **Real-Time Customer Inquiries**: Direct thread messaging between buyers and vendors with notification badges.
- **One-Click Escrow Verification**: Automated reference validation against known fraudulent patterns and instant dispatch of digital receipt notifications.

---

## 🏛 System Architecture

```mermaid
flowchart TD
    subgraph Client ["Client Layer (React 19 + Vite)"]
        UI[Tailwind CSS v4 & Lucide Icons]
        Router[React Router DOM v7]
        State[React Context & Global Store]
        UI --> Router
        Router --> State
    end

    subgraph Server ["Server Layer (Express.js)"]
        ViteDev[Vite Dev Middleware]
        StaticServe[Express Static Production Serve]
        Health[Health Endpoint /api/health]
        GeminiProxy[Gemini AI Engine /api/related-products]
    end

    subgraph Cloud ["Cloud & Third-Party Services"]
        GeminiAPI[Google Gemini 2.5 Flash API]
        FirebaseAuth[Firebase Authentication]
        Firestore[(Cloud Firestore Database)]
        GHA[GitHub Actions CI/CD]
        Hosting[Firebase Hosting]
    end

    Client <-->|REST API| Server
    Client <-->|SDK Queries| FirebaseAuth
    Client <-->|Real-Time Collections| Firestore
    GeminiProxy <-->|Structured JSON Prompts| GeminiAPI
    GHA -->|Automated Build & Deploy| Hosting
```

---

## 💻 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend Framework** | [React 19](https://react.dev/), [TypeScript](https://www.typescriptlang.org/), [Vite 6](https://vitejs.dev/) |
| **Routing & Navigation** | [React Router DOM v7](https://reactrouter.com/) |
| **Styling & UI Components** | [Tailwind CSS v4](https://tailwindcss.com/), [Motion (Framer Motion)](https://motion.dev/), [Lucide React](https://lucide.dev/), [clsx](https://github.com/lukeed/clsx), [tailwind-merge](https://github.com/dcastil/tailwind-merge) |
| **Data Visualization & Alerts**| [Recharts 3](https://recharts.org/), [React Hot Toast](https://react-hot-toast.com/) |
| **Backend & Middlewares** | [Express 4](https://expressjs.com/), [tsx](https://github.com/privatenumber/tsx), [esbuild](https://esbuild.github.io/) |
| **AI & LLM Services** | [@google/genai](https://www.npmjs.com/package/@google/genai) (Gemini 2.5 Flash) |
| **Database & Auth** | [Firebase SDK v12](https://firebase.google.com/) (Auth, Firestore, Hosting) |
| **CI / CD** | GitHub Actions (`firebase-hosting-merge.yml`, `firebase-hosting-pull-request.yml`) |

---

## 📂 Repository Structure

```
IndeMarket/
├── .github/
│   └── workflows/                # CI/CD deployment workflows for Firebase Hosting
├── docs/                         # Project technical & policy documentation
│   ├── API.md                    # Server API endpoint definitions & schemas
│   ├── ARCHITECTURE.md           # System architecture and data flow breakdown
│   ├── DATABASE_SCHEMA.md        # Cloud Firestore collections and indexes
│   ├── ESCROW_AND_PAYMENTS.md    # Escrow lifecycle, anti-fraud rules & receipts
│   └── DEPLOYMENT_AND_OPERATIONS.md # Deployment, environment & operations guide
├── public/                       # Static public assets (favicon, logos)
├── src/
│   ├── components/               # Modular UI components (Escrow, Reviews, Seller chat, etc.)
│   ├── lib/                      # Core utility libraries (firebase, fraudCheck, emailService)
│   ├── pages/                    # Route page components (Home, Cart, Checkout, Dashboard, etc.)
│   ├── App.tsx                   # Main application router
│   ├── index.css                 # Global Tailwind CSS directives
│   ├── main.tsx                  # React DOM bootstrap
│   ├── mockData.ts               # Local fallback mock datasets
│   └── store.tsx                 # Centralized React state management
├── .env.example                  # Template environment variables
├── .firebaserc                   # Firebase active project configuration
├── firebase.json                 # Firebase Hosting configuration & rewrites
├── firestore.rules               # Firestore security access control rules
├── package.json                  # Dependencies and build scripts
├── server.ts                     # Express server & Gemini API proxy
├── tsconfig.json                 # TypeScript compiler options
└── vite.config.ts                # Vite build and plugin configurations
```

---

## 🚀 Quick Start & Installation

### Prerequisites
- **Node.js**: `v20.x` or higher
- **npm** or **bun**
- A **Firebase Project** with Firestore and Authentication enabled
- A **Google Gemini API Key** (from [Google AI Studio](https://aistudio.google.com/))

### 1. Clone the repository
```bash
git clone https://github.com/James-P-Dickson/IndeMarket.git
cd IndeMarket
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure environment variables
Copy `.env.example` to `.env` and fill in your credentials:
```bash
cp .env.example .env
```
Edit `.env`:
```env
GEMINI_API_KEY="AIzaSy..."
APP_URL="http://localhost:3000"
```

### 4. Start the development server
```bash
npm run dev
```
The server will start at `http://localhost:3000`, serving both the Express backend API and the Vite React frontend with instant hot module replacement (HMR).

---

## ⚙️ Environment Variables

| Variable | Description | Required | Example |
| :--- | :--- | :---: | :--- |
| `GEMINI_API_KEY` | Google Gemini API key used by the `/api/related-products` endpoint | **Yes** | `AIzaSyD...` |
| `APP_URL` | Self-referencing base URL for API callbacks and host routing | Optional | `http://localhost:3000` |
| `PORT` | Listening port for the Express application (default: `3000`) | Optional | `3000` |

---

## 📜 Available Scripts

| Script | Command | Description |
| :--- | :--- | :--- |
| `npm run dev` | `tsx server.ts` | Runs the full stack (Express server + Vite HMR) in development mode. |
| `npm run build` | `vite build && esbuild server.ts ...` | Compiles client assets to `dist/` and bundles `server.ts` to `dist/server.cjs`. |
| `npm run start` | `node dist/server.cjs` | Runs the compiled production server. |
| `npm run lint` | `tsc --noEmit` | Validates TypeScript typing across the codebase without emitting files. |
| `npm run deploy:hosting` | `npm run build && firebase deploy --only hosting` | Builds the client and deploys directly to Firebase Hosting. |

---

## 🛡️ Escrow & Security Engine

IndeMarket safeguards transactions between buyers and independent vendors via a dedicated escrow protocol:

1. **Transaction Reference Validation**: The `fraudCheck` engine verifies mobile money (Airtel Money, TNM Mpamba) or bank transfer references against length criteria, regex constraints, repetitive patterns, and known blacklist tokens.
2. **Dual-Party Receipt Generation**: Once confirmed, `emailService` dispatches cryptographically referenced receipts (incorporating security hashes, confirmation timestamps, and breakdown totals) to both buyer and seller.
3. **Escrow Custody Status**: Funds remain under platform escrow protection until the buyer confirms physical receipt and inspection of the goods.

For comprehensive details, refer to [docs/ESCROW_AND_PAYMENTS.md](docs/ESCROW_AND_PAYMENTS.md).

---

## 🤖 AI Recommendation Engine

The recommendation pipeline integrates with **Gemini 2.5 Flash** through the Google GenAI SDK:
- **Endpoint**: `POST /api/related-products`
- **Catalog Context**: Evaluates current product metadata against candidate items in the catalog.
- **Structured Output**: Returns structured JSON with curated suggestions, match scores (78%–98%), and customized 1-sentence explanations.
- **Fail-Safe Fallback**: If `GEMINI_API_KEY` is not supplied or network errors occur, an automated category-matching algorithm returns fallback recommendations seamlessly.

For request/response schemas, refer to [docs/API.md](docs/API.md).

---

## 🚀 CI/CD & Deployment

Deployments to **Firebase Hosting** are automated using GitHub Actions:
- **Pull Requests**: Pull requests trigger `.github/workflows/firebase-hosting-pull-request.yml` to spin up isolated preview channels.
- **Main Branch Merge**: Pushes to `main` trigger `.github/workflows/firebase-hosting-merge.yml`, building production assets and deploying live to Firebase Hosting.

For full deployment instructions, see [docs/DEPLOYMENT_AND_OPERATIONS.md](docs/DEPLOYMENT_AND_OPERATIONS.md).

---

## 📚 Documentation Index

Detailed technical, architectural, and operational documentation is available in the [`docs/`](docs/) directory:

- [System Architecture](docs/ARCHITECTURE.md)
- [Server API Reference](docs/API.md)
- [Database Schema & Firestore Rules](docs/DATABASE_SCHEMA.md)
- [Escrow, Payments & Anti-Fraud](docs/ESCROW_AND_PAYMENTS.md)
- [Deployment & Operations Guide](docs/DEPLOYMENT_AND_OPERATIONS.md)
- [Contributing Guidelines](CONTRIBUTING.md)
- [Project Changelog](CHANGELOG.md)

---

## 🤝 Contributing

Contributions, bug reports, and feature requests are welcome! Please review [CONTRIBUTING.md](CONTRIBUTING.md) for branch naming conventions, commit guidelines, and pull request procedures.

---

## 📄 License

This project is licensed under the terms of the [MIT License](LICENSE).
