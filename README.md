<<<<<<< HEAD
# ☕ Brew Go: Frontend
=======
# Brew Go
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

Brew Go is a mobile-first coffee ordering **Progressive Web App (PWA)**. Customers can browse the menu, order ahead for pickup or delivery, pay online, reorder favorites, and earn rewards. It also works offline for browsing the menu and viewing the saved cart.

Built for **ITE101: Mobile Application Development, Final Project** (mobile-first E-Commerce PWA with React + Vite).

| | |
| --- | --- |
<<<<<<< HEAD
| 🌐 Live app | `<your-site>.netlify.app` |
| 🔌 Backend API | `/api/v1` |
| 🎥 Backup demo video | `<link-to-screen-recording>` |
=======
| Live app | `https://projectfinals-dublin.netlify.app` |
| Backend API | `https://new-folder-t1n5.onrender.com/api/v1` |
| Backup demo video | `<link-to-screen-recording>` |
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

This repository contains the **frontend only**. It talks to the Brew Go Express.js REST API (`/api/v1`) and never contacts the payment provider (Maya) or any AI service directly.

---

<<<<<<< HEAD
## ✨ Features
=======
## Features
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

- **Menu / Dashboard**: search, Hot / Iced / Pastries tabs, and filters stored in the URL so Back and shared links work
- **Product details**: options, quantity stepper, add to cart
- **Cart sheet**: popup bottom sheet with coupon support; totals are always calculated by the server
- **Checkout**: pickup (ASAP or scheduled) or delivery, E-Wallet / Card / Cash (pay at counter, pickup only)
- **Maya payment flow**: redirect to the hosted checkout page, then verify the result with the backend
- **Orders**: history, order details, cancel, reorder
- **Rewards**: points, rewards catalog, redeemable coupons, daily streak check-in, history
- **Favorites**, **Notifications**, **Profile** (including saved payment methods), **Contact**
- **AI Assistant**: describe what you're craving and get menu recommendations (labeled "AI-Assisted", with an automatic keyword-search fallback)
- **Auth**: register / login with email or phone, Terms of Service and Privacy Policy acceptance, protected routes
- **PWA**: installable, app-shell precache, update prompt, offline banner

---

<<<<<<< HEAD
## 🧰 Tech Stack

| Area | Tools |
| --- | --- |
| UI | React 19 |
| Routing | React Router 7 (with route-level code splitting via `React.lazy`) |
| Build tool | Vite 8 |
| PWA | `vite-plugin-pwa` (Workbox) |
| State | React Context (Auth, Cart, Favorites, Toast, Network status) |
| Styling | Plain CSS (`src/index.css`) |
| Hosting | Netlify over HTTPS (SPA rewrites included) |

---

## 🚀 Getting Started
=======
## Tech Stack

| Area | Tools |
| --- | --- |
| UI | React |
| Routing | React Router |
| Build tool | Vite |
| PWA | `vite-plugin-pwa` (Workbox) |
| State | React Context (Auth, Cart, Favorites, Toast, Network status) |
| Styling | Plain CSS (`src/index.css`) |
| Hosting | Netlify over HTTPS |

---

## Getting Started
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- npm
- A running Brew Go API (local or deployed)

### Installation

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd frontend

# 2. Install dependencies
npm install

# 3. Create your environment file
cp .env.example .env
```

### Environment variables

Edit `.env`:

```env
<<<<<<< HEAD
# Only the PUBLIC base URL of your Express API. Never put secret keys in this frontend.
VITE_API_BASE_URL=https://your-api-host.onrender.com/api/v1
```

For a local backend, use something like `http://localhost:3000/api/v1`.

> ⚠️ Anything prefixed with `VITE_` is bundled into the app and visible to users. Do **not** store secret keys here.

### Run the app

```bash
npm run dev
```

Open <http://localhost:5173>.

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Serve the production build locally (`--host`, so you can test on your phone) |

> 💡 The service worker is generated in the production build. To test install, offline mode, and caching, use `npm run build && npm run preview` rather than `npm run dev`.

---

