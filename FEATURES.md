# Minova Enterprise — Complete Feature Matrix (EN / AR)

This document catalogs every verified feature across the **Minova Enterprise** corporate portal, Super Admin command center, backend API, SEO/GEO layer, and security architecture (`minovaenterprise.com`).

---

## 1. Public Frontend & UX Experience

| Module | Key Capabilities |
| :--- | :--- |
| **Bilingual EN / AR Engine** | **English (`en`, LTR) default** across all routes, SSR HTML, metadata, and sitemaps. Instant switch to **Arabic (`ar`, RTL)** via header toggle or `?lang=ar` URL parameter. Manual preference persisted in `localStorage`. |
| **Light & Dark Themes** | Adaptive Enterprise Light & Neon Dark themes with CSS variable palettes, smooth transitions, persistent theme selection, and WCAG-aware contrast swatches. |
| **Interactive Hero Section** | Animated HTML5 Canvas particle network reacting to mouse movement, `prefers-reduced-motion` support, live availability badge, direct call pill, and Geo-IP regional greeting badge. |
| **Trust & Partners Strip** | Client logos and trust strip showcasing real production systems across Egypt, GCC, and Europe with SLA contract booking trigger. |
| **Value Prop ("Why Systems?")** | Interactive comparison tabs illustrating paper/manual chaos vs. automated cloud systems with animated previews and chat mockups. |
| **Services & Solutions** | Structured service catalog covering Corporate Web Design, Cloud SaaS, Custom ERP/POS, Mobile/PWA, AI Automation, Cybersecurity, and Digital Media. |
| **Corporate IT Support & SLA** | Dedicated enterprise ITSM/ITOM infrastructure section covering Cisco/Aruba networks, Fortinet FortiGate firewalls, VMware/Nutanix virtualization, Veeam/Veritas backups, and 24/7 SLA contracts. |
| **Interactive Portfolio (16 Projects)** | Filterable showcase (`All`, `Enterprise`, `SaaS`, `Mobile & PWA`) featuring **16 production systems** with deep-link URLs (`/?project=<slug>`), interactive architecture flowcharts, feature tabs, tech stacks, live links, and dynamic `SoftwareApplication` JSON-LD schemas. |
| **Media & Marketing Videos** | Showcase of 4K Reels, 3D motion graphics, and commercial ad funnels with optimized WebP video posters and inline consultation triggers. |
| **Minova Marketing Hub** | Dedicated showcase for automated campaign orchestration, social funnels, and conversion analytics. |
| **Minova ERP & POS Showcase** | Interactive tabbed module explorer covering Fast POS & Barcode hotkeys (`F1–F8`), Multi-Tier Pricing, Thermal 80mm / A4 Tax Invoices, Installments & Debt Ledger, Shifts & Cash Drawer, and True Net Profit (COGS) analytics. |
| **Gamified Case Studies** | Animated ROI counters and measurable client impact metrics adapted to active theme and language. |
| **Delivery Timeline** | Multi-phase engineering workflow timeline with responsive RTL/LTR layout. |
| **Live Consultation & Spin-to-Win** | Conversion-optimized modal offering a free 15-minute consultation, countdown offer timer, and interactive **Spin-to-Win discount wheel** (up to 10% off) backed by DB coupon generation & redemption tracking. |
| **AI Assistant Chatbot** | Context-aware Gemini-powered chatbot supporting Arabic/English auto-detection, quick-reply chips, persistent session history, **live admin chat hijack / human handoff**, and lead capture straight into SQL Server. |
| **Engineering Blog (75 Articles)** | Standalone `/blogs` hub & clean `/blog/<slug>` routes with **75 full bilingual articles (EN & AR)**, category filters, instant search, bookmarks, reading progress bar, copy-link, WhatsApp sharing, and per-article `BlogPosting` JSON-LD schema. |
| **Standalone Legal & Info Pages** | Dedicated `/faq`, `/privacy`, and `/terms` routes with breadcrumbs, `FAQPage` schema, and clean canonical URLs. |
| **Contact & Direct Channels** | Validated consultation/contact form with preset message handoff from any section, floating WhatsApp CTA, direct `tel:` links, and custom 404 page. |
| **PWA & Offline App Shell** | `manifest.json`, Service Worker (`sw.js`) network-first caching with offline fallback (`offline.html`), custom circular install prompt (`beforeinstallprompt`), and Web Push notifications (VAPID). |

