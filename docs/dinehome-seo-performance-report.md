# Dinehome SEO and Performance Optimization Report

**Website:** [dinehome.no](https://dinehome.no)  
**Admin Panel:** dhpadmin.dinehome.no  
**Report Date:** April 2026  
**Scope:** Desktop and Mobile App (Responsive)

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Performance Overview](#2-performance-overview)
3. [Core Web Vitals](#3-core-web-vitals)
   - 3.1 [First Contentful Paint (FCP)](#31-first-contentful-paint-fcp)
   - 3.2 [Largest Contentful Paint (LCP)](#32-largest-contentful-paint-lcp)
   - 3.3 [Total Blocking Time (TBT)](#33-total-blocking-time-tbt)
   - 3.4 [Cumulative Layout Shift (CLS)](#34-cumulative-layout-shift-cls)
   - 3.5 [Speed Index](#35-speed-index)
4. [Image Delivery Optimization](#4-image-delivery-optimization)
   - 4.1 [Affected Images Inventory](#41-affected-images-inventory)
   - 4.2 [Image Optimization Recommendations](#42-image-optimization-recommendations)
5. [Render-Blocking Requests](#5-render-blocking-requests)
6. [Cache Policy Analysis](#6-cache-policy-analysis)
   - 6.1 [First-Party Cache TTL Inventory](#61-first-party-cache-ttl-inventory)
7. [Forced Reflow Analysis](#7-forced-reflow-analysis)
8. [LCP Breakdown](#8-lcp-breakdown)
   - 8.1 [LCP Subpart Durations](#81-lcp-subpart-durations)
   - 8.2 [LCP Request Discovery](#82-lcp-request-discovery)
9. [Network Dependency Tree](#9-network-dependency-tree)
   - 9.1 [Critical Request Chains](#91-critical-request-chains)
   - 9.2 [Preconnected Origins](#92-preconnected-origins)
   - 9.3 [Preconnect Candidates](#93-preconnect-candidates)
10. [Legacy JavaScript](#10-legacy-javascript)
11. [Layout Shift Culprits](#11-layout-shift-culprits)
12. [DOM Size Optimization](#12-dom-size-optimization)
13. [Third-Party Code Impact](#13-third-party-code-impact)
14. [JavaScript Execution Time](#14-javascript-execution-time)
15. [Main-Thread Work Breakdown](#15-main-thread-work-breakdown)
16. [Unused JavaScript](#16-unused-javascript)
17. [Image Elements Without Explicit Dimensions](#17-image-elements-without-explicit-dimensions)
18. [Unused CSS](#18-unused-css)
19. [Network Payload Analysis](#19-network-payload-analysis)
20. [Recommendations Summary](#20-recommendations-summary)

---

## 1. Executive Summary

This report provides a comprehensive analysis of the **dinehome.no** website performance for both Desktop and Mobile (responsive) platforms. The current performance scores are critically low — **36% on Desktop** and **32% on Mobile** — indicating significant optimization opportunities across image delivery, JavaScript execution, caching strategies, and Core Web Vitals.

Key areas requiring immediate attention:

- **Image delivery**: ~9 MB of unoptimized images on Desktop, ~8 MB on Mobile
- **Largest Contentful Paint**: 9.1s Desktop / 34.1s Mobile (far exceeding the 2.5s target)
- **Total Blocking Time**: 1,180ms Desktop / 410ms Mobile
- **Unused JavaScript**: ~1,405 KiB of unused JS code
- **Cache policy**: Current TTL of ~15 days is suboptimal for static assets

---

## 2. Performance Overview

| Metric                      | Desktop       | Mobile App (Responsive) | Target (Good) |
|-----------------------------|---------------|-------------------------|---------------|
| **Performance Score**       | 36%           | 32%                     | 90%+          |
| **First Contentful Paint**  | 0.9s          | 4.4s                    | ≤ 1.8s        |
| **Largest Contentful Paint**| 9.1s          | 34.1s                   | ≤ 2.5s        |
| **Total Blocking Time**     | 1,180ms       | 410ms                   | ≤ 200ms       |
| **Cumulative Layout Shift** | 0.029         | 0.294                   | ≤ 0.1         |
| **Speed Index**             | 7.1s          | 18.8s                   | ≤ 3.4s        |
| **Render-Blocking Requests**| 40ms          | 150ms                   | 0ms           |
| **Image Delivery (savings)**| 9,033 KiB     | 8,152 KiB               | Optimized     |

---

## 3. Core Web Vitals

### 3.1 First Contentful Paint (FCP)

| Platform | Current | Target (Good) | Status |
|----------|---------|---------------|--------|
| Desktop  | 0.9s    | ≤ 1.8s        | ✅ Good |
| Mobile   | 4.4s    | ≤ 1.8s        | ❌ Poor |

**Analysis:** Desktop FCP is within acceptable range. Mobile FCP at 4.4s is significantly above the 1.8s threshold, indicating slow initial rendering on mobile devices.

### 3.2 Largest Contentful Paint (LCP)

| Platform | Current | Target (Good) | Status |
|----------|---------|---------------|--------|
| Desktop  | 9.1s    | ≤ 2.5s        | ❌ Poor |
| Mobile   | 34.1s   | ≤ 2.5s        | ❌ Poor |

**Analysis:** LCP is critically poor on both platforms. The hero image is the LCP element and takes over 7 seconds in resource load delay alone. This is the highest-priority item to fix.

### 3.3 Total Blocking Time (TBT)

| Platform | Current  | Target (Good) | Status |
|----------|----------|---------------|--------|
| Desktop  | 1,180ms  | ≤ 200ms       | ❌ Poor |
| Mobile   | 410ms    | ≤ 200ms       | ❌ Poor |

**Analysis:** Both platforms exceed the 200ms threshold. Heavy JavaScript execution on the main thread is the primary cause.

### 3.4 Cumulative Layout Shift (CLS)

| Platform | Current | Target (Good) | Status     |
|----------|---------|---------------|------------|
| Desktop  | 0.029   | ≤ 0.1         | ✅ Good     |
| Mobile   | 0.294   | ≤ 0.1         | ❌ Poor     |

**Analysis:** Desktop CLS is acceptable. Mobile CLS at 0.294 is nearly 3x the threshold, primarily caused by layout shifts from dynamically loaded content and images without explicit dimensions.

### 3.5 Speed Index

| Platform | Current | Target (Good) | Status |
|----------|---------|---------------|--------|
| Desktop  | 7.1s    | ≤ 3.4s        | ❌ Poor |
| Mobile   | 18.8s   | ≤ 3.4s        | ❌ Poor |

**Analysis:** Speed Index is poor on both platforms, reflecting slow visual completeness of the page.

---

## 4. Image Delivery Optimization

**Total savings potential:** 9,033 KiB (Desktop) / 8,152 KiB (Mobile)

### 4.1 Affected Images Inventory

The following images were identified as requiring optimization:

| # | Image Element | Alt Text | CSS Styling | Source URL Pattern |
|---|---------------|----------|-------------|--------------------|
| 1 | `<img>` | Sushi | `width: 100%; height: 100%; object-fit: contain;` | `dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a76…` |
| 2 | `<img>` | Taj Indisk Restaurant | `width: 100%; height: 100%; object-fit: cover;` | `dhpadmin.dinehome.no/storage/app/public/product/2025-10-08-68e64d8…` |
| 3 | `<img>` | Taj Indisk Restaurant | `width: 100%; height: 100%; object-fit: cover;` | `dhpadmin.dinehome.no/storage/app/public/product/2025-10-08-68e652c…` |
| 4 | `<img>` | Italian | `width: 100%; height: 100%; object-fit: contain;` | `dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a65…` |
| 5 | `<img>` | Italian (duplicate) | `width: 100%; height: 100%; object-fit: contain;` | `dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a65…` |
| 6 | `<img>` | Pasta | `width: 100%; height: 100%; object-fit: contain;` | `dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d1403…` |
| 7 | `<img>` | Afrikansk | `width: 100%; height: 100%; object-fit: contain;` | `dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d143e…` |
| 8 | `<img class="MuiBox-root mui-style-vkzmdw">` | *(no alt text)* | MUI styled | `dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…` |
| 9 | `<img>` | SMAK PIZZA OG GATEKJØKKEN | `width: 100%; height: 100%; object-fit: cover;` | `dhpadmin.dinehome.no/storage/app/public/product/2026-02-15-6991afc…` |
| 10 | `<img class="MuiBox-root mui-style-vkzmdw">` | *(no alt text)* | MUI styled | `dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…` |
| 11 | `<img>` (inside `div.mui-style-rabwsm`) | Hamburger | `width: 100%; height: 100%; object-fit: contain;` | `dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d142e…` |
| 12 | `<img>` | logo | *(none specified)* | `dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…` |
| 13 | `<img>` | logo (duplicate) | *(none specified)* | `dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…` |
| 14 | `<img class="MuiBox-root mui-style-vkzmdw">` (inside slick-slide) | *(no alt text)* | MUI styled | `dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…` |

### 4.2 Image Optimization Recommendations

1. **Convert images to modern formats**: Serve images in WebP or AVIF format instead of PNG for 25–50% file size reduction.
2. **Implement responsive images**: Use `srcset` and `sizes` attributes to serve appropriately sized images for different viewport widths.
3. **Use Next.js `next/image` component**: Replace all `<img>` tags with `next/image` for automatic optimization, lazy loading, and responsive sizing.
4. **Add explicit `width` and `height` attributes**: Prevents layout shifts (CLS) by reserving space before the image loads.
5. **Lazy load below-the-fold images**: Only eagerly load images visible in the initial viewport.
6. **Deduplicate images**: Images #4/#5 (Italian) and #12/#13 (logo) appear to be duplicates — ensure they are loaded only once.
7. **Add alt text to all images**: Images #8, #10, and #14 are missing alt text, which hurts accessibility and SEO.

---

## 5. Render-Blocking Requests

| Platform | Current | Target |
|----------|---------|--------|
| Desktop  | 40ms    | 0ms    |
| Mobile   | 150ms   | 0ms    |

**Recommendations:**
- Defer non-critical CSS and JavaScript.
- Inline critical above-the-fold CSS.
- Use `async` or `defer` attributes on script tags.
- Load Google Fonts asynchronously or use `font-display: swap`.

---

## 6. Cache Policy Analysis

**Total cacheable resources with suboptimal TTL:** 934 KiB (Desktop)

All first-party assets from `dhpadmin.dinehome.no` have a uniform cache TTL of **15 days 10 hours 26 minutes 40 seconds**, which is below the recommended minimum of **30 days** for static assets and **1 year** for versioned/hashed assets.

### 6.1 First-Party Cache TTL Inventory

| Resource Path | Origin | Cache TTL | Transfer Size |
|---------------|--------|-----------|---------------|
| `…cuisine/2025-03-11-67d0a765bdf7f.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 1,635 KiB |
| `…product/2025-10-08-68e64d89c75c2.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 721 KiB |
| `…product/2025-10-08-68e652cb4e881.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 714 KiB |
| `…cuisine/2025-03-12-67d144036b262.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 651 KiB |
| `…cuisine/2025-03-11-67d0a651e8eb0.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 633 KiB |
| `…cuisine/2025-03-11-67d0a651e8eb0.png` (duplicate) | dhpadmin.dinehome.no | 15d 10h 26m 40s | 633 KiB |
| `…cuisine/2025-03-12-67d140b9cf44c.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 575 KiB |
| `…cuisine/2025-03-12-67d1403fb00fa.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 539 KiB |
| `…cuisine/2025-03-12-67d13dc0bf97c.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 522 KiB |
| `…cuisine/2025-03-12-67d143e14aa97.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 357 KiB |
| `…react_restaurant_logos/2025-05-08-681c49df16972.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 308 KiB |
| `…react_delivery_section_image/2025-03-08-67cc229774d9c.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 303 KiB |
| `…product/2026-02-15-6991afcf0f1ff.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 179 KiB |
| `…react_restaurant_section_image/2024-10-29-6721055b2ac30.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 165 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5323ac1f.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 164 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a517c94dd.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 91 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5b76d6f7.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 89 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a4ff1c2a8.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 89 KiB |
| `…business/2024-09-03-66d76dc87c010.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 82 KiB |
| `…business/2024-09-03-66d76dc87c010.png` (duplicate) | dhpadmin.dinehome.no | 15d 10h 26m 40s | 82 KiB |
| `…cuisine/2025-03-12-67d142ebc01b2.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 82 KiB |
| `…cuisine/2025-03-12-67d142ebc01b2.png` (duplicate) | dhpadmin.dinehome.no | 15d 10h 26m 40s | 82 KiB |
| `…business/2024-09-03-66d76dc879321.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 79 KiB |
| `…business/2024-09-03-66d76dc879321.png` (duplicate) | dhpadmin.dinehome.no | 15d 10h 26m 40s | 79 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a580ea639.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 78 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5575b9c4.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 77 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a4f79ad8c.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 63 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5093e4d1.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 62 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a52074c3d.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 58 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5a1f1346.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 51 KiB |
| `…product/2025-12-01-692d55fb6638b.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 41 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5ae7cd4d.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 39 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a53a91d69.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 37 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a576db781.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 37 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a099ecad5.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 36 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a529875b2.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 23 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a59409708.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 20 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a54d1eb9d.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 16 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a544b9821.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 13 KiB |
| `…react_restaurant_logos/2025-05-08-681c49c4b3740.png` | dhpadmin.dinehome.no | 15d 10h 26m 40s | 8 KiB |

**Recommendations:**
- Set `Cache-Control: public, max-age=31536000, immutable` for hashed/versioned static assets (images with date-hash filenames).
- Since these filenames already contain timestamps and hashes, they are safe to cache for 1 year.
- Use a CDN (e.g., Cloudflare, AWS CloudFront) in front of `dhpadmin.dinehome.no` for edge caching.

---

## 7. Forced Reflow Analysis

Forced reflows occur when JavaScript queries geometric properties (such as `offsetWidth`) after styles have been invalidated by a change to the DOM state. This results in poor performance.

| Source | Total Reflow Time |
|--------|-------------------|
| `…pages/_app-d3cffc68c5044e37.js:151:2198628` (dinehome.no) | 80 ms |
| [unattributed] | 24 ms |
| `…pages/_app-d3cffc68c5044e37.js:151:2198628` (dinehome.no) | 21 ms |
| `…pages/_app-d3cffc68c5044e37.js:1:78820` (dinehome.no) | 17 ms |

**Total forced reflow time: ~142 ms**

**Recommendations:**
- Batch DOM reads and writes to avoid interleaving layout-triggering reads with DOM mutations.
- Use `requestAnimationFrame` for DOM measurement operations.
- Review the bundled `_app` JavaScript for layout-triggering property accesses.

---

## 8. LCP Breakdown

### 8.1 LCP Subpart Durations

The LCP element is the **Hero background image**:

```html
<img alt="Hero background" sizes="50vw"
     srcset="/_next/image?url=%2Fstatic%2Fherosection.svg&w=384&q=75 384w, /_next/image…"
     src="https://dinehome.no/_next/image?url=%2Fstatic%2Fherosection.svg&w=750&q=75"
     decoding="async" data-nimg="fill"
     style="position: absolute; inset: 0px; box-sizing: border-box; padding: 0px;">
```

| LCP Subpart             | Duration  | Notes |
|-------------------------|-----------|-------|
| Time to First Byte      | 0 ms      | Excellent |
| Resource Load Delay     | 7,410 ms  | ❌ Critical — image discovery is delayed |
| Resource Load Duration  | 230 ms    | Acceptable |
| Element Render Delay    | 690 ms    | Needs improvement |
| **Total LCP**           | **~8,330 ms** | ❌ Far exceeds 2.5s target |

**Analysis:** The 7,410ms resource load delay is the dominant factor. The hero image is not being discovered early enough by the browser, likely due to client-side rendering or late injection of the image element.

### 8.2 LCP Request Discovery

| Optimization                              | Status          |
|-------------------------------------------|-----------------|
| Lazy load NOT applied                     | ✅ Correct       |
| `fetchpriority="high"` applied            | ❌ Missing       |
| Request discoverable in initial document  | ✅ Present       |

**Recommendations:**
- Add `fetchpriority="high"` to the hero image element.
- Add a `<link rel="preload">` tag in `<head>` for the hero image to eliminate the 7.4s resource load delay.
- Consider inlining the hero SVG or using a CSS background image with a preload hint.
- Ensure the hero image is NOT lazy-loaded (currently correct).

---

## 9. Network Dependency Tree

### 9.1 Critical Request Chains

**Maximum critical path latency: 5,176 ms**

**⚠️ Warning:** More than 4 preconnect connections were found. These should be used sparingly and only to the most important origins.

| Request Chain | Latency | Size |
|---------------|---------|------|
| **Initial Navigation** | | |
| `https://dinehome.no` | 5,125 ms | 16.88 KiB |
| ↳ `…dinehome-v2/installations` (firebaseinstallations.googleapis.com) | 1,080 ms | 0.95 KiB |
| ↳ `/g/collect?v=…` (www.google-analytics.com) | 1,078 ms | 0.78 KiB |
| ↳ `/g/collect?v=…` (www.google-analytics.com) | 5,089 ms | 0.00 KiB |
| ↳ `/g/collect?v=…` (www.google.com) | 5,090 ms | 0.00 KiB |
| ↳ `/l/font?kit=iJWZBXyIf…&v=v31` (fonts.gstatic.com) | 5,175 ms | 76.66 KiB |
| &nbsp;&nbsp;↳ `…v31/iJWKBXyIf….woff2` (fonts.gstatic.com) | 5,176 ms | 35.29 KiB |
| ↳ `/l/font?kit=iJWZBXyIf…&v=v31` (fonts.gstatic.com) | 349 ms | 76.66 KiB |
| &nbsp;&nbsp;↳ `…v31/iJWKBXyIf….woff2` (fonts.gstatic.com) | 344 ms | 35.29 KiB |
| ↳ `…guest/request` (dhpadmin.dinehome.no) | 5,087 ms | 0.00 KiB |
| ↳ `…cart/list?guest_id=null` (dhpadmin.dinehome.no) | 4,830 ms | 0.50 KiB |
| ↳ `…v1/config` (dhpadmin.dinehome.no) | 5,059 ms | 5.79 KiB |
| ↳ `…v1/react-landing-page` (dhpadmin.dinehome.no) | 5,087 ms | 0.00 KiB |
| ↳ `…cuisine/random` (dhpadmin.dinehome.no) | 4,708 ms | 1.09 KiB |
| ↳ `…products/random-popular` (dhpadmin.dinehome.no) | 5,089 ms | 0.00 KiB |
| ↳ `…webConfig` (firebase.googleapis.com) | 613 ms | 0.69 KiB |
| ↳ `…v1/react-landing-page` (dhpadmin.dinehome.no) | 5,089 ms | 0.00 KiB |

### 9.2 Preconnected Origins

| Origin | Source |
|--------|--------|
| `https://fonts.googleapis.com/` | *(browser-initiated)* |
| `https://fonts.gstatic.com/` | *(browser-initiated)* |
| `https://fonts.gstatic.com/` | *(browser-initiated, duplicate)* |
| `https://fonts.googleapis.com/` | `head > link` — `<link rel="preconnect" href="https://fonts.googleapis.com" crossorigin="anonymous">` |
| `https://fonts.gstatic.com/` | `head > link` — `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous">` |
| `https://fonts.gstatic.com/` | `head > link` — `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">` |

### 9.3 Preconnect Candidates

No additional origins are good candidates for preconnecting.

**Recommendations:**
- Reduce preconnect hints to a maximum of 4 — remove duplicate preconnects for `fonts.gstatic.com`.
- Add `<link rel="preconnect">` for `dhpadmin.dinehome.no` since it serves many critical resources.
- Defer non-critical API calls (`/g/collect`, Firebase installations) to after initial render.

---

## 10. Legacy JavaScript

**Total wasted bytes: 22.0 KiB**

Legacy polyfills and transforms that are unnecessary for modern browsers:

| URL | Wasted Bytes |
|-----|-------------|
| **dinehome.no (1st party total)** | **22.0 KiB** |
| `…chunks/main-f725cdd634feee9a.js` (dinehome.no) | 12.3 KiB |
| `…pages/_app-d3cffc68c5044e37.js` (dinehome.no) | 9.7 KiB |

**Polyfills/transforms detected in `main-*.js`:**

| Transform/Polyfill | Location |
|--------------------|----------|
| `@babel/plugin-transform-classes` | `main-*.js:1:1254` |
| `@babel/plugin-transform-spread` | `main-*.js:1:5365` |
| `Array.prototype.flat` | `main-*.js:1:8759` |
| `Array.prototype.flatMap` | `main-*.js:1:8872` |
| `Object.fromEntries` | `main-*.js:1:9256` |
| `String.prototype.trimEnd` | `main-*.js:1:8501` |
| `String.prototype.trimStart` | `main-*.js:1:8416` |

**Polyfills/transforms detected in `_app-*.js`:**

| Transform/Polyfill | Location |
|--------------------|----------|
| `@babel/plugin-transform-classes` | `_app-*.js:151:1964920` |
| `@babel/plugin-transform-spread` | `_app-*.js:151:426658` |
| `Array.prototype.filter` | `_app-*.js:151:2336391` |
| `Object.assign` | `_app-*.js:151:2337758` |

**Recommendations:**
- Update the Next.js `browserslist` configuration to target only modern browsers.
- Set `browserslist` to `"defaults, not ie 11"` or similar modern targets.
- Review Babel configuration and remove unnecessary polyfill plugins.
- Consider using `@babel/preset-env` with `useBuiltIns: "usage"` for on-demand polyfilling.

---

## 11. Layout Shift Culprits

Layout shifts occur when elements move absent any user interaction.

| Element | Layout Shift Score |
|---------|-------------------|
| **Total** | **0.029** |
| `<div class="MuiContainer-root MuiContainer-maxWidthLg mui-style-159cdno">` — Contains text: "Always Warm Food Over 60°C Fresh Lower Fees More Left For The Restaurant Fr…" | 0.029 |

**Recommendations:**
- Reserve space for dynamically loaded content within the MUI Container element.
- Set explicit dimensions or `min-height` on the container that holds the promotional text.
- Ensure fonts are loaded with `font-display: swap` and reserve space based on fallback font metrics.

---

## 12. DOM Size Optimization

A large DOM increases the duration of style calculations and layout reflows.

| Statistic | Element | Value |
|-----------|---------|-------|
| **Total elements** | — | 616 |
| **Maximum DOM depth** | `div.MuiInputBase-root > button.MuiButtonBase-root > svg.MuiSvgIcon-root > path` — `<path d="M12 8c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4m8.94 3c-.46-4.17…">` | 17 |
| **Most children** | `div.MuiBox-root > div.slick-slider > div.slick-list > div.slick-track` — `<div class="slick-track" style="opacity: 1; transform: translate3d(-5352px, 0px, 0px); width: 10258px;">` | 46 |

**Recommendations:**
- The total DOM size of 616 elements is reasonable and does not require immediate action.
- Consider virtualizing the slick slider if the number of slides grows (currently 46 children in `slick-track`).

---

## 13. Third-Party Code Impact

Third-party code can significantly impact load performance. Reduce and defer loading of third-party code to prioritize page content.

| 3rd Party | Transfer Size | Main Thread Time |
|-----------|--------------|------------------|
| **Google Tag Manager** (tag-manager) | 282 KiB | 343 ms |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00` (www.googletagmanager.com) | 282 KiB | 343 ms |
| **Google Maps** (utility) | 373 KiB | 283 ms |
| `…9c/main.js` (maps.googleapis.com) | 167 KiB | 141 ms |
| `…9c/common.js` (maps.googleapis.com) | 75 KiB | 77 ms |
| `…9c/util.js` (maps.googleapis.com) | 71 KiB | 38 ms |
| `…9c/map.js` (maps.googleapis.com) | 52 KiB | 21 ms |
| `…api/js?libraries=…` (maps.googleapis.com) | 6 KiB | 5 ms |
| `…mapsjs/gen_204?csp_test=true` (maps.googleapis.com) | 1 KiB | 0 ms |
| **Other Google APIs/SDKs** (utility) | 96 KiB | 46 ms |
| `/gsi/client` (accounts.google.com) | 96 KiB | 46 ms |
| **Google Fonts** (cdn) | 225 KiB | 0 ms |
| `/l/font?kit=iJWZBXyIf…&v=v31` (fonts.gstatic.com) | 153 KiB | 0 ms |
| `…v31/iJWKBXyIf….woff2` (fonts.gstatic.com) | 71 KiB | 0 ms |
| `/css2?family=Signika+Negative:wght@400;600;700&display=swap` (fonts.googleapis.com) | 1 KiB | 0 ms |
| **Firebase** (utility) | 2 KiB | 0 ms |
| `…webConfig` (firebase.googleapis.com) | 1 KiB | 0 ms |
| `…dinehome-v2/installations` (firebaseinstallations.googleapis.com) | 1 KiB | 0 ms |
| **Google Analytics** (analytics) | 2 KiB | 0 ms |
| `/g/collect?v=…` (www.google-analytics.com) | 1 KiB | 0 ms |
| `/g/collect?v=…` (www.google-analytics.com) | 1 KiB | 0 ms |

**Total third-party impact: 980 KiB transfer / 672 ms main thread time**

**Recommendations:**
- **Google Maps**: Lazy-load the Google Maps API — only initialize it when the map section is scrolled into view using `IntersectionObserver`.
- **Google Tag Manager**: Load GTM asynchronously after the initial page render using `setTimeout` or `requestIdleCallback`.
- **Google Sign-In (GSI)**: Defer `/gsi/client` loading until the user interacts with a sign-in element.
- **Google Fonts**: Self-host the Signika Negative font files to eliminate the dependency chain through `fonts.googleapis.com` → `fonts.gstatic.com`.

---

## 14. JavaScript Execution Time

**Total JS execution time: 3.5s** — Needs reduction.

| URL | Total CPU Time | Script Evaluation | Script Parse |
|-----|---------------|-------------------|--------------|
| **dinehome.no (1st party total)** | **6,967 ms** | **2,152 ms** | **651 ms** |
| `https://dinehome.no` | 3,734 ms | 3 ms | 0 ms |
| `…pages/_app-d3cffc68c5044e37.js` (dinehome.no) | 1,572 ms | 842 ms | 577 ms |
| `…pages/index-73915a4a0340995a.js` (dinehome.no) | 944 ms | 812 ms | 1 ms |
| `…chunks/9160.a7b2c9ce8238c894.js` (dinehome.no) | 498 ms | 425 ms | 5 ms |
| `…chunks/framework-3dd0632da82b5311.js` (dinehome.no) | 127 ms | 35 ms | 40 ms |
| `…chunks/main-f725cdd634feee9a.js` (dinehome.no) | 92 ms | 35 ms | 28 ms |
| **Unattributable** | **479 ms** | **19 ms** | **0 ms** |
| **Google Maps** (utility) | **466 ms** | **157 ms** | **123 ms** |
| `…9c/util.js` (maps.googleapis.com) | 220 ms | 15 ms | 26 ms |
| `…9c/main.js` (maps.googleapis.com) | 168 ms | 94 ms | 68 ms |
| `…9c/common.js` (maps.googleapis.com) | 78 ms | 48 ms | 29 ms |
| **Google Tag Manager** (tag-manager) | **347 ms** | **237 ms** | **107 ms** |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00` (www.googletagmanager.com) | 347 ms | 237 ms | 107 ms |
| **Other Google APIs/SDKs** (utility) | **83 ms** | **26 ms** | **57 ms** |
| `/gsi/client` (accounts.google.com) | 83 ms | 26 ms | 57 ms |

**Recommendations:**
- **Code-split** the `_app` bundle (738 KiB, 1,572ms CPU) — extract non-critical components using dynamic imports (`next/dynamic`).
- **Lazy-load** the index page components that are below the fold.
- **Defer** Google Maps, GTM, and GSI loading to after the initial render.
- Use **Web Workers** for heavy computations if applicable.

---

## 15. Main-Thread Work Breakdown

**Total main-thread work: 8.4s** — Target is under 4s.

| Category | Time Spent |
|----------|-----------|
| Script Evaluation | 2,606 ms |
| Style & Layout | 2,147 ms |
| Other | 1,777 ms |
| Script Parsing & Compilation | 967 ms |
| Rendering | 536 ms |
| Garbage Collection | 346 ms |
| Parse HTML & CSS | 15 ms |
| **Total** | **~8,394 ms** |

**Recommendations:**
- Reduce Script Evaluation time by code-splitting and lazy-loading non-critical JavaScript.
- Reduce Style & Layout time by simplifying CSS selectors, reducing DOM complexity, and avoiding forced synchronous layouts.
- Minimize Garbage Collection by reducing object allocations in hot code paths.

---

## 16. Unused JavaScript

**Total potential savings: 1,405 KiB**

| URL | Transfer Size | Estimated Savings |
|-----|--------------|-------------------|
| **dinehome.no (1st party total)** | **1,512.1 KiB** | **891.2 KiB** |
| `…pages/_app-d3cffc68c5044e37.js` (dinehome.no) | 738.2 KiB | 440.9 KiB |
| `…pages/_app-d3cffc68c5044e37.js` (dinehome.no, duplicate) | 738.2 KiB | 430.1 KiB |
| `…chunks/main-f725cdd634feee9a.js` (dinehome.no) | 35.6 KiB | 20.2 KiB |
| **Google Maps** (utility) | **359.2 KiB** | **234.1 KiB** |
| `…9c/main.js` (maps.googleapis.com) | 82.7 KiB | 54.0 KiB |
| `…9c/main.js` (maps.googleapis.com, duplicate) | 82.7 KiB | 53.9 KiB |
| `…9c/common.js` (maps.googleapis.com) | 36.8 KiB | 27.3 KiB |
| `…9c/common.js` (maps.googleapis.com, duplicate) | 36.8 KiB | 27.0 KiB |
| `…9c/util.js` (maps.googleapis.com) | 69.6 KiB | 26.3 KiB |
| `…9c/map.js` (maps.googleapis.com) | 25.3 KiB | 22.8 KiB |
| `…9c/map.js` (maps.googleapis.com, duplicate) | 25.3 KiB | 22.8 KiB |
| **Other Google APIs/SDKs** (utility) | **190.2 KiB** | **159.3 KiB** |
| `/gsi/client` (accounts.google.com) | 95.1 KiB | 79.9 KiB |
| `/gsi/client` (accounts.google.com, duplicate) | 95.1 KiB | 79.3 KiB |
| **Google Tag Manager** (tag-manager) | **280.5 KiB** | **120.3 KiB** |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00` (www.googletagmanager.com) | 140.3 KiB | 60.2 KiB |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00` (www.googletagmanager.com, duplicate) | 140.3 KiB | 60.1 KiB |

**Recommendations:**
- Use **Webpack Bundle Analyzer** to detect unused JavaScript code.
- Use **`React.lazy()`** or **`next/dynamic`** for code-splitting React components.
- If using server-side rendering, use a library such as **loadable-components** for code-splitting.
- Consider **tree-shaking** improvements by ensuring all imports are ES module-based.
- Audit third-party scripts and defer or remove unused ones.

---

## 17. Image Elements Without Explicit Dimensions

Image elements without explicit `width` and `height` cause layout shifts and hurt CLS.

| Element | Source URL |
|---------|-----------|
| `<img src="…" alt="logo">` | `…business/2024-09-03-66d76dc87c010.png` (dhpadmin.dinehome.no) |
| `<img src="…" alt="logo">` | `…business/2024-09-03-66d76dc879321.png` (dhpadmin.dinehome.no) |
| `<img width="20px" src="/_next/static/media/us.b358a5c6.svg">` (missing height) | `…media/us.b358a5c6.svg` (dinehome.no) |

**Recommendations:**
- Add explicit `width` and `height` attributes to all `<img>` elements.
- Use the `next/image` component which automatically handles sizing.
- For the flag icon (`us.b358a5c6.svg`), add both `width="20"` and `height="20"` (or the appropriate aspect ratio).

---

## 18. Unused CSS

**Total potential savings: 12 KiB**

| CSS Rule | Transfer Size | Estimated Savings |
|----------|--------------|-------------------|
| `.mui-style-1jnwjiq { top: 0px; animation: 0.4s ease 0s 1 normal none running fadeInDown; … }` … | 16.9 KiB | 11.5 KiB |

**Recommendations:**
- Set up **PurgeCSS** in the Next.js configuration to remove unused rules from stylesheets.
- Audit MUI theme configuration and remove unused component styles.
- Consider using CSS-in-JS with tree-shaking support for MUI components.

---

## 19. Network Payload Analysis

Large network payloads cost users real money and correlate with long load times.

**Top 10 largest resources:**

| # | URL | Transfer Size |
|---|-----|--------------|
| 1 | `…cuisine/2025-03-11-67d0a765bdf7f.png` (dhpadmin.dinehome.no) | 1,634.9 KiB |
| 2 | `…media/footerBG.da97acc1.png` (dinehome.no) | 882.9 KiB |
| 3 | `…media/footerBG.da97acc1.png` (dinehome.no, duplicate) | 882.9 KiB |
| 4 | `/static/workerWoman.svg` (dinehome.no) | 880.1 KiB |
| 5 | `/static/tabMen.svg` (dinehome.no) | 866.3 KiB |
| 6 | `/static/workerMen.svg` (dinehome.no) | 819.4 KiB |
| 7 | `…pages/_app-d3cffc68c5044e37.js` (dinehome.no) | 738.7 KiB |
| 8 | `…pages/_app-d3cffc68c5044e37.js` (dinehome.no, duplicate) | 738.7 KiB |
| 9 | `…product/2025-10-08-68e64d89c75c2.png` (dinehome.no) | 720.7 KiB |
| 10 | `…product/2025-10-08-68e652cb4e881.png` (dinehome.no) | 713.6 KiB |

**Total 1st party payload: 8,878.1 KiB**

**Recommendations:**
- **footerBG.da97acc1.png** (882.9 KiB): Convert to WebP/AVIF, compress, and ensure it is not loaded twice (appears as duplicate).
- **SVG files** (workerWoman.svg: 880 KiB, tabMen.svg: 866 KiB, workerMen.svg: 819 KiB): These are unusually large SVGs — optimize with SVGO, or consider converting to compressed raster formats for the sizes they are displayed at.
- **`_app-*.js`** (738.7 KiB): Code-split this bundle as described in Section 16.
- **Cuisine/product images**: Compress and serve in modern formats via the `next/image` pipeline.

---

## 20. Recommendations Summary

### Priority 1 — Critical (Immediate Impact on LCP and Performance Score)

| # | Action | Expected Impact | Effort |
|---|--------|-----------------|--------|
| 1 | Add `fetchpriority="high"` and `<link rel="preload">` for the hero image | Reduce LCP resource load delay from 7.4s to < 1s | Low |
| 2 | Convert all images to WebP/AVIF format | Reduce image payload by 25–50% (~4.5 MB savings) | Medium |
| 3 | Replace `<img>` tags with `next/image` component | Automatic optimization, lazy loading, responsive sizing | Medium |
| 4 | Code-split `_app` bundle using `next/dynamic` | Reduce unused JS by ~440 KiB, lower TBT | Medium |
| 5 | Self-host Google Fonts (Signika Negative) | Eliminate font-loading chain, reduce critical path | Low |

### Priority 2 — High (Significant Performance Improvement)

| # | Action | Expected Impact | Effort |
|---|--------|-----------------|--------|
| 6 | Lazy-load Google Maps API | Save 373 KiB transfer, 283ms main thread | Low |
| 7 | Defer Google Tag Manager loading | Save 282 KiB transfer, 343ms main thread | Low |
| 8 | Defer Google Sign-In client | Save 96 KiB transfer, 46ms main thread | Low |
| 9 | Optimize SVG files (workerWoman, tabMen, workerMen) | Save ~2.5 MB of SVG payload | Low |
| 10 | Increase cache TTL to 1 year for versioned assets | Improve repeat visit performance | Low |

### Priority 3 — Medium (Incremental Improvements)

| # | Action | Expected Impact | Effort |
|---|--------|-----------------|--------|
| 11 | Add explicit `width`/`height` to all images | Reduce CLS on mobile from 0.294 to < 0.1 | Low |
| 12 | Remove duplicate preconnect hints | Clean up resource hints | Low |
| 13 | Add preconnect for `dhpadmin.dinehome.no` | Faster API and image loads | Low |
| 14 | Remove legacy JavaScript polyfills | Save 22 KiB | Low |
| 15 | Set up PurgeCSS for unused CSS removal | Save ~12 KiB | Low |
| 16 | Fix forced reflow issues in `_app` bundle | Reduce reflow time by ~142ms | Medium |
| 17 | Deduplicate footerBG.png loading | Save 882.9 KiB | Low |
| 18 | Add alt text to restaurant logo images | Improve accessibility and SEO | Low |

### Expected Results After Optimization

| Metric | Current (Desktop) | Current (Mobile) | Expected (Desktop) | Expected (Mobile) |
|--------|-------------------|------------------|--------------------|--------------------|
| Performance Score | 36% | 32% | 85–95% | 75–90% |
| First Contentful Paint | 0.9s | 4.4s | 0.6s | 1.5s |
| Largest Contentful Paint | 9.1s | 34.1s | 1.5s | 2.5s |
| Total Blocking Time | 1,180ms | 410ms | 200ms | 150ms |
| Cumulative Layout Shift | 0.029 | 0.294 | 0.02 | 0.05 |
| Speed Index | 7.1s | 18.8s | 2.0s | 3.5s |

---

*This report was generated based on Lighthouse/PageSpeed Insights analysis of dinehome.no. All recommendations should be validated in a staging environment before production deployment.*