## 📁 Project Structure
=======
VITE_API_BASE_URL= https://new-folder-t1n5.onrender.com/api/v1
```

Anything prefixed with `VITE_` is bundled into the app and visible to users. Do **not** store secret keys here.

### Run the app

```bash
npm run dev
```

Open <http://localhost:5173>.

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Serve the production build locally (`--host`, so you can test on your phone) |

The service worker is generated in the production build. To test install, offline mode, and caching, use `npm run build && npm run preview` rather than `npm run dev`.

---

## Project Structure
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

```
frontend/
├── public/
│   ├── icons/              # PWA icons (192, 512, maskable, apple-touch)
│   ├── favicon.png
│   └── _redirects          # SPA fallback for Netlify
├── src/
│   ├── api/
│   │   ├── client.js       # The only file that calls fetch(); ApiError + envelope parsing
│   │   ├── endpoints.js    # One thin wrapper per API endpoint
│   │   └── session.js      # Token storage + 401 handler
│   ├── components/         # Reusable UI (ProductCard, CartSheet, BottomNav, ErrorAlert, ...)
│   ├── context/            # Auth, Cart, Favorites, Toast, NetworkStatus providers
│   ├── hooks/              # useFetch, usePagedList, useDebounce, useOnlineStatus
│   ├── pages/              # One file per route (Home, Checkout, Orders, Rewards, ...)
│   ├── utils/              # pricing, validators, formatting, errors, idempotency
│   ├── App.jsx             # Routes, lazy loading, protected routes
│   ├── main.jsx
│   └── index.css
├── CHECKLIST.md            # API contract and PWA requirements status
├── vite.config.js          # Vite + PWA/Workbox configuration
└── package.json
```

---

<<<<<<< HEAD
## 🗺️ Routes
=======
## Routes
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

| Path | Page | Access |
| --- | --- | --- |
| `/` | Home / menu | Public |
| `/products/:id` | Product detail | Public |
| `/ai-assistant` | AI assistant | Public |
| `/contact` | Contact | Public |
| `/login`, `/register` | Authentication | Public |
<<<<<<< HEAD
| `/cart`, `/checkout` | Cart and checkout | 🔒 Logged in |
| `/payment/success`, `/payment/cancelled` | Payment result | 🔒 Logged in |
| `/orders`, `/orders/:id` | Order history and details | 🔒 Logged in |
| `/rewards` | Rewards | 🔒 Logged in |
| `/favorites`, `/notifications`, `/profile` | Account pages | 🔒 Logged in |
=======
| `/cart`, `/checkout` | Cart and checkout | Logged in |
| `/payment/success`, `/payment/cancelled` | Payment result | Logged in |
| `/orders`, `/orders/:id` | Order history and details | Logged in |
| `/rewards` | Rewards | Logged in |
| `/favorites`, `/notifications`, `/profile` | Account pages | Logged in |
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d
| `*` | Not found | Public |

There is no admin UI in this build; staff use the API directly (for example through Postman).

---

<<<<<<< HEAD
## 🔌 API Contract
=======
## API Contract
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

All requests go through `src/api/client.js` to `${VITE_API_BASE_URL}`.

**Success**

```json
{ "success": true, "data": { }, "meta": { } }
```

**Error**

```json
{ "success": false, "error": { "code": "...", "message": "...", "details": { } }, "requestId": "..." }
```

Errors are turned into a typed `ApiError` (`status`, `code`, `message`, `details`, `requestId`, `retryAfter`) and handled consistently:

| Status | Behavior |
| --- | --- |
| 401 | Session cleared, redirect to login, return URL preserved |
| 403 | "Not authorized" message, no redirect loop |
| 409 | Stock conflict or invalid order state, prompt to refresh |
| 422 | Field-level errors shown on inputs (including expired coupons) |
| 503 | AI unavailable, falls back to menu keyword search |
| Network | Friendly offline / unreachable message |

The `requestId` is shown in error alerts as a "Reference" for support.

---

<<<<<<< HEAD
## 💳 Payment Flow (Maya Sandbox)
=======
## Payment Flow (Maya Sandbox)
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

1. The customer submits checkout; the frontend sends `POST /checkout` with an **`Idempotency-Key`** header (`bg-<uuid>`), so a double tap or retry can never create two orders.
2. For online payment, the API returns a hosted checkout URL and the app redirects to it. **The frontend never talks to Maya directly.**
3. After payment, Maya returns the customer to `/payment/success` or `/payment/cancelled`.
4. These pages are **informational only**. They never mark an order paid or cancelled. They call `POST /orders/:id/reconcile` and `GET /orders/:id`, and display whatever status the backend reports (with polling and a "Check again" button while pending).
5. Cash orders (pickup only) are confirmed immediately without a redirect.

---

<<<<<<< HEAD
## 📲 PWA & Offline Support

- **Manifest**: standalone display, portrait orientation, theme color `#5b2f1a`, with standard and maskable icons
=======
## PWA & Offline Support

- **Manifest**: standalone display, portrait orientation, with standard and maskable icons
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d
- **Update flow**: `registerType: "prompt"`, so users get a reload prompt when a new version is ready
- **Precache**: the full app shell
- **Runtime caching**

| Resource | Strategy |
| --- | --- |
| Menu data (`products`, `categories`, `branches`) | Stale-While-Revalidate (24 hours, max 100 entries) |
| Product images and icons | Cache First (30 days, max 80 entries) |
| Auth, cart, checkout, orders, payments, users, rewards, favorites, notifications, AI, contact | **Network Only** |
| Any `POST` / `PATCH` / `PUT` / `DELETE` to `/api/v1/` | **Network Only** |

