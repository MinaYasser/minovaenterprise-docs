# Minova Enterprise — Architecture & Engineering Overview

## System Architecture

```text
                        ┌──────────────────────────────────┐
                        │     Cloudflare / Reverse Proxy   │
                        │     (TLS, CF-IPCountry, HSTS)    │
                        └────────────────┬─────────────────┘
                                         │
                        ┌────────────────▼─────────────────┐
                        │   Express 4 + Node.js Server     │
                        │   (server/server.js, Port 5000)  │
                        │                                  │
                        │  • Helmet + CSP + Rate Limiters  │
                        │  • HttpOnly JWT Auth Cookies     │
                        │  • SSR Meta / JSON-LD Injector   │
                        │  • Dynamic /sitemap.xml          │
                        │  • Real-time Admin SSE Stream    │
                        │  • Baileys WhatsApp Gateway      │
                        │  • Nodemailer SMTP Campaigns     │
                        │  • Gemini AI Chat + Lead Engine  │
                        │  • Web Push (VAPID) Alerts       │
                        │  • IndexNow Background Pings     │
                        └──────┬────────────────────┬──────┘
                               │                    │
         ┌─────────────────────▼──────┐      ┌──────▼──────────────────────┐
         │   Static SPA / PWA Bundle  │      │   Microsoft SQL Server      │
         │   (client/dist + public)   │      │   (mssql parameterized)     │
         │                            │      │                             │
         │  • React 19 + Vite 8       │      │  • Projects & Settings      │
         │  • Inlined Critical CSS    │      │  • Contact Leads & Coupons  │
         │  • Lazy Section Splitting  │      │  • AI Chat Sessions/Leads   │
         │  • English Default / AR    │      │  • Live Visitor Sessions    │
         │  • sw.js Offline App Shell │      │  • Core Web Vitals Logs     │
         └────────────────────────────┘      └─────────────────────────────┘
```

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, Custom CSS3 Design System (Light & Dark themes, Glassmorphism), HTML5 Canvas |
| **Build Optimization** | Route/section `React.lazy` code splitting, idle prefetching, WebP assets, `inline-css.js` critical CSS inliner |
| **Backend** | Node.js (Docker `node:20-alpine`), Express 4, `compression`, `cors`, `cookie-parser`, `dotenv` |
| **Database** | Microsoft SQL Server (`mssql` with parameterized queries, connection pooling & startup seeding) |
| **AI & Messaging** | `@google/generative-ai` (Gemini), `@whiskeysockets/baileys` (WhatsApp Web gateway), `qrcode`, `nodemailer` (SMTP), `web-push` (VAPID) |
| **Security** | `helmet` (strict CSP), `express-rate-limit`, `jsonwebtoken` (HttpOnly `SameSite=Strict` cookies), `bcryptjs` |
| **SEO / GEO / PWA** | Dynamic SSR meta injection, JSON-LD schemas, dynamic `/sitemap.xml`, `robots.txt`, `llms.txt`, `llms-full.txt`, IndexNow, Service Worker (`sw.js`) |
| **Containerization** | Docker (`Dockerfile`) & Docker Compose (`docker-compose.yml`) with persistent WhatsApp session volume |

---

## Key Backend API Surface

| Group | Endpoints | Access |
| :--- | :--- | :--- |
| **Public Content** | `GET /api/projects`, `GET /api/settings`, `GET /api/visitor/location` | Public |
| **Lead Capture & AI** | `POST /api/contact`, `POST /api/discount`, `POST /api/chat`, `GET /api/chat/updates` | Public (Rate-limited) |
| **Telemetry & Live Tracking** | `POST /api/telemetry`, `POST /api/visitor/heartbeat` | Public (Rate-limited) |
| **Auth & Admin Users** | `POST /api/auth/login`, `POST /api/auth/logout`, `GET/POST/DELETE /api/auth/users`, `PUT /api/auth/settings` | Auth / HttpOnly Cookie |
| **Admin Stream & Push** | `GET /api/admin/updates/stream` (SSE), `GET /api/admin/push/vapid-public-key`, `POST /api/admin/push/subscribe` | Admin |
| **Portfolio & Settings CMS** | `POST/PUT/DELETE /api/projects`, `GET /api/admin/settings`, `PUT /api/settings` | Admin |
| **Leads & Inbox** | `GET/DELETE /api/contact`, `GET/PUT/DELETE /api/discount`, `GET/DELETE /api/admin/chat-leads` | Admin |
| **Live Chat Hijack** | `POST /api/admin/chat/hijack`, `POST /api/admin/chat/reply` | Admin |
| **Analytics & Web Vitals** | `GET/DELETE /api/admin/analytics/visitors`, `GET/DELETE /api/admin/telemetry` | Admin |
| **WhatsApp & Marketing** | `GET /api/admin/whatsapp/status`, `POST /api/admin/whatsapp/disconnect`, `POST /api/admin/whatsapp/send-test`, `GET /api/marketing/contacts`, `POST /api/marketing/email/broadcast`, `POST /api/marketing/whatsapp/broadcast`, `GET /api/marketing/history/{email,whatsapp}` | Admin |

---

## Security Headers & Rate Limits

| Control | Value |
| :--- | :--- |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains; preload` |
| `X-Frame-Options` | `DENY` (`frame-ancestors 'none'` in CSP) |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=(), payment=(), usb=()` |
| `Cross-Origin-Resource-Policy` | `same-origin` |
| `X-Robots-Tag` | `noindex, nofollow` on `/api/admin`, `/api/auth`, admin routes & 404 |
| Admin Session Cookie | `HttpOnly`, `SameSite=Strict` |
| Global API Limiter | `1000` req / `15 min` per IP |
| AI Chat Limiter | `15` messages / `1 min` per IP |
| Contact Form Limiter | `5` submissions / `1 hour` per IP |
| Admin Login Limiter | `5` attempts / `15 min` per IP |
| Telemetry Limiter | `60` reports / `1 min` per IP |

---

## Language & Routing Strategy

- **Default Language:** English (`en`, LTR) on all clean canonical paths (`/`, `/blogs`, `/blog/<slug>`, `/faq`, `/privacy`, `/terms`, `/?project=<slug>`).
- **Arabic Alternate:** `?lang=ar` (RTL) with matching `hreflang="ar"` and `og:locale="ar_EG"`.
- **Canonical & Hreflang:** `x-default` and default canonicals point cleanly to the English URL; server-side meta injection handles crawlers and social link previews before JS hydration.
- **Zero-Duplicate Routing:** `client/src/App.jsx` automatically strips redundant `?lang=en` from URLs and preserves `?lang=ar` when Arabic is active.

---

## Build & Deployment Pipeline

```bash
# 1. Install dependencies
npm install
npm install --prefix client
npm install --prefix server

# 2. Build frontend + inline critical CSS
npm run build --prefix client

# 3. Start production server (serves client/dist + API on port 5000)
npm run server

# Or deploy via Docker Compose (persists WhatsApp session volume)
docker compose up -d --build
```
