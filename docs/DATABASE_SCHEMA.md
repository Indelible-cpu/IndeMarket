# Cloud Firestore Database Schema

This document details the collections, document structures, and indexing expectations in Google Cloud Firestore for IndeMarket.

---

## Collections Overview

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ PRODUCTS : sells
    USERS ||--o{ WISHLIST : saves
    USERS ||--o{ PRICE_ALERTS : monitors
    PRODUCTS ||--o{ REVIEWS : receives
    ORDERS ||--|{ ORDER_ITEMS : contains
    INQUIRY_CONVERSATIONS ||--|{ INQUIRY_MESSAGES : contains
```

---

## 1. `users` Collection
Stores buyer and seller profiles.

- **Document ID**: Unique user ID (from Firebase Auth UID or generated ID).
- **Fields**:
  | Field | Type | Description |
  | :--- | :--- | :--- |
  | `id` | string | Unique user identifier |
  | `name` | string | Full name of the user |
  | `email` | string | Contact email address |
  | `phone` | string | Mobile phone number (used for delivery & SMS alerts) |
  | `address` | string | Physical delivery address |
  | `role` | string | `'buyer'` \| `'seller'` \| `'admin'` |
  | `storeName` | string (optional) | Registered shop name (for sellers) |
  | `storeDescription` | string (optional) | Bio or overview of merchant store |
  | `verified` | boolean | Verified seller badge indicator |
  | `createdAt` | string / timestamp | Account creation timestamp |

---

## 2. `products` Collection
Stores catalog items listed by merchants.

- **Document ID**: `productId` (e.g. `p1`, `prod_xyz`)
- **Fields**:
  | Field | Type | Description |
  | :--- | :--- | :--- |
  | `id` | string | Unique product identifier |
  | `name` | string | Title of product |
  | `price` | number | Price in local currency (MWK) |
  | `originalPrice` | number (optional) | Base price before discount/flash sale |
  | `category` | string | Primary category (e.g., Electronics, Fashion, Home) |
  | `description` | string | Detailed product specifications and overview |
  | `images` | array of strings | URLs to primary and secondary product images |
  | `sellerId` | string | Reference to `users.id` |
  | `sellerName` | string | Store name display snapshot |
  | `stock` | number | Inventory count remaining |
  | `rating` | number | Aggregated average rating (1.0 - 5.0) |
  | `reviewCount` | number | Total number of published reviews |
  | `tags` | array of strings | Searchable keywords |
  | `condition` | string | `'New'` \| `'Refurbished'` \| `'Used'` |
  | `createdAt` | string / timestamp | Listing creation date |

---

## 3. `orders` Collection
Tracks purchases and escrow transaction states.

- **Document ID**: `orderId`
- **Fields**:
  | Field | Type | Description |
  | :--- | :--- | :--- |
  | `id` | string | Unique order identifier |
  | `buyerId` | string | Reference to buyer `users.id` |
  | `buyerName` | string | Customer name snapshot |
  | `buyerEmail` | string | Customer email for receipts |
  | `buyerAddress` | string | Delivery destination |
  | `sellerId` | string | Reference to merchant `users.id` |
  | `items` | array of objects | Cart snapshot: `{ id, name, price, quantity, image }` |
  | `totalAmount` | number | Total order cost in MWK |
  | `status` | string | `'pending'` \| `'confirmed'` \| `'dispatched'` \| `'delivered'` \| `'cancelled'` |
  | `paymentMethod` | string | `'airtel_money'` \| `'tnm_mpamba'` \| `'bank_transfer'` |
  | `paymentReference` | string | Transaction reference number submitted by buyer |
  | `receiptNumber` | string (optional) | Formatted receipt ID (e.g. `REC-20261130-XYZ`) |
  | `securityHash` | string (optional) | Digital cryptographic verification hash |
  | `confirmedAt` | string (optional) | Timestamp of seller escrow verification |
  | `createdAt` | string / timestamp | Order placement timestamp |

---

## 4. `reviews` Collection
Verified product evaluations submitted by customers.

- **Document ID**: `reviewId`
- **Fields**:
  | Field | Type | Description |
  | :--- | :--- | :--- |
  | `id` | string | Unique review identifier |
  | `productId` | string | Reference to `products.id` |
  | `userId` | string | Reference to buyer `users.id` |
  | `userName` | string | Reviewer display name |
  | `rating` | number | Score between 1 and 5 |
  | `comment` | string | Written review text |
  | `verifiedPurchase` | boolean | Confirms reviewer completed an order for the product |
  | `createdAt` | string / timestamp | Submission timestamp |

---

## 5. `inquiry_conversations` & `inquiry_messages`
Manages buyer-to-seller direct messaging.

- **`inquiry_conversations` Document**:
  - `id`: Conversation ID
  - `productId`: Inquired product ID
  - `buyerId`: Buyer user ID
  - `sellerId`: Seller user ID
  - `lastMessage`: Preview text of the latest exchange
  - `updatedAt`: Timestamp of last activity

- **`inquiry_messages` Document**:
  - `id`: Message ID
  - `conversationId`: Reference to conversation
  - `senderId`: Author user ID
  - `text`: Message body
  - `createdAt`: Send timestamp

---

## 6. `wishlist` & `priceAlerts`
- **`wishlist`**: Stores mapped references of `userId` and saved `productId`.
- **`priceAlerts`**: Stores `userId`, `productId`, `targetPrice`, and `notificationEmail` for price reduction alerts.
