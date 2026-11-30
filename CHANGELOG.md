# Changelog

All notable changes to the IndeMarket platform will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

---

## [Unreleased]

### Added
- Comprehensive technical documentation suite (`README.md`, `ARCHITECTURE.md`, `API.md`, `DATABASE_SCHEMA.md`, `ESCROW_AND_PAYMENTS.md`, `DEPLOYMENT_AND_OPERATIONS.md`).
- Formal contributing guidelines (`CONTRIBUTING.md`) and repository license (`LICENSE`).

---

## [1.2.0] - 2026-11-30

### Added
- Automated Escrow Receipt email generator (`emailService.ts`) with dual-party HTML receipt dispatch.
- Verifiable receipt modal with digital security hashes and print capability (`EscrowReceiptModal.tsx`).
- Anti-fraud transaction reference engine (`fraudCheck.ts`) for mobile money and bank references.
- GitHub Actions CI/CD workflows for Firebase Hosting deployments (`firebase-hosting-merge.yml`, `firebase-hosting-pull-request.yml`).

---

## [1.1.0] - 2026-11-20

### Added
- Google Gemini 2.5 Flash AI recommendation engine proxy (`/api/related-products`).
- Automatic category fallback for offline and unconfigured environments.
- Product comparison modal and price drop notification toggles.
- Interactive multi-image uploader for seller product listings.

---

## [1.0.0] - 2026-07-28

### Added
- Initial release of the IndeMarket multi-vendor platform.
- Buyer catalog browsing, category filtering, search autocomplete, and cart management.
- Seller onboarding, dashboard analytics, inventory management, and direct customer messaging.
- Cloud Firestore integration and basic security rules.
