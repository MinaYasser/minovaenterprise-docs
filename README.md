<div align="center">

<img src="assets/logo_light.png" alt="Minova Enterprise" width="280" />

# Minova Enterprise — Corporate Portal & Management Hub

**Full-stack corporate platform, interactive portfolio showcase, trilingual engineering blog (100 articles EN/IT/AR), 24 service & city SEO pages, 3 video watch pages, AI assistant, WhatsApp gateway, and Super Admin command center.**

[![Website](https://img.shields.io/badge/Live_Site-minovaenterprise.com-0B57D0?style=for-the-badge)](https://minovaenterprise.com)
[![Stack](https://img.shields.io/badge/Stack-React_19_%7C_Node.js_%7C_SQL_Server-07182B?style=for-the-badge)](#technology-stack)
[![Default Lang](https://img.shields.io/badge/Default_Language-English_(LTR)-00A8CC?style=for-the-badge)](https://minovaenterprise.com)
[![Bilingual](https://img.shields.io/badge/Alternate-Arabic_(RTL)-10B981?style=for-the-badge)](https://minovaenterprise.com/?lang=ar)

> **Public Documentation & Visual Showcase** for **Minova Enterprise** (`minovaenterprise.com`).  
> *Note: This repository contains public documentation, feature specifications, architecture notes, and UI screenshots only. Production source code is maintained in a private repository (`MinaYasser/MinovaEnterprise`).*

</div>

---

## Overview

**Minova Enterprise** is a software engineering and digital transformation company specializing in custom corporate websites, Cloud SaaS platforms, ERP & POS systems, enterprise IT infrastructure (ITSM/ITOM), AI workflow automation, and performance-driven digital marketing across **Egypt, GCC, and international markets**.

- **Live Website (English Default):** [minovaenterprise.com](https://minovaenterprise.com)
- **Italian Version:** [minovaenterprise.com/?lang=it](https://minovaenterprise.com/?lang=it)
- **Arabic RTL Version:** [minovaenterprise.com/?lang=ar](https://minovaenterprise.com/?lang=ar)
- **Official Profiles:** [LinkedIn](https://www.linkedin.com/company/135264870/) · [Clutch](https://clutch.co/profile/minova-enterprise) · [The Manifest](https://themanifest.com/company/minova-enterprise) · [Google Business Profile](https://g.page/r/CQF4rS9V8qNNEBI) · [Review on Google](https://g.page/r/CQF4rS9V8qNNEBI/review)
- **Service & City Hubs (EN / IT / AR):** [Corporate Websites](https://minovaenterprise.com/corporate-websites) · [Custom Software](https://minovaenterprise.com/custom-software) · [ERP & POS](https://minovaenterprise.com/erp-pos) · [Restaurant POS](https://minovaenterprise.com/restaurant-system) · [Clinic System](https://minovaenterprise.com/clinic-system) · [Digital Marketing](https://minovaenterprise.com/digital-marketing) · [Motion Graphics](https://minovaenterprise.com/motion-graphics) · [SEO & GEO](https://minovaenterprise.com/seo-geo) · [AI Automation](https://minovaenterprise.com/ai-automation) · [Cairo](https://minovaenterprise.com/cairo) · [Suez](https://minovaenterprise.com/suez) · [Alexandria](https://minovaenterprise.com/alexandria) · [Riyadh](https://minovaenterprise.com/riyadh) · [Dubai](https://minovaenterprise.com/dubai) · [Milan](https://minovaenterprise.com/milano) · [Rome](https://minovaenterprise.com/roma)
- **Phone & WhatsApp:** `+20 120 535 0397`
- **Email:** `info@minovaenterprise.com`
- **Headquarters:** Suez, Egypt (serving Egypt, GCC, Italy, Europe, USA & worldwide)

---

## Visual Showcase

### Desktop — Hero (English Default, Dark Mode & Arabic RTL)

| English Default (Light) | Neon Dark Mode | Arabic RTL (`?lang=ar`) |
| :---: | :---: | :---: |
| ![Desktop Hero EN](screenshots/01-desktop-hero-en.png) | ![Desktop Hero Dark](screenshots/10-desktop-hero-dark.png) | ![Desktop Hero AR](screenshots/11-desktop-hero-ar.png) |

### Core Sections — Services, Value Prop & Enterprise IT Support

| Services & Solutions | Why Custom Systems? | Corporate IT Support & SLA |
| :---: | :---: | :---: |
| ![Services](screenshots/02-desktop-services.png) | ![Why Systems](screenshots/03-desktop-why-system.png) | ![Tech Support](screenshots/04-desktop-tech-support.png) |

### Portfolio Showcase, Minova ERP & Marketing Hub

| Interactive Portfolio (16 Projects) | Minova ERP & POS Showcase | Minova Marketing Hub |
| :---: | :---: | :---: |
| ![Portfolio](screenshots/05-desktop-portfolio.png) | ![Minova ERP](screenshots/07-desktop-erp-showcase.png) | ![Marketing Hub](screenshots/06-desktop-marketing-hub.png) |

### Engineering Blog, FAQ, Timeline & Contact

| Engineering Blog (100 Trilingual Articles) | FAQ Page (`/faq`) |
| :---: | :---: |
| ![Blogs](screenshots/12-desktop-blogs-en.png) | ![FAQ](screenshots/13-desktop-faq-en.png) |

| Delivery Timeline | Contact & Consultation | Consultation & Spin-to-Win Modal |
| :---: | :---: | :---: |
| ![Timeline](screenshots/08-desktop-timeline.png) | ![Contact](screenshots/09-desktop-contact.png) | ![Consultation Modal](screenshots/17-desktop-consultation-modal.png) |

### Mobile Responsive Experience (`390 × 844`)

| Mobile Hero (EN) | Mobile Portfolio (EN) | Mobile Hero (AR RTL) |
| :---: | :---: | :---: |
| ![Mobile Hero EN](screenshots/14-mobile-hero-en.png) | ![Mobile Portfolio EN](screenshots/15-mobile-portfolio-en.png) | ![Mobile Hero AR](screenshots/16-mobile-hero-ar.png) |

---

## Key Features

1. **English-First Bilingual Architecture (EN / AR)**
   - **English (`en`, LTR)** is the default language across every route, SSR HTML response, SEO tag, sitemap, manifest, and LLM crawler file.
   - Instant toggle to **Arabic (`ar`, RTL)** via the navbar switch or `?lang=ar` URL parameter, persisted cleanly in `localStorage`.
   - Adaptive **Light & Neon Dark** themes with WCAG-aware contrast tokens.

2. **Interactive Corporate & Showcase Experience**
   - Animated HTML5 Canvas hero with live status indicator, direct call pill, and Geo-IP regional badge.
   - **16 Production Systems Portfolio** with category filters (`All`, `Enterprise`, `SaaS`, `Mobile & PWA`), interactive flowcharts, deep links (`/?project=<slug>`), and dynamic `SoftwareApplication` schema markup.
   - Dedicated interactive showcases for **Minova ERP & POS** (hotkey-driven POS `F1–F8`, offline-ready SQLite, thermal/A4 invoices, installments, COGS profit ledger), **Minova Marketing Hub**, **Corporate IT Support & SLA**, **Media & 4K Reels**, **Value Prop ("Why Systems?")**, and **Delivery Timeline**.

3. **Conversion, AI Assistant & Lead Capture**
   - **Live Consultation Modal & Spin-to-Win Wheel:** Countdown offer timer + interactive discount wheel (up to 10% off) tracked inside SQL Server.
   - **Google Gemini AI Chatbot:** Auto-detects Arabic/English, offers quick-reply chips, captures qualified leads, and supports **live human admin chat hijack**.
   - **Direct WhatsApp & Consultation Form:** Validated contact form with preset scope handoff from any section.

4. **Engineering Blog (100 Trilingual Articles EN/IT/AR) & Legal Routes**
   - Clean crawlable `/blogs` hub and `/blog/<slug>` routes containing **100 full EN/IT/AR articles** with search, category filters, bookmarks, reading progress bar, copy-link, WhatsApp share, Hub & Spoke service links, and `BlogPosting` JSON-LD schemas.
   - Standalone `/faq`, `/privacy`, `/terms`, **24 service & city SEO landing pages**, and **3 dedicated video watch pages** (`/videos/3d-motion-graphics-promo`, `/videos/conversion-focused-video-ads`, `/videos/international-multilingual-media`).

5. **Super Admin Command Center (`/admin` & `/superadmin`)**
   - Real-time **Live Visitor Monitor** (session duration, scroll depth, device/OS, geolocation, referrer, mouse coordinates, and action timeline).
   - **Core Web Vitals Telemetry** (`LCP`, `CLS`, `FID`, `INP`) captured via `PerformanceObserver` and `navigator.sendBeacon`.
   - **Portfolio CMS**, **Customer Inbox**, **AI Chat Leads & Live Hijack**, **Discount Coupon Tracker**, **WhatsApp Gateway (Baileys QR)**, **WhatsApp & SMTP Email Broadcast Campaigns**, **Admin Users**, and **Web Push Alerts**.

6. **Enterprise SEO, GEO (AI Search) & PWA**
   - Server-side meta, Open Graph, Twitter Card, `canonical`, `hreflang` (`en`, `ar`, `x-default`), and JSON-LD injection.
   - Dynamic `/sitemap.xml` built live from SQL Server + `blogCatalog.json`.
   - **GEO-ready:** `robots.txt` welcomes `GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `ClaudeBot`, `Google-Extended`, and `Applebot-Extended`, paired with `/llms.txt` and `/llms-full.txt`.
   - Automated **IndexNow** indexing pings and offline-capable **PWA** (`sw.js`, `manifest.json`, `offline.html`).

7. **Security Hardening**
   - `HttpOnly`, `SameSite=Strict` JWT session cookies, **Helmet** strict CSP, `X-Frame-Options: DENY`, HSTS preload, `nosniff`, `Permissions-Policy`, validated CORS, parameterized SQL Server queries, `bcryptjs` hashing, and granular per-endpoint rate limiting.

---

## Featured Production Systems (16 Projects)

| # | Project | Live URL | Category |
| :-: | :--- | :--- | :--- |
| 1 | **Minova ERP & POS** | [erp.minovaenterprise.com](https://erp.minovaenterprise.com) | Enterprise ERP / POS |
| 2 | **Yalla Safar (يلا سفر)** | [yallasafar.online](https://yallasafar.online) | Fleet & Ticketing SaaS |
| 3 | **Foodexa (فوديكسا)** | [foodexa.online](https://foodexa.online) | Restaurant POS SaaS |
| 4 | **E7gezly (احجزلي)** | [e7gezly.online](https://e7gezly.online) | Medical Booking SaaS |
| 5 | **Sigma Hub (سيجما هب)** | [sigma-hub.online](https://sigma-hub.online) | LMS & Video DRM |
| 6 | **Minova Marketing Hub** | [marketing.minovaenterprise.com](https://marketing.minovaenterprise.com) | Marketing Automation |
| 7 | **Enterprise ITSM & ITOM Platform** | — | IT Infrastructure |
| 8 | **NCLEX ICON (إنكلكس أيكون)** | [nclexicon.com](https://nclexicon.com) | EdTech / Nursing Prep |
| 9 | **Trgama.com (ترجمة)** | [trgama.com](https://trgama.com) | Certified Translation |
| 10 | **ESTS** | [estseg.com](https://estseg.com) | Industrial Engineering |
| 11 | **GMA Tours** | [gma-tours.com](https://gma-tours.com) | Tourism & Excursions |
| 12 | **Moveluex DMC** | [moveluex.com](https://moveluex.com) | Luxury Travel & VIP |
| 13 | **Konooz Alwadi (كنوز الوادي)** | [konoozalwadi.store](https://konoozalwadi.store) | E-Commerce Store |
| 14 | **Chaplin Group (شابلن جروب)** | [chaplen-ae.online](https://www.chaplen-ae.online) | B2B Hospitality |
| 15 | **Doctors Medical Clinics (Dr.M.C)** | [doctors-clinics.com](https://doctors-clinics.com) | Healthcare Clinics |
| 16 | **Nursery Management System** | — | Education Management |

---

## Technology Stack

- **Frontend:** React 19, Vite 8, Custom CSS3 (Light/Dark Glassmorphism), HTML5 Canvas, Critical CSS Inlining
- **Backend:** Node.js, Express 4, Helmet, JWT (`HttpOnly`), bcryptjs, Server-Sent Events (SSE)
- **Database:** Microsoft SQL Server (`mssql`)
- **Integrations:** Google Gemini AI, Baileys WhatsApp Gateway, Nodemailer SMTP, Web Push (VAPID), IndexNow
- **Deployment:** Docker & Docker Compose

---

## Documentation Index

- **[FEATURES.md](FEATURES.md)** — Complete feature matrix & Arabic executive summary
- **[ARCHITECTURE.md](ARCHITECTURE.md)** — System diagram, API overview, security headers & deployment pipeline

---

## Contact

Designed, engineered, and maintained by **[Minova Enterprise](https://minovaenterprise.com)** — `+20 120 535 0397` · `info@minovaenterprise.com`.
