# System Architecture & Technical Specifications

This document outlines the architectural design, component composition, and data flow of the IndeMarket platform.

---

## 1. High-Level Architecture Overview

IndeMarket is architected as a hybrid Single Page Application (SPA) with a lightweight Node.js/Express server layer:

1. **Client Tier**:
   - Built on React 19 and TypeScript, powered by Vite.
   - Styled with Tailwind CSS v4 and animated using Framer Motion (`motion`).
   - Client routing via React Router DOM v7.
   - Global state orchestrated via React Context in `src/store.tsx`.

2. **Server Tier**:
   - Built with Express 4 in `server.ts`.
   - In development, serves as a Vite middleware proxy enabling rapid Hot Module Replacement (HMR).
   - In production, bundles into a standalone CommonJS bundle (`dist/server.cjs`) via `esbuild` and serves the static production build alongside REST endpoints.
   - Hosts the Gemini AI proxy endpoint (`/api/related-products`) to protect API credentials on the server side.

3. **Cloud & Persistence Tier**:
   - **Authentication**: Firebase Authentication for user and seller sessions.
   - **Database**: Cloud Firestore storing products, orders, reviews, inquiries, alerts, and wishlists.
   - **Static & App Hosting**: Firebase Hosting integrated with GitHub Actions CI/CD.

---

## 2. Directory Layout & Modular Structure

```
src/
├── components/          # Reusable UI elements
│   ├── EscrowReceiptModal.tsx          # Verifiable receipt modal & print generator
│   ├── FlashSaleSection.tsx            # Limited-time discount showcase
│   ├── Layout.tsx                      # Global navigation bar, header & footer
│   ├── MultiImageUploader.tsx          # Drag-and-drop seller image handling
│   ├── OrderTrackingVisualization.tsx  # 4-stage visual milestone tracker
│   ├── PriceDropToggle.tsx             # Buyer price notification subscription
│   ├── ProductComparisonModal.tsx      # Side-by-side product attribute compare
│   ├── ProductQuestionsAndAnswers.tsx  # Community & seller Q&A thread
│   ├── ProductReviewsSection.tsx       # Verified buyer ratings & reviews
│   ├── SearchAutocomplete.tsx          # Instant search dropdown
│   └── SellerMessaging.tsx             # Direct buyer-to-vendor communication
├── lib/                 # Core domain services
│   ├── emailService.ts                 # Dual-party receipt generation & email dispatch
│   ├── firebase.ts                     # Firebase app & Firestore initialization
│   ├── fraudCheck.ts                   # Transaction reference validation engine
│   └── mockDataService.ts              # Fallback dataset persistence
└── pages/               # Top-level view routes
    ├── BecomeSeller.tsx                # Merchant onboarding flow
    ├── Cart.tsx                        # Shopping cart management
    ├── Checkout.tsx                    # Multi-step checkout & payment reference
    ├── Home.tsx                        # Landing page & featured collections
    ├── Login.tsx & Register.tsx        # Authentication forms
    ├── Orders.tsx                      # Customer order tracking
    ├── ProductDetail.tsx               # Product overview & AI recommendations
    ├── Profile.tsx                     # Account details & security settings
    ├── Search.tsx                      # Filterable catalog search
    ├── SellerDashboard.tsx             # Merchant inventory & sales analytics
    └── StaticPages.tsx                 # Legal, support & company information
```

---

## 3. Core Subsystems

### A. Escrow & Order Lifecycle Subsystem
- **Stage 1 (Pending Verification)**: Buyer places order and provides bank or mobile money transaction reference.
- **Stage 2 (Escrow Confirmed)**: Reference passes `fraudCheck.ts` heuristics. The seller confirms the payment. An automated receipt payload is prepared by `emailService.ts` and cryptographically hashed.
- **Stage 3 (Dispatched)**: Seller packages and dispatches the goods, providing courier details.
- **Stage 4 (Delivered & Released)**: Buyer receives and inspects the product, releasing funds to the seller's account balance.

### B. Gemini AI Recommendation Engine
- Triggered on product detail page views.
- Sends current item attributes and the candidate product catalog to `POST /api/related-products`.
- Executes structured prompting with schema validation on Gemini 2.5 Flash.
- Returns personalized pairings, relevance reasoning, and match confidence scores.
- Includes automated graceful fallback to category clustering if offline or if no API key is provided.

### C. State Management
- Global store is centralized in `src/store.tsx`.
- Synchronizes with Firestore collections when online; falls back to local storage and curated mock records when offline.
