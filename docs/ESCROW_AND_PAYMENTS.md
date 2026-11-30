# Escrow, Payments & Anti-Fraud Architecture

This guide describes how IndeMarket handles peer-to-peer and marketplace transactions, safeguards funds, validates payment references, and issues verifiable digital receipts.

---

## 1. The Escrow Transaction Model

In high-trust peer commerce, buyers fear paying without receiving goods, while sellers fear delivering items without guaranteed payment. IndeMarket resolves this tension using an **Escrow Protection Pipeline**:

```
[Buyer Places Order] 
        ↓
(Submits Payment Ref: Mobile Money / Bank Transfer)
        ↓
[Anti-Fraud Heuristic Engine] 
        ↓
(Verified? Yes) → [Funds Held in Escrow Custody]
        ↓
[Seller Packs & Dispatches Product]
        ↓
[Buyer Receives & Inspects Product]
        ↓
[Escrow Released to Seller Balance]
```

### Supported Payment Channels
1. **Airtel Money** (Malawi)
2. **TNM Mpamba** (Malawi)
3. **National Bank / Standard Bank Transfers**

---

## 2. Anti-Fraud Validation Engine

Before an order can transition into verified escrow status, the submitted transaction reference is processed through `src/lib/fraudCheck.ts`.

### Heuristic Checks:
- **Null & Type Sanitization**: Ensures input is a non-empty string.
- **Minimum Length**: Rejects codes shorter than 6 characters (standard telco/bank SMS references require at least 6–10 characters).
- **Blacklist Filter**: Disallows known mock strings, lazy inputs, and sequential placeholders (e.g. `123456`, `000000`, `test`, `demo`, `payment`, `fake`, `qwerty`).
- **Character Whitelist**: Enforces regex `^[a-zA-Z0-9\-_/\s]+$` to block code injection or malicious payloads.
- **Repetitive Pattern Detection**: Rejects single repeated characters such as `AAAAAA` or `888888`.
- **Confidence Scoring**: Returns a confidence score (0 to 100) alongside structured failure reasons when an invalid pattern is flagged.

---

## 3. Automated Dual-Party Digital Receipt System

When an order reference is confirmed by the seller:

1. **Receipt Generation**:
   - `emailService.ts` computes an official receipt identifier (e.g., `REC-20261130-9A2F`).
   - A digital security hash is derived from the order ID, receipt number, confirmation timestamp, and order total.
2. **HTML Email Templates**:
   - **Buyer Receipt**: Itemized summary, verified reference acknowledgment, delivery address, and seller contact details.
   - **Seller Escrow Notification**: Confirms that buyer payment has been validated and instructs the vendor to begin shipping.
3. **Interactive In-App Receipt Modal**:
   - The buyer can open `EscrowReceiptModal.tsx` directly from the Orders page.
   - Features digital watermark verification, QR code verification stub, and native browser print/save-as-PDF support.

---

## 4. Dispute Resolution & Protection Guarantees

- **7-Day Inspection Guarantee**: Buyers have a standard inspection period upon delivery to verify item condition.
- **Defective / Non-Delivered Goods**: If a package does not arrive or substantially departs from its description, the buyer can flag the order to withhold escrow release.
- **Seller Protection**: Once delivery is confirmed by tracking or buyer acknowledgment, the release is irreversible.
