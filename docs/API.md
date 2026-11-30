# API Reference Specification

The IndeMarket backend service runs on Express (`server.ts`) and provides server-side utilities, health diagnostics, and an AI recommendation proxy.

---

## Base URL
- **Local Development**: `http://localhost:3000`
- **Production**: Configured domain or Firebase Hosting proxy target.

---

## Endpoints

### 1. Health Diagnostic Check
Returns server availability status.

- **URL**: `/api/health`
- **Method**: `GET`
- **Headers**: `None required`
- **Success Response**:
  - **Code**: `200 OK`
  - **Payload**:
    ```json
    {
      "status": "ok"
    }
    ```

---

### 2. AI Related Products Recommendation
Analyzes a focal product against an array of candidate catalog items using the Gemini 2.5 Flash model and returns ranked cross-sell recommendations with structured rationales.

- **URL**: `/api/related-products`
- **Method**: `POST`
- **Headers**:
  - `Content-Type: application/json`

#### Request Body Schema
```json
{
  "currentProduct": {
    "id": "prod_101",
    "name": "Wireless Noise-Cancelling Headphones",
    "category": "Electronics",
    "price": 129000,
    "description": "High fidelity over-ear Bluetooth headphones with active noise cancellation.",
    "tags": ["audio", "wireless", "electronics"]
  },
  "candidateProducts": [
    {
      "id": "prod_102",
      "name": "Bluetooth Audio Transmitter",
      "category": "Electronics",
      "price": 32000,
      "description": "Compact aptX low-latency adapter.",
      "tags": ["audio", "bluetooth", "adapter"]
    },
    {
      "id": "prod_103",
      "name": "Hard Shell Headphone Travel Case",
      "category": "Accessories",
      "price": 15000,
      "description": "Shockproof EVA storage case.",
      "tags": ["accessories", "travel", "protection"]
    }
  ]
}
```

#### Response Body Schema (Success - 200 OK)
```json
{
  "summaryInsight": "Curated audio accessories and protective gear to enhance your listening experience.",
  "recommendations": [
    {
      "productId": "prod_103",
      "reason": "Provides essential drop and dust protection for your over-ear headphones during daily commute.",
      "matchScore": 94
    },
    {
      "productId": "prod_102",
      "reason": "Enables seamless wireless connection to older audio equipment and airplane jacks.",
      "matchScore": 88
    }
  ],
  "aiGenerated": true
}
```

#### Fallback Behavior
If `GEMINI_API_KEY` is not present, contains placeholder text, or if the Gemini service encounters a network timeout, the endpoint automatically switches to deterministic fallback logic:
- Matches products sharing the same `category`.
- Sets `aiGenerated: false`.
- Responds with `200 OK` and a default match score of `85` to ensure frontend continuity.

#### Error Responses
- **400 Bad Request**:
  ```json
  {
    "error": "Missing currentProduct parameter"
  }
  ```
