# Professional Full-Stack Internship Report: Multi-Client Service Marketplace

## 1. Project Overview & Executive Summary
This report documents the design, architecture, and implementation of **GlassMarket**, a Multi-Client Service Marketplace platform completed during my Senior Full-Stack Development internship. The project facilitates transaction flows between three core stakeholders:
- **Customers**: Browse professional catalog listings, select slot times, execute mock Stripe payments, manage active bookings, and submit reviews.
- **Merchants**: Author catalog service listings with pricing, configure availability matrices, accept orders, complete reservations, and track dashboard revenues.
- **Administrators**: Verify newly registered merchants, resolve payment escrow disputes, manage categories, and audit platform KPIs.

To deliver an exceptional user experience, the frontend was styled using a custom **Glassmorphism Design System** featuring glowing ambient drop shadows, translucent panels, neon border highlights, and dark-mode-first styling.

---

## 2. Technical Architecture & System Topography
The system implements a classic decoupled client-server architecture:

```mermaid
graph TD
  Client[React SPA Frontend] <-->|HTTPS / JSON / JWT| API[Node.js + Express API Backend]
  API <-->|Mongoose Driver| DB[(MongoDB Database / JSON File Fallback)]
```

### Key Frameworks & Dependencies:
- **Frontend**: React.js (Scaffolded with Vite), React Router DOM (Routing & Guards), and Lucide React (vector icons).
- **Backend**: Node.js + Express (REST endpoint management), JWT (jsonwebtoken for stateless authentication), bcryptjs (hashing credential passwords), and CORS.
- **Database**: MongoDB (Mongoose Object Document Model) with a built-in JSON file fallback system to guarantee out-of-the-box local execution.

---

## 3. Database Schema Design
The database structure consists of five relational models:

### 3.1 User Model
Stores all credentials and profile data for customers, merchants, and admins.
- `name` (String, Required)
- `email` (String, Required, Unique)
- `password` (String, Required)
- `role` (String: `'customer'`, `'merchant'`, `'admin'`)
- `status` (String: `'pending'`, `'approved'`, `'suspended'`)
- `bio` (String)
- `avatar` (String URL)
- `merchantDetails` (Sub-document containing `businessName`, `category`, `rating` (Number), `reviewsCount` (Number))

### 3.2 Service Model
Represents the professional catalog items.
- `merchant` (ObjectId ref User)
- `title` (String, Required)
- `description` (String, Required)
- `price` (Number, Required)
- `category` (String, Required)
- `images` (Array of Strings)
- `availability` (Sub-document containing `days` (Array of days) and `hours` (Array of hours))

### 3.3 Order Model
Controls booking states and escrow transactions.
- `customer` (ObjectId ref User)
- `service` (ObjectId ref Service)
- `merchant` (ObjectId ref User)
- `price` (Number)
- `scheduledDate` (Date)
- `scheduledSlot` (String)
- `status` (String: `'pending'`, `'accepted'`, `'completed'`, `'disputed'`, `'refunded'`)
- `disputeReason` (String)
- `paymentId` (String)

### 3.4 Review Model
Handles professional rating feedback.
- `order` (ObjectId ref Order)
- `service` (ObjectId ref Service)
- `customer` (ObjectId ref User)
- `rating` (Number, 1 to 5)
- `comment` (String)

### 3.5 Category Model
Represents searchable taxonomy.
- `name` (String, Unique)
- `description` (String)
- `icon` (String)

---

## 4. RESTful API Documentation

### 4.1 Authentication Router (`/api/auth`)
- `POST /register`: Creates a customer account (approved status) or merchant application (pending status).
- `POST /login`: Validates credentials, checks approval queue, and yields a JWT token.
- `GET /profile`: Retrieves the active JWT user context.
- `PUT /profile`: Updates profile bio details, avatar selections, and business titles.

