# PLUMBEASE — Professional Smart Plumbing & Drainage Intelligence Platform

> **Smart Plumbing. Intelligent Drainage. Faster Assistance.**

PLUMBEASE is a full-stack, mobile-responsive Progressive Web App (PWA) connecting **Customers**, **Plumbers**, **Administrators**, and **ESP32 dual-flow drainage hardware** on a single Node.js + Express + SQLite + Socket.IO backend.

---

## Technology Stack

- **Frontend:** React 18, Vite, React Router, Recharts, Leaflet + OpenStreetMap, Lucide Icons, PWA (`manifest.webmanifest` + `sw.js`)
- **Backend:** Node.js, Express, Socket.IO, Multer, JWT (`jsonwebtoken`), `bcryptjs`, Helmet
- **Database:** SQLite via built-in `node:sqlite` (`DatabaseSync` — zero native build dependencies)
- **Hardware Telemetry:** Direct ESP32 HTTP REST API (`POST /api/iot/readings`) — no Blynk or Node-RED required

---

## Project Structure

```text
client/
  public/           # PWA manifest, service worker (sw.js), icon.svg
  src/
    components/     # AppShell, CameraCapture, MapPicker, NotificationBell, IssueAnalysisPanel, etc.
    pages/          # LandingPage, AuthPage, TrackPublicPage
    customer/       # CustomerDashboard, ComplaintForm, CustomerProfile
    plumber/        # PlumberDashboard, PlumberProfile
    admin/          # AdminDashboard
    analytics/      # LiveSensorDashboard, ExperimentalModules (PIPE-HEALTH, WASTE-IDENTIFY, BLOCKAGE-LOCALIZE)
    services/       # api.js, socket.js, authContext.jsx, geo.js, notifications.js
    styles/         # index.css (Navy, White, Teal responsive design system)
server/
  routes/           # authRoutes, complaintRoutes, plumberRoutes, iotRoutes, analyticsRoutes, adminRoutes, notificationRoutes
  controllers/      # Route handlers and validation
  services/         # allocationService, sensorCalcService, blockageService, experimentalService, issueAnalysisService, geoService
  middleware/       # authMiddleware, uploadMiddleware, errorMiddleware
  database/         # db.js, schema.sql, seed.js
  iot/              # esp32Adapter.js
  notifications/    # socketManager.js, notificationService.js
  tests/            # apiSmokeTest.js
uploads/            # Uploaded issue photos/videos and repair photos
esp32/              # Sample Arduino HTTPClient sketch + API_CONTRACT.md
.env.example        # Environment variable template
package.json        # Root scripts
```

---

## Exact Installation & Setup Instructions

### 1. Prerequisites

- **Node.js v22.5+ / v24+ / v26+** (built-in `node:sqlite` support; tested on Node `v26.14.0`)
- **npm**

### 2. Install Dependencies

From the project root:

```bash
npm run install:all
```

*(On Windows PowerShell if `npm.ps1` execution policy blocks scripts, use `npm.cmd run install:all`.)*

### 3. Configure Environment Variables

Copy `.env.example` to `.env` and set strong values:

```env
PORT=5000
NODE_ENV=development
JWT_SECRET=replace_with_a_strong_random_secret_at_least_32_chars
CLIENT_ORIGIN=http://localhost:5173
DB_PATH=./server/database/plumbease.db
ESP32_API_KEY=your_secure_esp32_device_api_key
OFFER_TIMEOUT_SECONDS=45
MAX_SEARCH_RADIUS_KM=50
ALLOW_DEMO_LOGIN=true
```

#### Optional Credentials
- **Background Web Push (VAPID):** In-app Socket.IO alerts and foreground Browser `Notification` API work immediately without external credentials. To enable background Web Push when the browser tab is closed, generate VAPID keys and set `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, and `VAPID_SUBJECT` in `.env`.
- **Demo Accounts:** When `ALLOW_DEMO_LOGIN=true` in development, the Auth page displays quick sign-in buttons for the seeded fictional demonstration accounts (10 fictional plumbers, 1 sample customer, 1 demo admin). Never enable `ALLOW_DEMO_LOGIN=true` in production.

### 4. Build & Run

**Development mode (backend + Vite dev server):**

```bash
npm run dev
```

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:5000`

**Production build (single-server serving):**

```bash
npm run build
npm start
```

### 5. Run Automated Smoke Tests

```bash
npm run test:api
```

---

## ESP32 Hardware Integration

- Keep your existing ESP32 firmware and pulse-counting logic intact.
- See [esp32/API_CONTRACT.md](esp32/API_CONTRACT.md) and [esp32/plumbease_esp32_client.ino](esp32/plumbease_esp32_client.ino) for the HTTP REST payload contract, adaptable field aliases, and example Arduino `HTTPClient` sketch.
- Camera and Geolocation Web APIs require **HTTPS** in production or **`http://localhost`** during local testing.