---

## 2. Super Admin Command Center (`/admin` & `/superadmin`)

- **Analytics & Performance Overview:** High-level KPIs, traffic summaries, browser/country/referrer breakdowns, and lead counts.
- **Real-Time Live Visitor Monitor:** Active visitor sessions via heartbeat beacons tracking current page, session duration, max scroll depth, device/browser, OS, geolocation, referrer, mouse coordinates, and action logs (section views, WhatsApp/phone clicks, project clicks, blog reads, chatbot, spin wheel, form submits). Segmented by Website / Bot / SuperAdmin.
- **Core Web Vitals Telemetry Dashboard:** Live `LCP`, `CLS`, `FID`, and `INP` metrics collected via `PerformanceObserver` and `navigator.sendBeacon`, persisted in SQL Server with color-coded audit statuses and cleanup controls.
- **Portfolio Database Manager:** Full CRUD for projects (`GET`/`POST`/`PUT`/`DELETE /api/projects`) with automatic background **IndexNow** pings on updates.
- **Customer Queries Inbox:** View, manage, and delete contact form submissions with real-time Server-Sent Events (SSE) notifications.
- **AI Chatbot Leads & Live Hijack:** Review AI conversation logs, summaries, and captured leads; **hijack live chats** and reply directly as a human agent.
- **Discount Coupons Lead Database:** Track Spin-to-Win coupon leads, mark codes as used/redeemed, and delete expired records.
- **WhatsApp Gateway (Baileys):** QR-code pairing, live reactive connection status via SSE, disconnect/reset controls, and test message sender.
- **Marketing Broadcast Campaigns:** Real **WhatsApp broadcasts** and **SMTP Email broadcasts** (via Nodemailer) to contacts/leads with dedicated delivery history logs.
- **Admin Users & Cryptographic Security Settings:** Manage authorized admin accounts, rotate cryptographic settings, update site settings (social links, GA4 ID, chatbot toggle), and subscribe to Web Push alerts.

---

## 3. SEO, GEO (AI Search) & Performance Engineering

- **English-First Bilingual Canonical & Hreflang:** Clean canonical URLs for English (`/`, `/blogs`, `/blog/<slug>`, `/faq`, `/privacy`, `/terms`, `/?project=<slug>`), Arabic alternates via `?lang=ar`, and `x-default` pointing to the clean English canonical.
- **SSR Meta & Schema Injection:** Express middleware dynamically injects localized `<title>`, `<meta description>`, Open Graph (`og:locale`, `og:locale:alternate`), Twitter Cards, canonical, `hreflang`, `FAQPage`, and `BlogPosting` JSON-LD directly into served HTML responses — plus `noindex, nofollow` headers on admin and 404 routes.
- **Dynamic XML Sitemap (`/sitemap.xml`):** Generated on-the-fly from the SQL Server projects database and `blogCatalog.json` (75 articles) with full bilingual `<xhtml:link rel="alternate">` sets.
- **GEO / Answer Engine Readiness:** `robots.txt` explicitly welcoming `GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `ClaudeBot`, `Google-Extended`, and `Applebot-Extended`, paired with `/llms.txt` and `/llms-full.txt`.
- **IndexNow Instant Indexing:** Automated background pings from server mutations plus standalone `submit-indexnow.mjs` bulk submitter verified with hosted key file.
- **Critical CSS Inlining & Lazy Chunking:** `inline-css.js` post-build step inlines compiled stylesheets into `dist/index.html` and deletes the external CSS file for zero render-blocking requests; homepage sections use `React.lazy` with idle prefetching.
- **Geo-Targeting & Analytics:** Geo metadata tags, GA4 dynamic injection from admin settings, GTM support, and server-side Geo-IP lookup via Cloudflare headers / `ip-api.com` / timezone fallback.

---

## 4. Security Hardening

- **HttpOnly Secure Cookies:** JWT admin sessions stored in `HttpOnly`, `SameSite=Strict` cookies (never `localStorage`) to protect against XSS and CSRF.
- **Helmet & Strict CSP:** Custom Content Security Policy, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Strict-Transport-Security` (HSTS preload), `Permissions-Policy`, and `Cross-Origin-Resource-Policy: same-origin`.
- **Granular Rate Limiting:**
  - Global `/api/`: `1000` req / `15 min`
  - `/api/chat`: `15` req / `1 min`
  - `/api/contact`: `5` req / `1 hour`
  - `/api/auth/login`: `5` attempts / `15 min`
  - `/api/telemetry`: `60` req / `1 min`