### 4.2 Services Router (`/api/services`)
- `GET /`: Search and filter catalog services by category and keyword keywords.
- `GET /categories`: Fetch all category tax documents.
- `GET /my`: Fetch current merchant's catalog listings (Merchant protected).
- `GET /:id`: Retrieve specific service parameters, including merchant info and reviews.
- `POST /`: List a new service (Merchant protected).
- `PUT /:id`: Modify an existing service card (Merchant protected).
- `DELETE /:id`: Remove a service from the active directory (Merchant protected).

### 4.3 Orders Router (`/api/orders`)
- `POST /`: Place a service booking with slot selection. Simulates Stripe checkout verification.
- `GET /bookings`: Retrieve customer booking history (Customer protected).
- `GET /merchant`: Retrieve incoming professional orders (Merchant protected).
- `PUT /:id/status`: Update booking statuses (Accept, Complete, Dispute).
- `PUT /:id/dispute`: Submit a dispute claim on an order (Customer protected).

### 4.4 Reviews Router (`/api/reviews`)
- `POST /`: Submit feedback review rating. Automatically updates merchant averages (Customer protected).
- `GET /service/:serviceId`: Fetch all ratings on a given service.

### 4.5 Admin Control Router (`/api/admin`)
- `GET /users`: List all users (Admin protected).
- `PUT /users/:id/status`: Change user status (approve, suspend).
- `GET /disputes`: List disputed orders under platform escrow lock.
- `PUT /disputes/:id/resolve`: Resolve dispute via customer refund or merchant payout.
- `POST /categories`: Create custom category.
- `DELETE /categories/:id`: Remove category.
- `GET /analytics`: Retrieve platform metrics summary and weekly volume charts.

---

## 5. UI/UX Design System: Glassmorphism Theme
The UI/UX is built using a custom vanilla CSS variables token system mapping high-fidelity visual styling.

### Styling Elements:
1. **Translucency & Blurs**: Panels use a semi-transparent white backdrop `rgba(255, 255, 255, 0.05)` with `backdrop-filter: blur(16px) saturate(180%)`.
2. **Neon Glowing Borders**: Border colors default to a thin white gradient `rgba(255, 255, 255, 0.08)`. On input selection or highlight glows, borders transition to neon violet `#a855f7` or cyan `#06b6d4` with drop shadows.
3. **Animated Ambient Backdrops**: High blur floating circle shapes translate across the layout asynchronously using CSS keyframe float loops.
4. **Custom Typography**: Imported Google fonts (Outfit for prominent headings, Inter for high readability body texts).

---

## 6. Escrow Flow & Dispute Resolution Mechanism
A major challenge in multi-client marketplaces is financial safety. GlassMarket addresses this via a **Platform Escrow System**:

```mermaid
sequenceDiagram
  Customer->>Platform: Books Service (Stripe simulated check)
  Note over Platform: Funds held in Escrow (Status: Pending)
  Merchant->>Platform: Accepts order (Status: Accepted)
  Merchant->>Customer: Fulfills service
  Merchant->>Platform: Marks completed (Status: Completed)
  alt Escrow Released
    Note over Platform: Payout released to Merchant
  else Dispute Raised
    Customer->>Platform: Raises dispute (Status: Disputed)
    Note over Platform: Escrow Locked. Admin reviews evidence
    Admin->>Platform: Resolves dispute (Refund Client OR Payout Merchant)
  end
```

---

## 7. Performance & Security Best Practices
- **JWT Authentication**: Secure stateless authentication using HTTP headers.
- **Pass Hash Protection**: Password salt hashing using bcryptjs.
- **Dynamic Connection Resilience**: The database module connects to MongoDB Atlas by default. In case of network drops or absence of a local mongod server, it automatically redirects CRUD statements to a local file JSON buffer, ensuring zero configuration runs.
- **Input Cleaning**: Strong validation filters in the order booking and payment routes protect backend controllers.

---

## 8. Conclusion & Core Learnings
This internship project successfully demonstrated how complex business logic (e.g. multi-user roles, transaction scheduling, admin arbitration) can be unified into a modern web application. Designing the custom glassmorphism stylesheet provided experience with advanced CSS filters, and constructing the MongoDB fallback system highlighted the importance of user-friendly developer operations.