- **Offline UX**: an offline banner is shown, checkout and the AI assistant are disabled, and the cart is viewable from a local copy. Totals are never trusted from that copy.

---

<<<<<<< HEAD
## 🔒 Security Notes
=======
## Security Notes
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

- No secret keys, payment URLs, or AI keys in the frontend
- Auth token kept in `localStorage` under `brewgo.token`; expired sessions are handled globally
- No `dangerouslySetInnerHTML`; all text is rendered as plain, escaped text
- Client-side validation is for instant feedback only; the server validates again
- Prices, stock, and totals always come from the API, never from AI text or cached data

---

<<<<<<< HEAD
## 🌐 Deployment
=======
## Deployment
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

The app is a static single-page app deployed on **Netlify**. The SPA rewrite lives in `public/_redirects`, so direct links like `/products/:id` or `/payment/success` never return a hosting 404.

| Setting | Value |
| --- | --- |
| Build command | `npm run build` |
| Publish directory | `dist` |
| Environment variable | `VITE_API_BASE_URL` |
| Node version | 22 (set `NODE_VERSION` if the build fails) |

Set `VITE_API_BASE_URL` in Netlify's environment variables before the first build. On the API side, make sure your CORS settings allow the deployed frontend URL.

---

<<<<<<< HEAD
## 📚 React Syllabus Coverage
=======
## React Syllabus Coverage
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

| # | Topic | Where to find it |
| --- | --- | --- |
| 1 | Semantic HTML5 and mobile CSS | `index.html`, `src/index.css` (CSS custom properties, Flexbox/Grid, 480px centered shell) |
| 2 | JSX and modular components | `src/components/` (UI primitives) vs `src/pages/` (route views) |
| 3 | Props and local state (`useState`) | `QuantityStepper`, `BottomSheet`, `CartSheet`, filter tabs in `Home` |
| 4 | Side effects (`useEffect`) | `useFetch` / `usePagedList` (AbortController cleanup), `useOnlineStatus`, cart cache sync |
| 5 | Conditional rendering and lists | `SkeletonLoader`, `EmptyState`, `ErrorAlert` (mapped to backend error codes), keyed lists |
| 6 | Lifting state and Context | `AuthContext`, `CartContext`, `FavoritesContext`, `NetworkStatusContext`, `ToastContext` |
| 7 | Forms and controlled inputs | Login, Register, Checkout, coupon entry, search, AI prompt, Contact (`utils/validators.js`) |
| 8 | Client-side routing | `src/App.jsx`: deep links, `ProtectedRoute`, payment callback routes, custom 404 |

---

<<<<<<< HEAD
## 📱 Mobile Viewports Tested
=======
## Mobile Viewports Tested
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

The UI is built for handheld touchscreens: sticky bottom navigation, slide-up bottom sheets, card layouts, and tap targets of at least 44 × 44 px. On wider screens the app stays a centered 480px shell instead of stretching.

| Viewport | Size (W × H) | Device class | Verified |
| --- | --- | --- | --- |
| Compact mobile (baseline) | 360 × 800 | Small Android | ☐ |
| Standard modern mobile | 390 × 844 | iPhone 14/15/16 | ☐ |
| Large mobile / phablet | 412 × 915 | Pixel / Galaxy | ☐ |
| Compact landscape / tablet | 800 × 600 | Centered mobile shell | ☐ |

> Tick each box after checking it in Chrome DevTools device mode (no horizontal scroll, bottom nav not truncated, sticky action bars working).

---

<<<<<<< HEAD
## 🔦 Lighthouse Audit (Mobile Preset)
=======
## Lighthouse Audit (Mobile Preset)
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

Run Chrome Lighthouse (Mobile device preset) against the **live production URL**, then fill in your scores and add the screenshot or PDF.

| Category | Minimum | My score |
| --- | --- | --- |
| Performance | ≥ 75 | ☐ _ / 100 |
| Accessibility | ≥ 85 | ☐ _ / 100 |
| Best Practices | ≥ 85 | ☐ _ / 100 |
| SEO | ≥ 80 | ☐ _ / 100 |
| PWA installability | 100% pass | ☐ |

<<<<<<< HEAD
📎 Proof: `docs/lighthouse-report.pdf` (or screenshot: `docs/lighthouse.png`)

---

## ✅ Checklist
=======
Proof: `docs/lighthouse-report.pdf` (or screenshot: `docs/lighthouse.png`)

---

## Checklist
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

See [`CHECKLIST.md`](./CHECKLIST.md) for the status of the API contract alignment, payment flow, grounded AI interface, PWA, and offline requirements.

---

<<<<<<< HEAD
## 📄 License
=======
## License
>>>>>>> cf6203274b289cc545c9c5f63b73f51c3223be3d

Academic project for ITE101: Mobile Application Development. Individual submission.
