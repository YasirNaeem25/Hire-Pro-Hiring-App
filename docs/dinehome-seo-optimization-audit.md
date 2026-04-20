# Dinehome — SEO & Website Optimization Audit

**Site:** `https://dinehome.no`
**Admin / CDN host:** `https://dhpadmin.dinehome.no`
**Scope:** Website Optimization checking — Desktop and Mobile (App responsive).
**Document type:** Performance / SEO audit report
**Status:** Initial audit (findings + recommendations)

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Core Performance Metrics — Desktop vs Mobile](#2-core-performance-metrics--desktop-vs-mobile)
3. [Image Delivery Issues](#3-image-delivery-issues)
4. [Cache Lifetimes (Inefficient Cache TTL)](#4-cache-lifetimes-inefficient-cache-ttl)
5. [Forced Reflow](#5-forced-reflow)
6. [LCP Breakdown](#6-lcp-breakdown)
7. [LCP Request Recovery](#7-lcp-request-recovery)
8. [Network Dependency Tree](#8-network-dependency-tree)
9. [Preconnected Origins & Candidates](#9-preconnected-origins--candidates)
10. [Legacy JavaScript](#10-legacy-javascript-22-kib)
11. [Layout Shift Culprits (CLS)](#11-layout-shift-culprits-cls)
12. [DOM Size](#12-optimize-dom-size)
13. [3rd Parties](#13-3rd-parties)
14. [Reduce JavaScript Execution Time](#14-reduce-javascript-execution-time-35s)
15. [Minimize Main-Thread Work](#15-minimize-main-thread-work-84s)
16. [Reduce Unused JavaScript](#16-reduce-unused-javascript-1405-kib-desktop)
17. [Image Elements Without Explicit Width/Height](#17-image-elements-do-not-have-explicit-width-and-height)
18. [Reduce Unused CSS](#18-reduce-unused-css-12-kib)
19. [Avoid Enormous Network Payloads](#19-avoid-enormous-network-payloads)
20. [Consolidated Recommendations](#20-consolidated-recommendations)

---

## 1. Executive Summary

The Dinehome website (`dinehome.no`) currently suffers from significant performance issues on both desktop and mobile. The Performance score is low (**36% Desktop / 32% Mobile**), mainly driven by:

- Very large and unoptimized images served from `dhpadmin.dinehome.no`.
- Short/insufficient cache TTLs on static assets (~15 days instead of long-lived immutable caching).
- A large LCP (Largest Contentful Paint) time — **9.1s Desktop / 34.1s Mobile** — primarily due to resource load delay of the hero background image.
- Heavy JavaScript bundles (Next.js `_app` and `pages/index` chunks), 1,405 KiB of unused JS, and 22 KiB of legacy (transpiled) JS.
- Multiple render-blocking and long-running third-party scripts (Google Tag Manager, Google Maps, Google Identity Services, Firebase).
- Forced reflows originating in the app bundle (~142 ms cumulative).
- CLS issues (**0.294 Mobile**, **0.029 Desktop**) caused by images without explicit width/height and late-injected content.

The rest of this document breaks down every finding with the raw evidence and actionable recommendations.

---

## 2. Core Performance Metrics — Desktop vs Mobile

| Metric | Desktop | Mobile (App responsive) | Target (Good) |
|---|---|---|---|
| Performance Score | **36%** | **32%** | ≥ 90% |
| First Contentful Paint (FCP) | **0.9 s** | **4.4 s** | ≤ 1.8 s |
| Largest Contentful Paint (LCP) | **9.1 s** | **34.1 s** | ≤ 2.5 s |
| Total Blocking Time (TBT) | **1,180 ms** | **410 ms** | ≤ 200 ms |
| Cumulative Layout Shift (CLS) | **0.029** | **0.294** | ≤ 0.1 |
| Speed Index | **7.1 s** | **18.8 s** | ≤ 3.4 s |
| Render-blocking requests | **40 ms** | **150 ms** | Minimize |
| Image delivery savings | **9,033 KiB** | **8,152 KiB** | Minimize |

> Note: Mobile LCP of **34.1 s** is critical — it indicates the hero image and landing API chain are blocking content on slower connections.

---

## 3. Image Delivery Issues

**Potential savings: ~9,033 KiB (Desktop) / ~8,152 KiB (Mobile)**

Images across the homepage are served as large PNGs from `dhpadmin.dinehome.no` with no next-gen format (WebP/AVIF), no responsive `srcset`, and no compression. They are also rendered through MUI `<img>` tags rather than Next.js `<Image>`, bypassing automatic optimization.

### Sample offending elements

```html
<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a76…"
     alt="Sushi"
     style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/product/2025-10-08-68e64d8…"
     alt="Taj Indisk Restaurant"
     style="width: 100%; height: 100%; object-fit: cover;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/product/2025-10-08-68e652c…"
     alt="Taj Indisk Restaurant"
     style="width: 100%; height: 100%; object-fit: cover;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a65…"
     alt="Italian"
     style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a65…"
     alt="Italian"
     style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d1403…"
     alt="Pasta"
     style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d143e…"
     alt="Afrikansk"
     style="width: 100%; height: 100%; object-fit: contain;">

<img class="MuiBox-root mui-style-vkzmdw"
     src="https://dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…">

<img src="https://dhpadmin.dinehome.no/storage/app/public/product/2026-02-15-6991afc…"
     alt="SMAK PIZZA OG GATEKJØKKEN"
     style="width: 100%; height: 100%; object-fit: cover;">

<img class="MuiBox-root mui-style-vkzmdw"
     src="https://dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…">

<div class="MuiBox-root mui-style-rabwsm">

Hamburger
<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d142e…"
     alt="Hamburger"
     style="width: 100%; height: 100%; object-fit: contain;">

logo
<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…"
     alt="logo">

logo
<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…"
     alt="logo">

div.slick-slide > div > div.MuiStack-root > img.MuiBox-root
<img class="MuiBox-root mui-style-vkzmdw"
     src="https://dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…">
```

### Recommendations

- Convert all PNGs on `dhpadmin.dinehome.no` to **WebP** (and ideally **AVIF**); serve via `<picture>` or Next.js `<Image>`.
- Generate **multiple responsive sizes** and use `srcset` / `sizes`.
- Compress PNG/JPG sources (e.g. `sharp`, `squoosh`, `imagemin`).
- Serve a **Next.js `<Image>` loader** configured for the remote host so optimization and cache work end-to-end.
- Add `loading="lazy"` to off-screen images, `decoding="async"`, and `fetchpriority="high"` only on the LCP image.
- Always set explicit `width` and `height` attributes (see §17).

---

## 4. Cache Lifetimes (Inefficient Cache TTL)

**Potential savings: ~934 KiB (Desktop) on repeat visits.**

All listed assets are served with TTL of **15d 10h 26m 40s** (~15 days). For immutable, content-hashed files (images, logos), this should be **1 year (`max-age=31536000, immutable`)**.

### Affected assets (dhpadmin.dinehome.no — 1st party)

| Resource | Cache TTL | Transfer Size |
|---|---|---|
| …cuisine/2025-03-11-67d0a765bdf7f.png | 15d 10h 26m 40s | 1,635 KiB |
| …product/2025-10-08-68e64d89c75c2.png | 15d 10h 26m 40s | 721 KiB |
| …product/2025-10-08-68e652cb4e881.png | 15d 10h 26m 40s | 714 KiB |
| …cuisine/2025-03-12-67d144036b262.png | 15d 10h 26m 40s | 651 KiB |
| …cuisine/2025-03-11-67d0a651e8eb0.png | 15d 10h 26m 40s | 633 KiB |
| …cuisine/2025-03-11-67d0a651e8eb0.png | 15d 10h 26m 40s | 633 KiB |
| …cuisine/2025-03-12-67d140b9cf44c.png | 15d 10h 26m 40s | 575 KiB |
| …cuisine/2025-03-12-67d1403fb00fa.png | 15d 10h 26m 40s | 539 KiB |
| …cuisine/2025-03-12-67d13dc0bf97c.png | 15d 10h 26m 40s | 522 KiB |
| …cuisine/2025-03-12-67d143e14aa97.png | 15d 10h 26m 40s | 357 KiB |
| …react_restaurant_logos/2025-05-08-681c49df16972.png | 15d 10h 26m 40s | 308 KiB |
| …react_delivery_section_image/2025-03-08-67cc229774d9c.png | 15d 10h 26m 40s | 303 KiB |
| …product/2026-02-15-6991afcf0f1ff.png | 15d 10h 26m 40s | 179 KiB |
| …react_restaurant_section_image/2024-10-29-6721055b2ac30.png | 15d 10h 26m 40s | 165 KiB |
| …react_restaurant_logos/2025-03-30-67e9a5323ac1f.png | 15d 10h 26m 40s | 164 KiB |
| …react_restaurant_logos/2025-03-30-67e9a517c94dd.png | 15d 10h 26m 40s | 91 KiB |
| …react_restaurant_logos/2025-03-30-67e9a5b76d6f7.png | 15d 10h 26m 40s | 89 KiB |
| …react_restaurant_logos/2025-03-30-67e9a4ff1c2a8.png | 15d 10h 26m 40s | 89 KiB |
| …business/2024-09-03-66d76dc87c010.png | 15d 10h 26m 40s | 82 KiB |
| …business/2024-09-03-66d76dc87c010.png | 15d 10h 26m 40s | 82 KiB |
| …cuisine/2025-03-12-67d142ebc01b2.png | 15d 10h 26m 40s | 82 KiB |
| …cuisine/2025-03-12-67d142ebc01b2.png | 15d 10h 26m 40s | 82 KiB |
| …business/2024-09-03-66d76dc879321.png | 15d 10h 26m 40s | 79 KiB |
| …business/2024-09-03-66d76dc879321.png | 15d 10h 26m 40s | 79 KiB |
| …react_restaurant_logos/2025-03-30-67e9a580ea639.png | 15d 10h 26m 40s | 78 KiB |
| …react_restaurant_logos/2025-03-30-67e9a5575b9c4.png | 15d 10h 26m 40s | 77 KiB |
| …react_restaurant_logos/2025-03-30-67e9a4f79ad8c.png | 15d 10h 26m 40s | 63 KiB |
| …react_restaurant_logos/2025-03-30-67e9a5093e4d1.png | 15d 10h 26m 40s | 62 KiB |
| …react_restaurant_logos/2025-03-30-67e9a52074c3d.png | 15d 10h 26m 40s | 58 KiB |
| …react_restaurant_logos/2025-03-30-67e9a5a1f1346.png | 15d 10h 26m 40s | 51 KiB |
| …product/2025-12-01-692d55fb6638b.png | 15d 10h 26m 40s | 41 KiB |
| …react_restaurant_logos/2025-03-30-67e9a5ae7cd4d.png | 15d 10h 26m 40s | 39 KiB |
| …react_restaurant_logos/2025-03-30-67e9a53a91d69.png | 15d 10h 26m 40s | 37 KiB |
| …react_restaurant_logos/2025-03-30-67e9a576db781.png | 15d 10h 26m 40s | 37 KiB |
| …react_restaurant_logos/2025-03-30-67e9a099ecad5.png | 15d 10h 26m 40s | 36 KiB |
| …react_restaurant_logos/2025-03-30-67e9a529875b2.png | 15d 10h 26m 40s | 23 KiB |
| …react_restaurant_logos/2025-03-30-67e9a59409708.png | 15d 10h 26m 40s | 20 KiB |
| …react_restaurant_logos/2025-03-30-67e9a54d1eb9d.png | 15d 10h 26m 40s | 16 KiB |
| …react_restaurant_logos/2025-03-30-67e9a544b9821.png | 15d 10h 26m 40s | 13 KiB |
| …react_restaurant_logos/2025-05-08-681c49c4b3740.png | 15d 10h 26m 40s | 8 KiB |

### Recommendations

Configure the backend (Laravel `dhpadmin.dinehome.no` storage) / CDN:

```nginx
# Example nginx response headers for /storage/app/public/...
Cache-Control: public, max-age=31536000, immutable
```

- Serve uploaded, content-hashed files with **1-year immutable** cache.
- Introduce a CDN (Cloudflare, BunnyCDN, Fastly) in front of `dhpadmin.dinehome.no` for global edge caching.
- Add `ETag` / `Last-Modified` headers consistently.

---

## 5. Forced Reflow

A forced reflow occurs when JavaScript queries geometric properties (such as `offsetWidth`) after styles have been invalidated by a change to the DOM state. This can result in poor performance.

**Status:** Unscored (diagnostic)

| Source | Total reflow time |
|---|---|
| …pages/_app-d3cffc68c5044e37.js:151:2198628  (dinehome.no) | 80 ms |
| [unattributed] | 24 ms |
| …pages/_app-d3cffc68c5044e37.js:151:2198628  (dinehome.no) | 21 ms |
| …pages/_app-d3cffc68c5044e37.js:1:78820  (dinehome.no) | 17 ms |

### Recommendations

- Batch DOM reads before writes (read → write pattern).
- Avoid calling `offsetWidth`, `getBoundingClientRect`, `scrollTop`, etc. inside render / resize loops.
- Use `ResizeObserver` / `IntersectionObserver` instead of manual measurement in effects.
- Audit the `_app` bundle around the flagged offsets; likely candidates are carousels (slick-carousel) and MUI layout measurement.

---

## 6. LCP Breakdown

Each subpart has specific improvement strategies. Ideally, most of the LCP time should be spent on loading the resources, not within delays. **Status: Unscored.**

| Subpart | Duration |
|---|---|
| Time to first byte | 0 ms |
| Resource load delay | **7,410 ms** |
| Resource load duration | 230 ms |
| Element render delay | 690 ms |

### LCP element

```html
<img alt="Hero background"
     sizes="50vw"
     srcset="/_next/image?url=%2Fstatic%2Fherosection.svg&w=384&q=75 384w, /_next/image…"
     src="https://dinehome.no/_next/image?url=%2Fstatic%2Fherosection.svg&w=750&q=75"
     decoding="async"
     data-nimg="fill"
     style="position: absolute; inset: 0px; box-sizing: border-box; padding: 0px;">
```

### Recommendations

- The **Resource load delay of 7.4 s is the dominant problem.** The browser is discovering the LCP image far too late (likely because heavy third-party scripts and chained API calls precede it).
- Add an explicit `<link rel="preload" as="image" ...>` for the hero image, or use Next.js `<Image priority fetchPriority="high">`.
- Since `herosection.svg` is an SVG being resized via `/_next/image`, consider serving the SVG directly (`<img src="/static/herosection.svg" fetchpriority="high">`) or pre-rasterizing to WebP.
- Remove `sizes="50vw"` if the hero occupies 100vw; use `sizes="100vw"`.

---

## 7. LCP Request Recovery

Optimize LCP by making the LCP image discoverable from the HTML immediately, and avoiding lazy-loading. **Status: Unscored.**

- lazy-load: **not applied** ✅
- `fetchpriority="high"`: **should be applied** ⚠️
- Request is discoverable in initial document: ✅

### LCP element

```html
<img alt="Hero background"
     sizes="50vw"
     srcset="/_next/image?url=%2Fstatic%2Fherosection.svg&w=384&q=75 384w, /_next/image…"
     src="https://dinehome.no/_next/image?url=%2Fstatic%2Fherosection.svg&w=750&q=75"
     decoding="async"
     data-nimg="fill"
     style="position: absolute; inset: 0px; box-sizing: border-box; padding: 0px;">
```

### Fix (Next.js)

```jsx
import Image from "next/image";

<Image
  src="/static/herosection.svg"
  alt="Hero background"
  fill
  priority
  fetchPriority="high"
  sizes="100vw"
/>
```

---

## 8. Network Dependency Tree

**Warnings:** More than 4 preconnect connections were found. These should be used sparingly and only to the most important origins.

Avoid chaining critical requests by reducing the length of chains, reducing the download size of resources, or deferring the download of unnecessary resources to improve page load. **Status: Unscored.**

- **Maximum critical path latency: 5,176 ms**

### Chain

- Initial Navigation
  - `https://dinehome.no` — 5,125 ms, 16.88 KiB
    - `…dinehome-v2/installations` (firebaseinstallations.googleapis.com) — 1,080 ms, 0.95 KiB
    - `/g/collect?v=…` (www.google-analytics.com) — 1,078 ms, 0.78 KiB
    - `/g/collect?v=…` (www.google-analytics.com) — 5,089 ms, 0.00 KiB
    - `/g/collect?v=…` (www.google.com) — 5,090 ms, 0.00 KiB
    - `/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31` (fonts.gstatic.com) — 5,175 ms, 76.66 KiB
      - `…v31/iJWKBXyIf….woff2` (fonts.gstatic.com) — 5,176 ms, 35.29 KiB
    - `/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31` (fonts.gstatic.com) — 349 ms, 76.66 KiB
      - `…v31/iJWKBXyIf….woff2` (fonts.gstatic.com) — 344 ms, 35.29 KiB
    - `…guest/request` (dhpadmin.dinehome.no) — 5,087 ms, 0.00 KiB
      - `…cart/list?guest_id=null` (dhpadmin.dinehome.no) — 4,830 ms, 0.50 KiB
    - `…v1/config` (dhpadmin.dinehome.no) — 5,059 ms, 5.79 KiB
      - `…v1/react-landing-page` (dhpadmin.dinehome.no) — 5,087 ms, 0.00 KiB
        - `…cuisine/random` (dhpadmin.dinehome.no) — 4,708 ms, 1.09 KiB
        - `…products/random-popular` (dhpadmin.dinehome.no) — 5,089 ms, 0.00 KiB
        - `…1:992…:web:0aa31f6…/webConfig` (firebase.googleapis.com) — 613 ms, 0.69 KiB
          - `…v1/react-landing-page` (dhpadmin.dinehome.no) — 5,089 ms, 0.00 KiB

### Recommendations

- Parallelize independent API calls (`/v1/config`, `/guest/request`, `/cart/list`, `/cuisine/random`, `/products/random-popular`) with `Promise.all` or route-level SSR.
- Move `firebaseinstallations` + Firebase init **after** first paint (use dynamic `import()` in an `idleCallback`).
- Delay Google Analytics / gtag until `load` or user interaction.
- Self-host critical fonts (`.woff2`) with `font-display: swap` and `<link rel="preload" as="font" type="font/woff2" crossorigin>`.

---

## 9. Preconnected Origins & Candidates

`preconnect` hints help the browser establish a connection earlier in the page load, saving time when the first request for that origin is made.

### Existing preconnects

| Origin | Source |
|---|---|
| `https://fonts.googleapis.com/` | — |
| `https://fonts.gstatic.com/` | — |
| `https://fonts.gstatic.com/` | — |
| `https://fonts.googleapis.com/` | `head > link` — `<link rel="preconnect" href="https://fonts.googleapis.com" crossorigin="anonymous">` |
| `https://fonts.gstatic.com/` | `head > link` — `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous">` |
| `https://fonts.gstatic.com/` | `head > link` — `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">` |

### Preconnect candidates

- No additional origins are good candidates for preconnecting.

### Recommendations

- Deduplicate preconnect links (currently `fonts.googleapis.com` appears twice, `fonts.gstatic.com` three times).
- Keep ≤ 4 preconnect hints. Ensure `crossorigin` attribute is consistent (use `crossorigin="anonymous"` for fonts).

---

## 10. Legacy JavaScript (22 KiB)

Polyfills and transforms enable older browsers to use new JavaScript features. However, many aren't necessary for modern browsers. Consider modifying your JavaScript build process to not transpile Baseline features, unless you know you must support older browsers.
**Affects: LCP, FCP. Status: Unscored.**

| URL | Detected Polyfill / Transform | Wasted bytes |
|---|---|---|
| **dinehome.no (1st party)** | | **22.0 KiB** |
| …chunks/main-f725cdd634feee9a.js | | 12.3 KiB |
| …chunks/main-f725cdd634feee9a.js:1:1254 | `@babel/plugin-transform-classes` | |
| …chunks/main-f725cdd634feee9a.js:1:5365 | `@babel/plugin-transform-spread` | |
| …chunks/main-f725cdd634feee9a.js:1:8759 | `Array.prototype.flat` | |
| …chunks/main-f725cdd634feee9a.js:1:8872 | `Array.prototype.flatMap` | |
| …chunks/main-f725cdd634feee9a.js:1:9256 | `Object.fromEntries` | |
| …chunks/main-f725cdd634feee9a.js:1:8501 | `String.prototype.trimEnd` | |
| …chunks/main-f725cdd634feee9a.js:1:8416 | `String.prototype.trimStart` | |
| …pages/_app-d3cffc68c5044e37.js | | 9.7 KiB |
| …pages/_app-d3cffc68c5044e37.js:151:1964920 | `@babel/plugin-transform-classes` | |
| …pages/_app-d3cffc68c5044e37.js:151:426658 | `@babel/plugin-transform-spread` | |
| …pages/_app-d3cffc68c5044e37.js:151:2336391 | `Array.prototype.filter` | |
| …pages/_app-d3cffc68c5044e37.js:151:2337758 | `Object.assign` | |

### Recommendations

- In `next.config.js`, raise the browserslist / SWC target to modern browsers:

  ```json
  // package.json
  "browserslist": [
    "last 2 Chrome versions",
    "last 2 Firefox versions",
    "last 2 Safari versions",
    "last 2 Edge versions",
    "not dead",
    "not ie 11"
  ]
  ```

- Use Next.js SWC (default since v12) and avoid `@babel/preset-env` with legacy targets.
- Remove polyfills for `Array.prototype.flat/flatMap`, `Object.fromEntries`, `String.prototype.trimEnd/trimStart`, `Object.assign`, `Array.prototype.filter` — all are Baseline since 2019.

---

## 11. Layout Shift Culprits (CLS)

Layout shifts occur when elements move absent any user interaction. Investigate the causes of layout shifts, such as elements being added, removed, or their fonts changing as the page loads. **Affects: CLS. Status: Unscored.**

| Element | Layout shift score |
|---|---|
| **Total** | **0.029** |
| *Always Warm Food Over 60°C Fresh Lower Fees More Left For The Restaurant Fr…* `<div class="MuiContainer-root MuiContainer-maxWidthLg mui-style-159cdno">` | 0.029 |

### Recommendations

- Reserve vertical space for the "Always Warm Food…" banner with a min-height or skeleton.
- Preload and lock dimensions of above-the-fold images.
- Use `font-display: optional` or self-host fonts to avoid FOUT-induced shifts.

---

## 12. Optimize DOM Size

A large DOM can increase the duration of style calculations and layout reflows, impacting page responsiveness. A large DOM will also increase memory usage.
**Status: Unscored.**

| Statistic | Element | Value |
|---|---|---|
| Total elements | — | **616** |
| DOM depth | `div.MuiInputBase-root > button.MuiButtonBase-root > svg.MuiSvgIcon-root > path` — `<path d="M12 8c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4m8.94 3c-.46-4.17…">` | **17** |
| Most children | `div.MuiBox-root > div.slick-slider > div.slick-list > div.slick-track` — `<div class="slick-track" style="opacity: 1; transform: translate3d(-5352px, 0px, 0px); width: 10258px;">` | **46** |

### Recommendations

- Virtualize long carousels (`slick-carousel` with 46 children) — consider `react-window` or `swiper` lazy mode.
- Reduce deeply nested MUI wrappers; use the `sx` prop or unstyled primitives where possible.

---

## 13. 3rd Parties

3rd party code can significantly impact load performance. Reduce and defer loading of 3rd party code to prioritize your page's content. **Status: Unscored.**

| 3rd party | Transfer size | Main thread time |
|---|---|---|
| **Google Tag Manager** (tag-manager) | **282 KiB** | **343 ms** |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00` (www.googletagmanager.com) | 282 KiB | 343 ms |
| **Google Maps** (utility) | **373 KiB** | **283 ms** |
| …9c/main.js (maps.googleapis.com) | 167 KiB | 141 ms |
| …9c/common.js (maps.googleapis.com) | 75 KiB | 77 ms |
| …9c/util.js (maps.googleapis.com) | 71 KiB | 38 ms |
| …9c/map.js (maps.googleapis.com) | 52 KiB | 21 ms |
| …api/js?libraries=… (maps.googleapis.com) | 6 KiB | 5 ms |
| …mapsjs/gen_204?csp_test=true (maps.googleapis.com) | 1 KiB | 0 ms |
| **Other Google APIs/SDKs** (utility) | **96 KiB** | **46 ms** |
| /gsi/client (accounts.google.com) | 96 KiB | 46 ms |
| **Google Fonts** (cdn) | **225 KiB** | **0 ms** |
| `/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31` (fonts.gstatic.com) | 153 KiB | 0 ms |
| `…v31/iJWKBXyIf….woff2` (fonts.gstatic.com) | 71 KiB | 0 ms |
| `/css2?family=Signika+Negative:wght@400;600;700&display=swap` (fonts.googleapis.com) | 1 KiB | 0 ms |
| **Firebase** (utility) | **2 KiB** | **0 ms** |
| `…1:992…:web:0aa31f6…/webConfig` (firebase.googleapis.com) | 1 KiB | 0 ms |
| `…dinehome-v2/installations` (firebaseinstallations.googleapis.com) | 1 KiB | 0 ms |
| **Google Analytics** (analytics) | **2 KiB** | **0 ms** |
| `/g/collect?v=…` (www.google-analytics.com) | 1 KiB | 0 ms |
| `/g/collect?v=…` (www.google-analytics.com) | 1 KiB | 0 ms |

> These insights are also available in the Chrome DevTools Performance Panel — record a trace to view more detailed information.

### Recommendations

- Load **Google Tag Manager** with `strategy="lazyOnload"` (Next.js `<Script>`), or self-host `gtm.js`.
- Load **Google Maps** only on pages that need it, and only when the map container enters the viewport.
- Load **Google Identity Services (gsi/client)** on click of "Sign in with Google", not at page load.
- Self-host the `Signika Negative` font `.woff2` files to remove blocking calls to `fonts.googleapis.com` / `fonts.gstatic.com`.

---

## 14. Reduce JavaScript Execution Time (3.5 s)

Consider reducing the time spent parsing, compiling, and executing JS. You may find delivering smaller JS payloads helps with this.
**Affects: TBT. Status: Unscored.**

| URL | Total CPU Time | Script Evaluation | Script Parse |
|---|---|---|---|
| **dinehome.no (1st party)** | **6,967 ms** | **2,152 ms** | **651 ms** |
| `https://dinehome.no` | 3,734 ms | 3 ms | 0 ms |
| …pages/_app-d3cffc68c5044e37.js | 1,572 ms | 842 ms | 577 ms |
| …pages/index-73915a4a0340995a.js | 944 ms | 812 ms | 1 ms |
| …chunks/9160.a7b2c9ce8238c894.js | 498 ms | 425 ms | 5 ms |
| …chunks/framework-3dd0632da82b5311.js | 127 ms | 35 ms | 40 ms |
| …chunks/main-f725cdd634feee9a.js | 92 ms | 35 ms | 28 ms |
| **Unattributable** | **479 ms** | **19 ms** | **0 ms** |
| Unattributable | 479 ms | 19 ms | 0 ms |
| **Google Maps (utility)** | **466 ms** | **157 ms** | **123 ms** |
| …9c/util.js | 220 ms | 15 ms | 26 ms |
| …9c/main.js | 168 ms | 94 ms | 68 ms |
| …9c/common.js | 78 ms | 48 ms | 29 ms |
| **Google Tag Manager (tag-manager)** | **347 ms** | **237 ms** | **107 ms** |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00` | 347 ms | 237 ms | 107 ms |
| **Other Google APIs/SDKs (utility)** | **83 ms** | **26 ms** | **57 ms** |
| `/gsi/client` | 83 ms | 26 ms | 57 ms |

### Recommendations

- Dynamic `import()` heavy components (maps, charts, carousels) with `next/dynamic({ ssr: false })`.
- Split `_app` and `pages/index` bundles via route-level code splitting.
- Tree-shake MUI imports (`import Button from '@mui/material/Button'` instead of `import { Button } from '@mui/material'`).

---

## 15. Minimize Main-Thread Work (8.4 s)

Consider reducing the time spent parsing, compiling and executing JS. You may find delivering smaller JS payloads helps with this. **Affects: TBT. Status: Unscored.**

| Category | Time Spent |
|---|---|
| Script Evaluation | 2,606 ms |
| Style & Layout | 2,147 ms |
| Other | 1,777 ms |
| Script Parsing & Compilation | 967 ms |
| Rendering | 536 ms |
| Garbage Collection | 346 ms |
| Parse HTML & CSS | 15 ms |

### Recommendations

- Cut JavaScript payload (see §14 + §16) — the two biggest categories (Script Evaluation + Style & Layout) sum to **4.75 s**.
- Reduce number of MUI `style=` inline objects; use static CSS classes where possible to cut Style & Layout work.

---

## 16. Reduce Unused JavaScript (1,405 KiB Desktop)

Reduce unused JavaScript and defer loading scripts until they are required to decrease bytes consumed by network activity. **Affects: LCP, FCP. Status: Unscored.**

> - Use **Webpack Bundle Analyzer** to detect unused JavaScript code.
> - If you are not server-side rendering, split your JavaScript bundles with `React.lazy()`. Otherwise, code-split using a third-party library such as `loadable-components`.

| URL | Transfer Size | Est Savings |
|---|---|---|
| **dinehome.no (1st party)** | **1,512.1 KiB** | **891.2 KiB** |
| …pages/_app-d3cffc68c5044e37.js | 738.2 KiB | 440.9 KiB |
| …pages/_app-d3cffc68c5044e37.js | 738.2 KiB | 430.1 KiB |
| …chunks/main-f725cdd634feee9a.js | 35.6 KiB | 20.2 KiB |
| **Google Maps (utility)** | **359.2 KiB** | **234.1 KiB** |
| …9c/main.js | 82.7 KiB | 54.0 KiB |
| …9c/main.js | 82.7 KiB | 53.9 KiB |
| …9c/common.js | 36.8 KiB | 27.3 KiB |
| …9c/common.js | 36.8 KiB | 27.0 KiB |
| …9c/util.js | 69.6 KiB | 26.3 KiB |
| …9c/map.js | 25.3 KiB | 22.8 KiB |
| …9c/map.js | 25.3 KiB | 22.8 KiB |
| **Other Google APIs/SDKs (utility)** | **190.2 KiB** | **159.3 KiB** |
| /gsi/client | 95.1 KiB | 79.9 KiB |
| /gsi/client | 95.1 KiB | 79.3 KiB |
| **Google Tag Manager (tag-manager)** | **280.5 KiB** | **120.3 KiB** |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00` | 140.3 KiB | 60.2 KiB |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00` | 140.3 KiB | 60.1 KiB |

### Recommendations

- Run `ANALYZE=true next build` with `@next/bundle-analyzer` to see what's inside `_app`.
- Split Maps / GSI / GTM out of the critical path (see §13).
- Remove duplicate imports of the same library (Lighthouse is counting each twice — indicating double-loading).

---

## 17. Image Elements Do Not Have Explicit Width and Height

Set an explicit `width` and `height` on image elements to reduce layout shifts and improve CLS. **Affects: CLS. Status: Unscored.**

> Use the `next/image` component to make sure images are always sized appropriately.

| URL | Element |
|---|---|
| **dinehome.no (1st party)** | |
| `…business/2024-09-03-66d76dc87c010.png` (dhpadmin.dinehome.no) | `<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…" alt="logo">` |
| `…business/2024-09-03-66d76dc879321.png` (dhpadmin.dinehome.no) | `<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…" alt="logo">` |
| `…media/us.b358a5c6.svg` (dinehome.no) | `<img width="20px" src="/_next/static/media/us.b358a5c6.svg">` (missing `height`) |

### Recommendations

- Migrate `<img>` to Next.js `<Image>` with explicit `width` and `height`, or for responsive layouts with `fill` + a sized parent.
- The country-flag `us.b358a5c6.svg` image has only `width="20px"` — also add `height="20px"`.

---

## 18. Reduce Unused CSS (12 KiB)

Reduce unused rules from stylesheets and defer CSS not used for above-the-fold content to decrease bytes consumed by network activity.
**Affects: LCP, FCP. Status: Unscored.**

> Consider setting up **PurgeCSS** in Next.js configuration to remove unused rules from stylesheets.

| URL | Transfer Size | Est Savings |
|---|---|---|
| `.mui-style-1jnwjiq { top: 0px; animation: 0.4s ease 0s 1 normal none running fadeInDown; … } …` | 16.9 KiB | **11.5 KiB** |

### Recommendations

- Inline critical CSS for above-the-fold content.
- Defer non-critical MUI/emotion stylesheets.
- Audit `mui-style-*` class generation; large animation CSS blocks suggest unused keyframes.

---

## 19. Avoid Enormous Network Payloads

Large network payloads cost users real money and are highly correlated with long load times. **Status: Unscored.**

| URL | Transfer Size |
|---|---|
| **dinehome.no (1st party)** | **8,878.1 KiB** |
| `…cuisine/2025-03-11-67d0a765bdf7f.png` (dhpadmin.dinehome.no) | 1,634.9 KiB |
| `…media/footerBG.da97acc1.png` (dinehome.no) | 882.9 KiB |
| `…media/footerBG.da97acc1.png` (dinehome.no) | 882.9 KiB |
| `/static/workerWoman.svg` (dinehome.no) | 880.1 KiB |
| `/static/tabMen.svg` (dinehome.no) | 866.3 KiB |
| `/static/workerMen.svg` (dinehome.no) | 819.4 KiB |
| `…pages/_app-d3cffc68c5044e37.js` (dinehome.no) | 738.7 KiB |
| `…pages/_app-d3cffc68c5044e37.js` (dinehome.no) | 738.7 KiB |
| `…product/2025-10-08-68e64d89c75c2.png` (dhpadmin.dinehome.no) | 720.7 KiB |
| `…product/2025-10-08-68e652cb4e881.png` (dhpadmin.dinehome.no) | 713.6 KiB |

### Recommendations

- `footerBG.png` is requested **twice** (~1.76 MB duplicate). Deduplicate and switch to WebP (~10× smaller).
- `workerWoman.svg`, `tabMen.svg`, `workerMen.svg` are **870 KiB SVGs** — these almost certainly contain embedded bitmap data. Re-export as optimized SVG (SVGO) or as WebP/AVIF.
- `_app.js` is **738 KiB twice** — split and lazy-load (see §16).

---

## 20. Consolidated Recommendations

### 20.1 High-impact (do first)

1. **Fix LCP resource load delay (7.4 s)** — preload hero, switch to Next `<Image priority fetchPriority="high">`, serve WebP.
2. **Compress & convert all `dhpadmin.dinehome.no` PNGs** to WebP/AVIF with responsive `srcset` — reclaim **~9 MB**.
3. **Set `Cache-Control: public, max-age=31536000, immutable`** on all uploaded images — reclaim **~934 KiB** per repeat visit.
4. **Parallelize startup API calls** (`/guest/request`, `/cart/list`, `/v1/config`, `/v1/react-landing-page`, `/cuisine/random`, `/products/random-popular`) to cut **~5 s** off critical chain.
5. **Defer Google Tag Manager / Analytics / Maps / Firebase / GSI** until after interactive or on-demand.
6. **Deduplicate `footerBG.png` and re-encode `workerWoman.svg`, `tabMen.svg`, `workerMen.svg`** — reclaim **~4.3 MB**.

### 20.2 Medium-impact

7. Upgrade SWC / browserslist target to remove **22 KiB** of legacy polyfills.
8. Analyze and code-split `_app.js` with `@next/bundle-analyzer`; remove **~890 KiB** unused JS.
9. Self-host Signika Negative font (`.woff2`) with `font-display: swap` and a `<link rel="preload">`.
10. Virtualize the slick carousel with 46 children to shrink DOM and cut layout work.

### 20.3 Low-impact / polish

11. Add explicit `width` / `height` on all logo `<img>` and the country-flag SVG.
12. Remove duplicate `<link rel="preconnect">` hints (keep ≤ 4).
13. Fix forced reflows in `_app.js` (batch DOM reads before writes).
14. Introduce PurgeCSS / critical-CSS extraction to cut **~11.5 KiB** unused CSS.

### 20.4 SEO follow-ups (recommended next audit)

While this audit focused on Core Web Vitals, future SEO passes should verify:

- Sitemap (`/sitemap.xml`) and `robots.txt` completeness.
- Per-page `<title>` and `<meta name="description">` uniqueness.
- Open Graph / Twitter Card metadata for restaurant pages.
- Structured data (`Restaurant`, `Menu`, `LocalBusiness` JSON-LD).
- Canonical URLs across language variants.
- `hreflang` if the site serves `nb-NO` and `en-US` audiences.
- Image `alt` text quality (several flagged images have generic `alt="logo"`).

---

*End of report.*
