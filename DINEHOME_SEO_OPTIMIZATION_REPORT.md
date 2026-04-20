# Dinehome — SEO & Performance Optimization Report

**Website:** [dinehome.no](https://dinehome.no)
**Audit Date:** April 20, 2026
**Platforms Audited:** Desktop · Mobile (Responsive)

---

## 1. Performance Score Summary

| Metric | Desktop | Mobile |
|---|---|---|
| **Overall Performance Score** | 36% | 32% |
| **First Contentful Paint (FCP)** | 0.9 s | 4.4 s |
| **Largest Contentful Paint (LCP)** | 9.1 s | 34.1 s |
| **Total Blocking Time (TBT)** | 1,180 ms | 410 ms |
| **Cumulative Layout Shift (CLS)** | 0.029 | 0.294 |
| **Speed Index** | 7.1 s | 18.8 s |
| **Render-Blocking Requests** | 40 ms | 150 ms |
| **Image Payload** | 9,033 KiB | 8,152 KiB |

---

## 2. Image Delivery — Improve Image Delivery (9,033 KiB)

The following images are served without modern compression or appropriate sizing, contributing to the large image payload.

### 2.1 Affected Image Elements

```html
<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a76…"
     alt="Sushi" style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/product/2025-10-08-68e64d8…"
     alt="Taj Indisk Restaurant" style="width: 100%; height: 100%; object-fit: cover;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/product/2025-10-08-68e652c…"
     alt="Taj Indisk Restaurant" style="width: 100%; height: 100%; object-fit: cover;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a65…"
     alt="Italian" style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a65…"
     alt="Italian" style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d1403…"
     alt="Pasta" style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d143e…"
     alt="Afrikansk" style="width: 100%; height: 100%; object-fit: contain;">

<img class="MuiBox-root mui-style-vkzmdw"
     src="https://dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…">

<img src="https://dhpadmin.dinehome.no/storage/app/public/product/2026-02-15-6991afc…"
     alt="SMAK PIZZA OG GATEKJØKKEN" style="width: 100%; height: 100%; object-fit: cover;">

<img class="MuiBox-root mui-style-vkzmdw"
     src="https://dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…">

<div class="MuiBox-root mui-style-rabwsm">
  Hamburger
  <img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d142e…"
       alt="Hamburger" style="width: 100%; height: 100%; object-fit: contain;">
</div>

<!-- logo (appears twice — duplicate request) -->
<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…"
     alt="logo">
<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…"
     alt="logo">

<!-- Restaurant logo inside slick slider -->
<img class="MuiBox-root mui-style-vkzmdw"
     src="https://dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…">
```

### 2.2 Recommendations

- Convert all images to **WebP** or **AVIF** format to reduce transfer sizes by 30–80%.
- Use the **Next.js `<Image>`** component, which automatically handles format conversion, responsive `srcset` generation, and lazy loading.
- Remove **duplicate image requests** (e.g., the two identical logo requests).
- Add explicit `width` and `height` attributes to all `<img>` tags to prevent layout shifts (see Section 9).

---

## 3. Cache Lifetime — Use Efficient Cache Lifetimes (934 KiB)

All first-party images served from `dhpadmin.dinehome.no` have a Cache TTL of **15 days 10 hours 26 minutes 40 seconds (~15.4 days)**. This is below the recommended minimum of **1 year** for static, fingerprinted assets.

### 3.1 Asset Cache Inventory

| Asset Path | Cache TTL | Transfer Size |
|---|---|---|
| `…cuisine/2025-03-11-67d0a765bdf7f.png` | 15d 10h 26m 40s | 1,635 KiB |
| `…product/2025-10-08-68e64d89c75c2.png` | 15d 10h 26m 40s | 721 KiB |
| `…product/2025-10-08-68e652cb4e881.png` | 15d 10h 26m 40s | 714 KiB |
| `…cuisine/2025-03-12-67d144036b262.png` | 15d 10h 26m 40s | 651 KiB |
| `…cuisine/2025-03-11-67d0a651e8eb0.png` | 15d 10h 26m 40s | 633 KiB |
| `…cuisine/2025-03-11-67d0a651e8eb0.png` *(duplicate)* | 15d 10h 26m 40s | 633 KiB |
| `…cuisine/2025-03-12-67d140b9cf44c.png` | 15d 10h 26m 40s | 575 KiB |
| `…cuisine/2025-03-12-67d1403fb00fa.png` | 15d 10h 26m 40s | 539 KiB |
| `…cuisine/2025-03-12-67d13dc0bf97c.png` | 15d 10h 26m 40s | 522 KiB |
| `…cuisine/2025-03-12-67d143e14aa97.png` | 15d 10h 26m 40s | 357 KiB |
| `…react_restaurant_logos/2025-05-08-681c49df16972.png` | 15d 10h 26m 40s | 308 KiB |
| `…react_delivery_section_image/2025-03-08-67cc229774d9c.png` | 15d 10h 26m 40s | 303 KiB |
| `…product/2026-02-15-6991afcf0f1ff.png` | 15d 10h 26m 40s | 179 KiB |
| `…react_restaurant_section_image/2024-10-29-6721055b2ac30.png` | 15d 10h 26m 40s | 165 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5323ac1f.png` | 15d 10h 26m 40s | 164 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a517c94dd.png` | 15d 10h 26m 40s | 91 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5b76d6f7.png` | 15d 10h 26m 40s | 89 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a4ff1c2a8.png` | 15d 10h 26m 40s | 89 KiB |
| `…business/2024-09-03-66d76dc87c010.png` | 15d 10h 26m 40s | 82 KiB |
| `…business/2024-09-03-66d76dc87c010.png` *(duplicate)* | 15d 10h 26m 40s | 82 KiB |
| `…cuisine/2025-03-12-67d142ebc01b2.png` | 15d 10h 26m 40s | 82 KiB |
| `…cuisine/2025-03-12-67d142ebc01b2.png` *(duplicate)* | 15d 10h 26m 40s | 82 KiB |
| `…business/2024-09-03-66d76dc879321.png` | 15d 10h 26m 40s | 79 KiB |
| `…business/2024-09-03-66d76dc879321.png` *(duplicate)* | 15d 10h 26m 40s | 79 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a580ea639.png` | 15d 10h 26m 40s | 78 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5575b9c4.png` | 15d 10h 26m 40s | 77 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a4f79ad8c.png` | 15d 10h 26m 40s | 63 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5093e4d1.png` | 15d 10h 26m 40s | 62 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a52074c3d.png` | 15d 10h 26m 40s | 58 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5a1f1346.png` | 15d 10h 26m 40s | 51 KiB |
| `…product/2025-12-01-692d55fb6638b.png` | 15d 10h 26m 40s | 41 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5ae7cd4d.png` | 15d 10h 26m 40s | 39 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a53a91d69.png` | 15d 10h 26m 40s | 37 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a576db781.png` | 15d 10h 26m 40s | 37 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a099ecad5.png` | 15d 10h 26m 40s | 36 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a529875b2.png` | 15d 10h 26m 40s | 23 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a59409708.png` | 15d 10h 26m 40s | 20 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a54d1eb9d.png` | 15d 10h 26m 40s | 16 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a544b9821.png` | 15d 10h 26m 40s | 13 KiB |
| `…react_restaurant_logos/2025-05-08-681c49c4b3740.png` | 15d 10h 26m 40s | 8 KiB |

### 3.2 Recommendation

Set `Cache-Control: public, max-age=31536000, immutable` (1 year) on all statically fingerprinted assets served from `dhpadmin.dinehome.no`. Because filenames contain content hashes, cached files will be automatically invalidated when assets change.

---

## 4. Forced Reflow

A **forced reflow** occurs when JavaScript reads geometric properties (such as `offsetWidth`) after DOM styles have been invalidated by a change, forcing the browser to recalculate layout synchronously. This causes poor performance.

> **Reference:** [Learn more about forced reflows and mitigations](https://developer.chrome.com/docs/devtools/performance/forced-reflow/)

### 4.1 Sources

| Source | Total Reflow Time |
|---|---|
| `…pages/_app-d3cffc68c5044e37.js:151:2198628` (dinehome.no) | 80 ms |
| [unattributed] | 24 ms |
| `…pages/_app-d3cffc68c5044e37.js:151:2198628` (dinehome.no) | 21 ms |
| `…pages/_app-d3cffc68c5044e37.js:1:78820` (dinehome.no) | 17 ms |

### 4.2 Recommendations

- Batch DOM reads before DOM writes; never interleave them.
- Use `requestAnimationFrame` to defer layout-dependent reads.
- Investigate the slick-slider and MUI component logic in `_app-d3cffc68c5044e37.js` for read-after-write patterns.

---

## 5. LCP Breakdown

The **Largest Contentful Paint** element is the **Hero Background** image:

```html
<img alt="Hero background"
     sizes="50vw"
     srcset="/_next/image?url=%2Fstatic%2Fherosection.svg&w=384&q=75 384w,
             /_next/image?url=%2Fstatic%2Fherosection.svg&w=750&q=75 750w, …"
     src="https://dinehome.no/_next/image?url=%2Fstatic%2Fherosection.svg&w=750&q=75"
     decoding="async"
     data-nimg="fill"
     style="position: absolute; inset: 0px; box-sizing: border-box; padding: 0px;">
```

### 5.1 LCP Subpart Durations

| Subpart | Duration |
|---|---|
| Time to First Byte (TTFB) | 0 ms |
| **Resource Load Delay** | **7,410 ms** ← primary bottleneck |
| Resource Load Duration | 230 ms |
| Element Render Delay | 690 ms |

### 5.2 Recommendations

- The **7,410 ms resource load delay** is the dominant cost. The image request is not initiated until after significant JavaScript execution completes.
- Add `fetchpriority="high"` to the hero `<img>` element (see Section 6).
- Ensure the LCP image is **preloaded** using a `<link rel="preload">` tag in the document `<head>`.

---

## 6. LCP Request Recovery

The LCP image (`herosection.svg` served via `/_next/image`) has the following audit status:

| Check | Status |
|---|---|
| Lazy load applied | Not applied ✅ (correct — lazy load should NOT be used on LCP) |
| `fetchpriority=high` applied | **Missing** — should be added |
| Request discoverable in initial document | Discoverable ✅ |

### 6.1 Required Fix

Add `fetchpriority="high"` to the hero image element:

```html
<img alt="Hero background"
     fetchpriority="high"
     sizes="50vw"
     srcset="/_next/image?url=%2Fstatic%2Fherosection.svg&w=384&q=75 384w, …"
     src="https://dinehome.no/_next/image?url=%2Fstatic%2Fherosection.svg&w=750&q=75"
     decoding="async"
     data-nimg="fill"
     style="position: absolute; inset: 0px; box-sizing: border-box; padding: 0px;">
```

In Next.js, use the `priority` prop on the hero `<Image>` component, which sets both `fetchpriority="high"` and the corresponding `<link rel="preload">`:

```jsx
<Image
  src="/static/herosection.svg"
  alt="Hero background"
  fill
  priority
  sizes="50vw"
/>
```

---

## 7. Network Dependency Tree

### 7.1 Summary

| Metric | Value |
|---|---|
| **Maximum critical path latency** | 5,176 ms |
| **Warning** | More than 4 `<link rel="preconnect">` connections found — should be used sparingly |

### 7.2 Critical Path Requests

| Request | Latency | Transfer Size |
|---|---|---|
| `https://dinehome.no` (Initial navigation) | — | 16.88 KiB |
| `…dinehome-v2/installations` (firebaseinstallations.googleapis.com) | 1,080 ms | 0.95 KiB |
| `/g/collect?v=…` (www.google-analytics.com) | 1,078 ms | 0.78 KiB |
| `/g/collect?v=…` (www.google-analytics.com) | 5,089 ms | 0.00 KiB |
| `/g/collect?v=…` (www.google.com) | 5,090 ms | 0.00 KiB |
| `/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31` (fonts.gstatic.com) | 5,175 ms | 76.66 KiB |
| `…v31/iJWKBXyIf….woff2` (fonts.gstatic.com) | **5,176 ms** | 35.29 KiB |
| `/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31` (fonts.gstatic.com) | 349 ms | 76.66 KiB |
| `…v31/iJWKBXyIf….woff2` (fonts.gstatic.com) | 344 ms | 35.29 KiB |
| `…guest/request` (dhpadmin.dinehome.no) | 5,087 ms | 0.00 KiB |
| `…cart/list?guest_id=null` (dhpadmin.dinehome.no) | 4,830 ms | 0.50 KiB |
| `…v1/config` (dhpadmin.dinehome.no) | 5,059 ms | 5.79 KiB |
| `…v1/react-landing-page` (dhpadmin.dinehome.no) | 5,087 ms | 0.00 KiB |
| `…cuisine/random` (dhpadmin.dinehome.no) | 4,708 ms | 1.09 KiB |
| `…products/random-popular` (dhpadmin.dinehome.no) | 5,089 ms | 0.00 KiB |
| `…1:992…:web:0aa31f6…/webConfig` (firebase.googleapis.com) | 613 ms | 0.69 KiB |
| `…v1/react-landing-page` (dhpadmin.dinehome.no) | 5,089 ms | 0.00 KiB |

### 7.3 Preconnected Origins

| Origin | Source |
|---|---|
| `https://fonts.googleapis.com/` | *(implicit — detected by browser)* |
| `https://fonts.gstatic.com/` | *(implicit — detected by browser)* |
| `https://fonts.googleapis.com/` | `head > link` — `<link rel="preconnect" href="https://fonts.googleapis.com" crossorigin="anonymous">` |
| `https://fonts.gstatic.com/` | `head > link` — `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous">` |
| `https://fonts.gstatic.com/` | `head > link` — `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">` |

> **Warning:** `fonts.gstatic.com` appears three times across preconnect hints (two from `<link>` tags with differing `crossorigin` values, plus one implicit). Consolidate to a single preconnect hint per origin.

### 7.4 Preconnect Candidates

No additional origins are identified as good candidates for preconnecting.

### 7.5 Recommendations

- Reduce `<link rel="preconnect">` entries to a maximum of 4 unique origins.
- Remove the duplicate `fonts.gstatic.com` preconnect with mismatched `crossorigin` attribute.
- Investigate why several `dhpadmin.dinehome.no` API calls return 0.00 KiB — these may be failed or empty responses contributing to delay.
- Self-host critical fonts (Signika Negative) to eliminate the `fonts.googleapis.com` → `fonts.gstatic.com` two-hop chain.

---

## 8. Legacy JavaScript (22 KiB)

Polyfills and transforms that target legacy browsers are being shipped to all users, including modern browsers that do not require them.

> **Reference:** [Learn why most sites can deploy ES6+ without transpiling](https://web.dev/publish-modern-javascript/)

### 8.1 Affected Bundles

#### `…chunks/main-f725cdd634feee9a.js` — 12.3 KiB wasted

| Location | Transform / Polyfill |
|---|---|
| `main-f725cdd634feee9a.js:1:1254` | `@babel/plugin-transform-classes` |
| `main-f725cdd634feee9a.js:1:5365` | `@babel/plugin-transform-spread` |
| `main-f725cdd634feee9a.js:1:8759` | `Array.prototype.flat` |
| `main-f725cdd634feee9a.js:1:8872` | `Array.prototype.flatMap` |
| `main-f725cdd634feee9a.js:1:9256` | `Object.fromEntries` |
| `main-f725cdd634feee9a.js:1:8501` | `String.prototype.trimEnd` |
| `main-f725cdd634feee9a.js:1:8416` | `String.prototype.trimStart` |

#### `…pages/_app-d3cffc68c5044e37.js` — 9.7 KiB wasted

| Location | Transform / Polyfill |
|---|---|
| `_app-d3cffc68c5044e37.js:151:1964920` | `@babel/plugin-transform-classes` |
| `_app-d3cffc68c5044e37.js:151:426658` | `@babel/plugin-transform-spread` |
| `_app-d3cffc68c5044e37.js:151:2336391` | `Array.prototype.filter` |
| `_app-d3cffc68c5044e37.js:151:2337758` | `Object.assign` |

### 8.2 Recommendations

- Set `browserslist` targets to Baseline-supported modern browsers only (e.g., last 2 versions of Chrome, Firefox, Safari, Edge).
- Remove legacy Babel transforms for features that are natively supported in all targeted browsers (`Array.flat`, `Array.flatMap`, `Object.fromEntries`, `String.trimStart/trimEnd`, `Object.assign`).
- Use Next.js's built-in `@next/bundle-analyzer` or the **Webpack Bundle Analyzer** to identify and remove further unnecessary polyfills.

---

## 9. Layout Shift Culprits (CLS)

Layout shifts occur when elements move without user interaction, often caused by elements being added, removed, or fonts/images loading and changing dimensions.

### 9.1 CLS Breakdown

| Element | Layout Shift Score |
|---|---|
| **Total CLS** | **0.029** (Desktop) |
| `<div class="MuiContainer-root MuiContainer-maxWidthLg mui-style-159cdno">` *(text: "Always Warm Food Over 60°C Fresh Lower Fees…")* | 0.029 |

### 9.2 Recommendations

- Reserve space for dynamic content containers (e.g., text sections that render after API calls).
- Ensure font loading does not cause text reflow by using `font-display: optional` or `font-display: swap` with fallback metrics that closely match the web font.

---

## 10. DOM Size Optimization

A large DOM increases style calculation duration and layout reflow times, impacting responsiveness and memory usage.

### 10.1 Current DOM Statistics

| Statistic | Element | Value |
|---|---|---|
| **Total Elements** | — | 616 |
| **Maximum DOM Depth** | `div.MuiInputBase-root > button.MuiButtonBase-root > svg.MuiSvgIcon-root > path` | 17 levels |
| **Most Children** | `div.slick-track` (inside `div.slick-slider > div.slick-list`) | **46 children** |

```html
<div class="slick-track"
     style="opacity: 1; transform: translate3d(-5352px, 0px, 0px); width: 10258px;">
```

### 10.2 Recommendations

- Implement **virtualized rendering** for the slick slider (render only visible slides, unmount off-screen ones).
- Replace `slick-carousel` with a lighter alternative such as [Embla Carousel](https://www.embla-carousel.com/) or [Swiper](https://swiperjs.com/) with lazy slide loading.
- Avoid deeply nested MUI component trees where flatter alternatives exist.

---

## 11. Third-Party Code Impact

Third-party scripts contribute significantly to main-thread time and total transfer size.

### 11.1 Third-Party Summary

| Third Party | Transfer Size | Main Thread Time |
|---|---|---|
| **Google Tag Manager** | 282 KiB | 343 ms |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00` (www.googletagmanager.com) | 282 KiB | 343 ms |
| **Google Maps** | 373 KiB | 283 ms |
| `…9c/main.js` (maps.googleapis.com) | 167 KiB | 141 ms |
| `…9c/common.js` (maps.googleapis.com) | 75 KiB | 77 ms |
| `…9c/util.js` (maps.googleapis.com) | 71 KiB | 38 ms |
| `…9c/map.js` (maps.googleapis.com) | 52 KiB | 21 ms |
| `…api/js?libraries=…` (maps.googleapis.com) | 6 KiB | 5 ms |
| `…mapsjs/gen_204?csp_test=true` (maps.googleapis.com) | 1 KiB | 0 ms |
| **Other Google APIs/SDKs** | 96 KiB | 46 ms |
| `/gsi/client` (accounts.google.com) | 96 KiB | 46 ms |
| **Google Fonts** | 225 KiB | 0 ms |
| `/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31` (fonts.gstatic.com) | 153 KiB | 0 ms |
| `…v31/iJWKBXyIf….woff2` (fonts.gstatic.com) | 71 KiB | 0 ms |
| `/css2?family=Signika+Negative:wght@400;600;700&display=swap` (fonts.googleapis.com) | 1 KiB | 0 ms |
| **Firebase** | 2 KiB | 0 ms |
| `…1:992…:web:0aa31f6…/webConfig` (firebase.googleapis.com) | 1 KiB | 0 ms |
| `…dinehome-v2/installations` (firebaseinstallations.googleapis.com) | 1 KiB | 0 ms |
| **Google Analytics** | 2 KiB | 0 ms |
| `/g/collect?v=…` (www.google-analytics.com) | 1 KiB | 0 ms |
| `/g/collect?v=…` (www.google-analytics.com) | 1 KiB | 0 ms |

### 11.2 Recommendations

- **Google Maps:** Load the Maps API only when the map section enters the viewport using `IntersectionObserver`. Use a static map image placeholder until the user interacts.
- **Google Tag Manager:** Defer GTM loading until after the page is interactive (`window.onload` or after LCP).
- **Google Sign-In (`/gsi/client`):** Load this script lazily, only when the user initiates a login flow.
- **Google Fonts:** Self-host the Signika Negative font to eliminate the external DNS lookup and request chain.

---

## 12. JavaScript Execution Time (3.5 s)

Excessive time parsing, compiling, and executing JavaScript directly increases Total Blocking Time and degrades interactivity.

### 12.1 CPU Time Breakdown by Bundle

| URL | Total CPU Time | Script Evaluation | Script Parse |
|---|---|---|---|
| **First-party total** | **6,967 ms** | 2,152 ms | 651 ms |
| `https://dinehome.no` | 3,734 ms | 3 ms | 0 ms |
| `…pages/_app-d3cffc68c5044e37.js` | 1,572 ms | 842 ms | 577 ms |
| `…pages/index-73915a4a0340995a.js` | 944 ms | 812 ms | 1 ms |
| `…chunks/9160.a7b2c9ce8238c894.js` | 498 ms | 425 ms | 5 ms |
| `…chunks/framework-3dd0632da82b5311.js` | 127 ms | 35 ms | 40 ms |
| `…chunks/main-f725cdd634feee9a.js` | 92 ms | 35 ms | 28 ms |
| Unattributable | 479 ms | 19 ms | 0 ms |
| **Google Maps** | 466 ms | 157 ms | 123 ms |
| `…9c/util.js` (maps.googleapis.com) | 220 ms | 15 ms | 26 ms |
| `…9c/main.js` (maps.googleapis.com) | 168 ms | 94 ms | 68 ms |
| `…9c/common.js` (maps.googleapis.com) | 78 ms | 48 ms | 29 ms |
| **Google Tag Manager** | 347 ms | 237 ms | 107 ms |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00` | 347 ms | 237 ms | 107 ms |
| **Other Google APIs/SDKs** | 83 ms | 26 ms | 57 ms |
| `/gsi/client` (accounts.google.com) | 83 ms | 26 ms | 57 ms |

### 12.2 Recommendations

- **Code-split `_app-d3cffc68c5044e37.js`** (1,572 ms CPU time, 577 ms parse time). This is the most impactful single target.
- Use `React.lazy()` and `Suspense` to defer loading of below-the-fold components.
- Implement **dynamic imports** for heavy page sections (maps, restaurant sliders, etc.).
- Defer or eliminate the 3,734 ms attributed to `https://dinehome.no` — this is likely long-running synchronous code in `_document.js` or `_app.js`.

---

## 13. Main-Thread Work (8.4 s)

### 13.1 Category Breakdown

| Category | Time Spent |
|---|---|
| **Script Evaluation** | 2,606 ms |
| **Style & Layout** | 2,147 ms |
| **Other** | 1,777 ms |
| **Script Parsing & Compilation** | 967 ms |
| **Rendering** | 536 ms |
| **Garbage Collection** | 346 ms |
| **Parse HTML & CSS** | 15 ms |
| **Total** | **8,394 ms** |

### 13.2 Recommendations

- Reduce Script Evaluation (2,606 ms) via code splitting, lazy loading, and removing legacy polyfills (see Sections 8 and 12).
- Reduce Style & Layout (2,147 ms) by:
  - Avoiding forced reflows (see Section 4).
  - Reducing DOM size (see Section 10).
  - Scoping CSS rules to avoid expensive global selectors.
- Reduce Garbage Collection (346 ms) by minimizing short-lived object creation in render loops and event handlers.

---

## 14. Unused JavaScript (1,405 KiB)

Loading unused JavaScript wastes bandwidth and increases parse/compile time. Deferred loading or code splitting can eliminate this cost.

> **Tooling:** Use [Webpack Bundle Analyzer](https://www.npmjs.com/package/webpack-bundle-analyzer) to identify unused code.
> **Approach for CSR pages:** Use `React.lazy()` for component-level code splitting.
> **Approach for SSR pages:** Use [loadable-components](https://loadable-components.com/) for server-compatible code splitting.

### 14.1 Unused JavaScript by Bundle

| URL | Transfer Size | Estimated Savings |
|---|---|---|
| **First-party total** | **1,512.1 KiB** | **891.2 KiB** |
| `…pages/_app-d3cffc68c5044e37.js` | 738.2 KiB | 440.9 KiB |
| `…pages/_app-d3cffc68c5044e37.js` *(second evaluation)* | 738.2 KiB | 430.1 KiB |
| `…chunks/main-f725cdd634feee9a.js` | 35.6 KiB | 20.2 KiB |
| **Google Maps total** | 359.2 KiB | 234.1 KiB |
| `…9c/main.js` (maps.googleapis.com) | 82.7 KiB | 54.0 KiB |
| `…9c/main.js` *(second eval)* | 82.7 KiB | 53.9 KiB |
| `…9c/common.js` (maps.googleapis.com) | 36.8 KiB | 27.3 KiB |
| `…9c/common.js` *(second eval)* | 36.8 KiB | 27.0 KiB |
| `…9c/util.js` (maps.googleapis.com) | 69.6 KiB | 26.3 KiB |
| `…9c/map.js` (maps.googleapis.com) | 25.3 KiB | 22.8 KiB |
| `…9c/map.js` *(second eval)* | 25.3 KiB | 22.8 KiB |
| **Other Google APIs/SDKs total** | 190.2 KiB | 159.3 KiB |
| `/gsi/client` (accounts.google.com) | 95.1 KiB | 79.9 KiB |
| `/gsi/client` *(second eval)* | 95.1 KiB | 79.3 KiB |
| **Google Tag Manager total** | 280.5 KiB | 120.3 KiB |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00` | 140.3 KiB | 60.2 KiB |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00` *(second eval)* | 140.3 KiB | 60.1 KiB |

---

## 15. Unused CSS (12 KiB)

### 15.1 Affected Stylesheet

| URL | Transfer Size | Estimated Savings |
|---|---|---|
| Inline MUI styles (`.mui-style-1jnwjiq { top: 0px; animation: 0.4s ease … }`) | 16.9 KiB | 11.5 KiB |

### 15.2 Recommendations

- Configure **PurgeCSS** in the Next.js build to strip unused CSS rules.
- Review MUI's theme configuration to ensure only used component styles are included in the bundle (use MUI's `createTheme` with minimal component overrides).
- Use MUI's **`sx` prop** over global style overrides where possible to enable better tree-shaking.

---

## 16. Image Elements Without Explicit Width and Height (CLS Impact)

Omitting explicit `width` and `height` attributes on `<img>` elements causes the browser to be unable to reserve layout space before the image loads, causing layout shifts.

> **Fix:** Use the Next.js `<Image>` component, which always enforces proper image sizing.

### 16.1 Affected Elements

| Element | Image URL |
|---|---|
| `<img src="…business/2024-09-03-66d76d…" alt="logo">` | `…business/2024-09-03-66d76dc87c010.png` (dhpadmin.dinehome.no) |
| `<img src="…business/2024-09-03-66d76d…" alt="logo">` | `…business/2024-09-03-66d76dc879321.png` (dhpadmin.dinehome.no) |
| `<img width="20px" src="/_next/static/media/us.b358a5c6.svg">` | `…media/us.b358a5c6.svg` (dinehome.no) — uses `width="20px"` (invalid; must be unitless integer) |

### 16.2 Required Fix

```html
<!-- Before (causes CLS) -->
<img src="…" alt="logo">

<!-- After (reserves layout space) -->
<img src="…" alt="logo" width="200" height="60">
```

For the flag SVG, correct the invalid `width` attribute:

```html
<!-- Before (invalid unit) -->
<img width="20px" src="/_next/static/media/us.b358a5c6.svg">

<!-- After (valid unitless integer) -->
<img width="20" height="20" src="/_next/static/media/us.b358a5c6.svg">
```

---

## 17. Enormous Network Payloads

Large network payloads directly increase user data costs and load times.

### 17.1 Largest Resources

| URL | Transfer Size |
|---|---|
| **First-party total** | **8,878.1 KiB** |
| `…cuisine/2025-03-11-67d0a765bdf7f.png` (dhpadmin.dinehome.no) | 1,634.9 KiB |
| `…media/footerBG.da97acc1.png` (dinehome.no) | 882.9 KiB |
| `…media/footerBG.da97acc1.png` *(duplicate request)* | 882.9 KiB |
| `/static/workerWoman.svg` (dinehome.no) | 880.1 KiB |
| `/static/tabMen.svg` (dinehome.no) | 866.3 KiB |
| `/static/workerMen.svg` (dinehome.no) | 819.4 KiB |
| `…pages/_app-d3cffc68c5044e37.js` (dinehome.no) | 738.7 KiB |
| `…pages/_app-d3cffc68c5044e37.js` *(duplicate)* | 738.7 KiB |
| `…product/2025-10-08-68e64d89c75c2.png` (dhpadmin.dinehome.no) | 720.7 KiB |
| `…product/2025-10-08-68e652cb4e881.png` (dhpadmin.dinehome.no) | 713.6 KiB |

### 17.2 Recommendations

- **SVG files (`workerWoman.svg`, `tabMen.svg`, `workerMen.svg`):** Compress with [SVGO](https://github.com/svg/svgo). SVGs of 800–880 KiB are abnormally large; they likely contain embedded raster data or excessive path data.
- **`footerBG.da97acc1.png` (loaded twice):** Eliminate the duplicate request and convert to WebP.
- **Cuisine image (1,634.9 KiB):** Resize to display dimensions and convert to WebP; this single image should not exceed ~100 KiB.
- **`_app` JS bundle (738.7 KiB, loaded twice):** Code-split aggressively (see Section 14).

---

## 18. Prioritized Action Plan

The following table summarizes all issues ordered by estimated performance impact:

| Priority | Issue | Impact | Sections |
|---|---|---|---|
| 1 | Convert images to WebP/AVIF and serve responsive sizes | LCP, FCP, payload | 2, 17 |
| 2 | Add `fetchpriority="high"` + `priority` prop to hero image | LCP | 5, 6 |
| 3 | Code-split `_app.js` using `React.lazy()` / loadable-components | TBT, LCP, FCP | 12, 14 |
| 4 | Defer/lazy-load Google Maps, GTM, and Google Sign-In | TBT, main thread | 11 |
| 5 | Extend cache TTL to 1 year on all fingerprinted assets | Repeat load times | 3 |
| 6 | Remove legacy Babel polyfills for modern-browser targets | Bundle size, TBT | 8 |
| 7 | Self-host Signika Negative font | LCP, network chain | 7 |
| 8 | Fix explicit `width`/`height` on `<img>` elements | CLS | 9, 16 |
| 9 | Compress SVG assets with SVGO | Payload | 17 |
| 10 | Virtualize slick slider; reduce DOM size | Main thread, reflow | 4, 10 |
| 11 | Purge unused CSS (MUI styles) | FCP, payload | 15 |
| 12 | Consolidate duplicate `<link rel="preconnect">` hints (max 4) | Network chain | 7 |

---

*Report generated from Lighthouse audit data — dinehome.no — April 20, 2026*