- **CORS, Payload & Auth Hygiene:** Origin-validated CORS, `1 MB` JSON limit, parameterized SQL Server queries, `bcryptjs` password hashing, and SSE admin streams authenticated strictly via HttpOnly cookie or `Authorization` header (never query string tokens).

---

## 5. Portfolio Showcase (16 Production Systems)

1. **Minova ERP & POS** — `erp.minovaenterprise.com`
2. **Yalla Safar (يلا سفر)** — `yallasafar.online`
3. **Foodexa (فوديكسا)** — `foodexa.online`
4. **E7gezly (احجزلي)** — `e7gezly.online`
5. **Sigma Hub (سيجما هب)** — `sigma-hub.online`
6. **Minova Marketing Hub** — `marketing.minovaenterprise.com`
7. **Enterprise ITSM & ITOM Platform**
8. **NCLEX ICON (إنكلكس أيكون)** — `nclexicon.com`
9. **Trgama.com (ترجمة)** — `trgama.com`
10. **ESTS — Engineering for Supplies & Technical Services** — `estseg.com`
11. **GMA Tours — Red Sea Excursions & Bundles** — `gma-tours.com`
12. **Moveluex — Luxury Transfers, Tours & Weddings** — `moveluex.com`
13. **Konooz Alwadi (كنوز الوادي)** — `konoozalwadi.store`
14. **Chaplin Group (شابلن جروب)** — `chaplen-ae.online`
15. **Doctors Medical Clinics (Dr.M.C)** — `doctors-clinics.com`
16. **Nursery Management System**

---

## ملخص تنفيذي بالعربية

منصة **Minova Enterprise** (`minovaenterprise.com`) هي بوابة شركات متكاملة تجمع بين واجهة أمامية فائقة السرعة (**إنجليزي افتراضي LTR** مع دعم كامل **للعربي RTL** عبر `?lang=ar` أو زر التبديل) ولوحة تحكم **Super Admin** متقدمة تشمل:

- **معرض أعمال تفاعلي لـ 16 نظام ومشروع حقيقي** مع مخططات معمارية (Flowcharts) وروابط مباشرة.
- **مدونة هندسية تضم 75 مقالاً ثنائي اللغة (عربي / إنجليزي)** مع بحث وفلاتر وروابط نظيفة قابلة للأرشفة.
- **مساعد ذكاء اصطناعي (Gemini)** مع إمكانية تدخل الأدمن المباشر في المحادثة (Live Chat Hijack).
- **بوابة واتساب (Baileys)** وحملات **تسويق عبر الواتساب والإيميل (SMTP)** مع سجل إرسال كامل.
- **مراقبة حية للزوار** وقياس **Core Web Vitals (`LCP`, `CLS`, `FID`, `INP`)** لحظيًا في قاعدة بيانات SQL Server.
- **تطبيق PWA يعمل أوفلاين** مع إشعارات **Web Push** وتجربة **Spin-to-Win** لحجز الاستشارات وأكواد الخصم.
- **تحسينات SEO & GEO شاملة** (SSR Meta Injection، Sitemap ديناميكي، `llms.txt`، `llms-full.txt`، `IndexNow`).
- **حماية متقدمة** تشمل `HttpOnly` JWT Cookies، و`Helmet`/CSP، وHSTS، وحدود Rate Limiting لكل مسار حساس.
