# Dinehome SEO and Website Optimization Audit

**Prepared for:** Dinehome  
**Audit focus:** Website optimization checking for desktop and mobile responsive experience  
**Document purpose:** Convert the supplied Lighthouse/PageSpeed-style findings into a complete, structured, presentation-ready document without removing any of the original reported details.

---

## 1. Executive Summary

The current Dinehome website performance profile shows major opportunities across both desktop and mobile responsive experiences, with the mobile experience affected more severely.

### Reported score snapshot

| Metric | Desktop | Mobile responsive |
|---|---:|---:|
| Performance score | 36% | 32% |
| First Contentful Paint | 0.9s | 4.4s |
| Largest Contentful Paint | 9.1s | 34.1s |
| Total Blocking Time | 1180ms | 410ms |
| Cumulative Layout Shift | 0.029 | 0.294 |
| Speed Index | 7.1s | 18.8s |
| Render blocking requests | 40ms | 150ms |
| Improve image delivery opportunity | 9,033 KiB | 8,152 KiB |

### Key themes from the audit

1. **Large and inefficient image delivery** is one of the biggest issues, with several oversized PNG assets and image elements missing explicit dimensions.
2. **Largest Contentful Paint (LCP)** is significantly delayed, especially because the hero background image is discovered late and important resources are chained behind other work.
3. **JavaScript cost is high**, with large bundles, unused JavaScript, legacy transforms, forced reflows, and excessive main-thread execution time.
4. **Third-party scripts** from Google Tag Manager, Google Maps, Google Sign-In, Firebase, and Google Analytics are adding meaningful transfer and execution overhead.
5. **Caching and network setup** need improvement, including longer cache lifetimes for static assets and tighter control over preconnect usage.
6. **Layout stability issues** are especially noticeable on mobile, where CLS reaches **0.294**, well above ideal thresholds.

---

## 2. Optimization Objectives

Based on the supplied findings, the primary optimization goals should be:

- Reduce LCP for both desktop and mobile.
- Improve image compression, sizing, and delivery.
- Lower JavaScript execution, parsing, and unused code.
- Improve mobile CLS by setting stable image dimensions and reducing shifting content.
- Reduce main-thread work and forced reflows.
- Tighten caching and third-party script loading behavior.

---

## 3. High-Level Findings

### 3.1 Core performance concerns

- **Performance:** 36% desktop, 32% mobile responsive
- **LCP:** 9.1s desktop, 34.1s mobile responsive
- **Speed Index:** 7.1s desktop, 18.8s mobile responsive
- **Total Blocking Time:** 1180ms desktop, 410ms mobile responsive
- **CLS:** 0.029 desktop, 0.294 mobile responsive

### 3.2 Most urgent technical opportunities

- Improve image delivery for large PNG-heavy assets.
- Prioritize and optimize the hero image used for LCP.
- Reduce unused and legacy JavaScript from main bundles.
- Defer or conditionally load third-party tools such as Maps, GTM, and Google Sign-In.
- Add explicit width/height or migrate more image usage to `next/image`.
- Reduce critical request chains and limit unnecessary preconnects.

---

## 4. Detailed Metrics Summary

### Desktop

- **Performance:** 36%
- **First Contentfull paint:** 0.9s
- **Largest Contentfull Paint:** 9.1s
- **Total Blocking Time:** 1180ms
- **Cumulative Layout Shift:** 0.029
- **Speed Index:** 7.1s
- **Render blocking requests:** 40ms
- **Improve Image delivery:** 9,033 KiB

### Mobile responsive

- **Performance:** 32%
- **First Contentfull paint:** 4.4s
- **Largest Contentfull Paint:** 34.1s
- **Total Blocking Time:** 410ms
- **Cumulative Layout Shift:** 0.294
- **Speed Index:** 18.8s
- **Render blocking requests:** 150ms
- **Improve Image delivery:** 8,152 KiB

> Note: The wording above intentionally preserves the original phrasing and values supplied in the source material.

---

## 5. Image Delivery Issues

The audit identifies image delivery as one of the largest optimization opportunities.

- **Desktop opportunity:** Improve image delivery (**9,033 KiB**)
- **Mobile responsive opportunity:** Improve image delivery (**8,152 KiB**)

### 5.1 Reported oversized image examples

The following image elements were specifically reported:

```html
<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a76…" alt="Sushi" style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/product/2025-10-08-68e64d8…" alt="Taj Indisk Restaurant" style="width: 100%; height: 100%; object-fit: cover;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/product/2025-10-08-68e652c…" alt="Taj Indisk Restaurant" style="width: 100%; height: 100%; object-fit: cover;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a65…" alt="Italian" style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a65…" alt="Italian" style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d1403…" alt="Pasta" style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d143e…" alt="Afrikansk" style="width: 100%; height: 100%; object-fit: contain;">

<img class="MuiBox-root mui-style-vkzmdw" src="https://dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…">

<img src="https://dhpadmin.dinehome.no/storage/app/public/product/2026-02-15-6991afc…" alt="SMAK PIZZA OG GATEKJØKKEN" style="width: 100%; height: 100%; object-fit: cover;">

<img class="MuiBox-root mui-style-vkzmdw" src="https://dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…">

<div class="MuiBox-root mui-style-rabwsm">

Hamburger
<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d142e…" alt="Hamburger" style="width: 100%; height: 100%; object-fit: contain;">

logo
<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…" alt="logo">

logo
<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…" alt="logo">
div.slick-slide > div > div.MuiStack-root > img.MuiBox-root
<img class="MuiBox-root mui-style-vkzmdw" src="https://dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…">
```

### 5.2 Interpretation

These examples indicate several recurring problems:

- Large PNG assets are being served where smaller formats or scaled versions may be preferable.
- Some images appear to be rendered at container size but fetched at much larger intrinsic dimensions.
- Some image elements do not include explicit dimensions, which can also contribute to CLS.
- Restaurant logos, cuisine thumbnails, and product images appear repeatedly, so optimization here can produce broad gains across the landing page.

### 5.3 Recommended image actions

1. Convert eligible PNG assets to **WebP** or **AVIF**.
2. Generate multiple responsive sizes and serve only what is needed per viewport.
3. Use `next/image` consistently for images that appear in the Next.js app.
4. Set explicit `width` and `height` or a stable aspect ratio for all content images and logos.
5. Recompress hero, category, restaurant, footer, and decorative assets.
6. Replace large decorative bitmap assets with optimized SVGs where possible.

---

## 6. Use Efficient Cache Lifetimes

The audit reports **934 KiB Desktop** under efficient cache lifetime opportunity.

### 6.1 Reported cache lifetime entries

| Asset | Host | Cache TTL | Transfer Size |
|---|---|---|---:|
| `…cuisine/2025-03-11-67d0a765bdf7f.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 1,635 KiB |
| `…product/2025-10-08-68e64d89c75c2.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 721 KiB |
| `…product/2025-10-08-68e652cb4e881.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 714 KiB |
| `…cuisine/2025-03-12-67d144036b262.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 651 KiB |
| `…cuisine/2025-03-11-67d0a651e8eb0.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 633 KiB |
| `…cuisine/2025-03-11-67d0a651e8eb0.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 633 KiB |
| `…cuisine/2025-03-12-67d140b9cf44c.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 575 KiB |
| `…cuisine/2025-03-12-67d1403fb00fa.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 539 KiB |
| `…cuisine/2025-03-12-67d13dc0bf97c.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 522 KiB |
| `…cuisine/2025-03-12-67d143e14aa97.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 357 KiB |
| `…react_restaurant_logos/2025-05-08-681c49df16972.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 308 KiB |
| `…react_delivery_section_image/2025-03-08-67cc229774d9c.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 303 KiB |
| `…product/2026-02-15-6991afcf0f1ff.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 179 KiB |
| `…react_restaurant_section_image/2024-10-29-6721055b2ac30.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 165 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5323ac1f.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 164 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a517c94dd.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 91 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5b76d6f7.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 89 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a4ff1c2a8.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 89 KiB |
| `…business/2024-09-03-66d76dc87c010.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 82 KiB |
| `…business/2024-09-03-66d76dc87c010.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 82 KiB |
| `…cuisine/2025-03-12-67d142ebc01b2.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 82 KiB |
| `…cuisine/2025-03-12-67d142ebc01b2.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 82 KiB |
| `…business/2024-09-03-66d76dc879321.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 79 KiB |
| `…business/2024-09-03-66d76dc879321.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 79 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a580ea639.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 78 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5575b9c4.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 77 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a4f79ad8c.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 63 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5093e4d1.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 62 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a52074c3d.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 58 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5a1f1346.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 51 KiB |
| `…product/2025-12-01-692d55fb6638b.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 41 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a5ae7cd4d.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 39 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a53a91d69.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 37 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a576db781.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 37 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a099ecad5.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 36 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a529875b2.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 23 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a59409708.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 20 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a54d1eb9d.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 16 KiB |
| `…react_restaurant_logos/2025-03-30-67e9a544b9821.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 13 KiB |
| `…react_restaurant_logos/2025-05-08-681c49c4b3740.png` | `dhpadmin.dinehome.no` | 15d 10h 26m 40s | 8 KiB |

### 6.2 Recommendation

For versioned static assets, increase cache duration significantly beyond ~15 days where safe, ideally pairing long cache headers with cache-busting filenames.

---

## 7. Forced Reflow

A forced reflow occurs when JavaScript queries geometric properties after styles have been invalidated by a change to the DOM state. This can result in poor performance.

### Reported entries

| Source | Total reflow time |
|---|---:|
| `…pages/_app-d3cffc68c5044e37.js:151:2198628 (dinehome.no)` | 80 ms |
| `[unattributed]` | 24 ms |
| `…pages/_app-d3cffc68c5044e37.js:151:2198628 (dinehome.no)` | 21 ms |
| `…pages/_app-d3cffc68c5044e37.js:1:78820 (dinehome.no)` | 17 ms |

### Recommendation

- Audit layout reads after DOM mutations.
- Batch DOM reads/writes.
- Reduce heavy runtime layout work in `_app` and globally mounted components.
- Review carousel/slider code and dynamic layout measurements, as those often trigger forced reflows.

---

## 8. LCP Breakdown

Each subpart has specific improvement strategies. Ideally, most of the LCP time should be spent on loading resources, not waiting on delays.

### 8.1 Reported LCP subparts

| Subpart | Duration |
|---|---:|
| Time to first byte | 0 ms |
| Resource load delay | 7,410 ms |
| Resource load duration | 230 ms |
| Element render delay | 690 ms |

### 8.2 Reported LCP element

**Hero background**

```html
<img alt="Hero background" sizes="50vw" srcset="/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=384&amp;q=75 384w, /_next/image…" src="https://dinehome.no/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=750&amp;q=75" decoding="async" data-nimg="fill" style="position: absolute; inset: 0px; box-sizing: border-box; padding: 0px;">
```

### 8.3 Interpretation

The main LCP issue is not raw image download duration. The largest problem is **resource load delay**, which means the browser discovers or prioritizes the LCP asset too late.

### 8.4 Recommended LCP actions

1. Ensure the hero image is eagerly discoverable in the initial HTML.
2. Apply `fetchpriority="high"` to the hero image.
3. Avoid lazy loading for the LCP image.
4. Reduce competing early network requests and JavaScript execution.
5. Review whether the hero image should be an optimized static asset with clearer priority in Next.js.

---

## 9. LCP Request Recovery

Optimize LCP by making the LCP image discoverable from the HTML immediately and avoiding lazy-loading.

### Reported findings

- lazy load not applied
- fetchpriority=high should be applied
- Request is discoverable in initial document

**Hero background**

```html
<img alt="Hero background" sizes="50vw" srcset="/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=384&amp;q=75 384w, /_next/image…" src="https://dinehome.no/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=750&amp;q=75" decoding="async" data-nimg="fill" style="position: absolute; inset: 0px; box-sizing: border-box; padding: 0px;">
```

### Recommendation

If this hero asset is rendered using Next.js `Image`, mark it with `priority` so that Next.js outputs the appropriate preload/fetch behavior.

---

## 10. Network Dependency Tree

### Reported warnings

- More than 4 preconnect connections were found. These should be used sparingly and only to the most important origins.
- Avoid chaining critical requests by reducing the length of chains, reducing the download size of resources, or deferring the download of unnecessary resources to improve page load.

### Reported chain summary

- **Maximum critical path latency:** 5,176 ms
- **Initial Navigation**
- `https://dinehome.no`
- ` - 5,125 ms, 16.88 KiB`
- `…dinehome-v2/installations (firebaseinstallations.googleapis.com)`
- ` - 1,080 ms, 0.95 KiB`
- `/g/collect?v=… (www.google-analytics.com)`
- ` - 1,078 ms, 0.78 KiB`
- `/g/collect?v=… (www.google-analytics.com)`
- ` - 5,089 ms, 0.00 KiB`
- `/g/collect?v=… (www.google.com)`
- ` - 5,090 ms, 0.00 KiB`
- `/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31 (fonts.gstatic.com)`
- ` - 5,175 ms, 76.66 KiB`
- `…v31/iJWKBXyIf….woff2 (fonts.gstatic.com)`
- ` - 5,176 ms, 35.29 KiB`
- `/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31 (fonts.gstatic.com)`
- ` - 349 ms, 76.66 KiB`
- `…v31/iJWKBXyIf….woff2 (fonts.gstatic.com)`
- ` - 344 ms, 35.29 KiB`
- `…guest/request (dhpadmin.dinehome.no)`
- ` - 5,087 ms, 0.00 KiB`
- `…cart/list?guest_id=null (dhpadmin.dinehome.no)`
- ` - 4,830 ms, 0.50 KiB`
- `…v1/config (dhpadmin.dinehome.no)`
- ` - 5,059 ms, 5.79 KiB`
- `…v1/react-landing-page (dhpadmin.dinehome.no)`
- ` - 5,087 ms, 0.00 KiB`
- `…cuisine/random (dhpadmin.dinehome.no)`
- ` - 4,708 ms, 1.09 KiB`
- `…products/random-popular (dhpadmin.dinehome.no)`
- ` - 5,089 ms, 0.00 KiB`
- `…1:992…:web:0aa31f6…/webConfig (firebase.googleapis.com)`
- ` - 613 ms, 0.69 KiB`
- `…v1/react-landing-page (dhpadmin.dinehome.no)`
- ` - 5,089 ms, 0.00 KiB`

### 10.1 Preconnected origins

The following are the origins that the page preconnected to:

| Origin | Source |
|---|---|
| `https://fonts.googleapis.com/` | |
| `https://fonts.gstatic.com/` | |
| `https://fonts.gstatic.com/` | |
| `https://fonts.googleapis.com/` | `head > link` |
| `https://fonts.gstatic.com/` | `head > link` |
| `https://fonts.gstatic.com/` | `head > link` |

Reported link elements:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" crossorigin="anonymous">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
```

### 10.2 Preconnect candidates

- Add preconnect hints to your most important origins, but try to use no more than 4.
- No additional origins are good candidates for preconnecting.

### Recommendation

- Remove duplicate preconnect hints.
- Keep only the most valuable origins.
- Reduce early dependency chains caused by fonts, analytics, Firebase, guest/cart/config calls, and landing-page API calls.

---

## 11. Legacy JavaScript

The audit reports **22 KiB** of legacy JavaScript that may not be necessary for modern browsers.

### Reported entries

| URL | Wasted bytes | Legacy/transformed feature |
|---|---:|---|
| `…chunks/main-f725cdd634feee9a.js (dinehome.no)` | 12.3 KiB | `@babel/plugin-transform-classes` |
| `…chunks/main-f725cdd634feee9a.js:1:5365 (dinehome.no)` |  | `@babel/plugin-transform-spread` |
| `…chunks/main-f725cdd634feee9a.js:1:8759 (dinehome.no)` |  | `Array.prototype.flat` |
| `…chunks/main-f725cdd634feee9a.js:1:8872 (dinehome.no)` |  | `Array.prototype.flatMap` |
| `…chunks/main-f725cdd634feee9a.js:1:9256 (dinehome.no)` |  | `Object.fromEntries` |
| `…chunks/main-f725cdd634feee9a.js:1:8501 (dinehome.no)` |  | `String.prototype.trimEnd` |
| `…chunks/main-f725cdd634feee9a.js:1:8416 (dinehome.no)` |  | `String.prototype.trimStart` |
| `…pages/_app-d3cffc68c5044e37.js (dinehome.no)` | 9.7 KiB | `@babel/plugin-transform-classes` |
| `…pages/_app-d3cffc68c5044e37.js:151:426658 (dinehome.no)` |  | `@babel/plugin-transform-spread` |
| `…pages/_app-d3cffc68c5044e37.js:151:2336391 (dinehome.no)` |  | `Array.prototype.filter` |
| `…pages/_app-d3cffc68c5044e37.js:151:2337758 (dinehome.no)` |  | `Object.assign` |

### Recommendation

- Review browser support targets.
- Reduce unnecessary legacy transpilation/polyfills for modern browser audiences where possible.

---

## 12. Layout Shift Culprits

Layout shifts occur when elements move without user interaction.

### Reported entry

| Element | Layout shift score |
|---|---:|
| `Always Warm Food Over 60°C Fresh Lower Fees More Left For The Restaurant Fr…` | |
| `<div class="MuiContainer-root MuiContainer-maxWidthLg mui-style-159cdno">` | 0.029 |

### Recommendation

- Stabilize above-the-fold content.
- Reserve space for text, images, and loaded components.
- Ensure fonts and dynamic elements do not shift the layout after initial paint.

---

## 13. Optimize DOM Size

A large DOM can increase style calculation time, layout reflows, and memory usage.

### Reported statistics

| Statistic | Element | Value |
|---|---|---:|
| Total elements |  | 616 |
| DOM depth | `div.MuiInputBase-root > button.MuiButtonBase-root > svg.MuiSvgIcon-root > path` | 17 |
| Most children | `div.MuiBox-root > div.slick-slider > div.slick-list > div.slick-track` | 46 |

Reported element examples:

```html
<path d="M12 8c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4m8.94 3c-.46-4.17…">

<div class="slick-track" style="opacity: 1; transform: translate3d(-5352px, 0px, 0px); width: 10258px;">
```

### Recommendation

- Reduce unnecessary nested wrappers.
- Simplify slider/carousel markup if possible.
- Avoid rendering off-screen slider content at full complexity during initial load.

---

## 14. Third-Party Impact

Third-party code can significantly affect performance and should be reduced or deferred where possible.

### Reported third-party costs

| Third party | Category | Transfer size | Main thread time |
|---|---|---:|---:|
| Google Tag Manager | tag-manager | 282 KiB | 343 ms |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00 (www.googletagmanager.com)` |  | 282 KiB | 343 ms |
| Google Maps | utility | 373 KiB | 283 ms |
| `…9c/main.js (maps.googleapis.com)` |  | 167 KiB | 141 ms |
| `…9c/common.js (maps.googleapis.com)` |  | 75 KiB | 77 ms |
| `…9c/util.js (maps.googleapis.com)` |  | 71 KiB | 38 ms |
| `…9c/map.js (maps.googleapis.com)` |  | 52 KiB | 21 ms |
| `…api/js?libraries=… (maps.googleapis.com)` |  | 6 KiB | 5 ms |
| `…mapsjs/gen_204?csp_test=true (maps.googleapis.com)` |  | 1 KiB | 0 ms |
| Other Google APIs/SDKs | utility | 96 KiB | 46 ms |
| `/gsi/client (accounts.google.com)` |  | 96 KiB | 46 ms |
| Google Fonts | cdn | 225 KiB | 0 ms |
| `/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31 (fonts.gstatic.com)` |  | 153 KiB | 0 ms |
| `…v31/iJWKBXyIf….woff2 (fonts.gstatic.com)` |  | 71 KiB | 0 ms |
| `/css2?family=Signika+Negative:wght@400;600;700&display=swap (fonts.googleapis.com)` |  | 1 KiB | 0 ms |
| Firebase | utility | 2 KiB | 0 ms |
| `…1:992…:web:0aa31f6…/webConfig (firebase.googleapis.com)` |  | 1 KiB | 0 ms |
| `…dinehome-v2/installations (firebaseinstallations.googleapis.com)` |  | 1 KiB | 0 ms |
| Google Analytics | analytics | 2 KiB | 0 ms |
| `/g/collect?v=… (www.google-analytics.com)` |  | 1 KiB | 0 ms |
| `/g/collect?v=… (www.google-analytics.com)` |  | 1 KiB | 0 ms |

### Recommendation

- Load Google Maps only when needed, not on the initial landing experience if avoidable.
- Review whether Google Sign-In is required during first paint.
- Delay or conditionally initialize GTM/Analytics where business requirements allow.

---

## 15. Reduce JavaScript Execution Time

The audit reports **3.5s** JavaScript execution time concern.

### Reported entries

| URL | Total CPU Time | Script Evaluation | Script Parse |
|---|---:|---:|---:|
| `dinehome.no 1st party` | 6,967 ms | 2,152 ms | 651 ms |
| `https://dinehome.no` | 3,734 ms | 3 ms | 0 ms |
| `…pages/_app-d3cffc68c5044e37.js (dinehome.no)` | 1,572 ms | 842 ms | 577 ms |
| `…pages/index-73915a4a0340995a.js (dinehome.no)` | 944 ms | 812 ms | 1 ms |
| `…chunks/9160.a7b2c9ce8238c894.js (dinehome.no)` | 498 ms | 425 ms | 5 ms |
| `…chunks/framework-3dd0632da82b5311.js (dinehome.no)` | 127 ms | 35 ms | 40 ms |
| `…chunks/main-f725cdd634feee9a.js (dinehome.no)` | 92 ms | 35 ms | 28 ms |
| `Unattributable` | 479 ms | 19 ms | 0 ms |
| `Unattributable` | 479 ms | 19 ms | 0 ms |
| `Google Maps utility` | 466 ms | 157 ms | 123 ms |
| `…9c/util.js (maps.googleapis.com)` | 220 ms | 15 ms | 26 ms |
| `…9c/main.js (maps.googleapis.com)` | 168 ms | 94 ms | 68 ms |
| `…9c/common.js (maps.googleapis.com)` | 78 ms | 48 ms | 29 ms |
| `Google Tag Manager tag-manager` | 347 ms | 237 ms | 107 ms |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00 (www.googletagmanager.com)` | 347 ms | 237 ms | 107 ms |
| `Other Google APIs/SDKs utility` | 83 ms | 26 ms | 57 ms |
| `/gsi/client (accounts.google.com)` | 83 ms | 26 ms | 57 ms |

### Recommendation

- Reduce `_app` bundle size and globally loaded code.
- Code-split landing-page-only features.
- Load Maps and authentication SDKs on demand.

---

## 16. Minimize Main-Thread Work

The audit reports **8.4s** total main-thread work.

### Reported category breakdown

| Category | Time spent |
|---|---:|
| Script Evaluation | 2,606 ms |
| Style & Layout | 2,147 ms |
| Other | 1,777 ms |
| Script Parsing & Compilation | 967 ms |
| Rendering | 536 ms |
| Garbage Collection | 346 ms |
| Parse HTML & CSS | 15 ms |

### Recommendation

- Focus on reducing JavaScript shipped at startup.
- Cut layout work from sliders, dynamic sections, and global wrappers.
- Reduce repeated rerenders and client-side initialization work.

---

## 17. Reduce Unused JavaScript

The audit reports **1,405 KiB Desktop** of unused JavaScript opportunity.

### Reported entries

| URL | Transfer Size | Estimated savings |
|---|---:|---:|
| `dinehome.no 1st party` | 1,512.1 KiB | 891.2 KiB |
| `…pages/_app-d3cffc68c5044e37.js (dinehome.no)` | 738.2 KiB | 440.9 KiB |
| `…pages/_app-d3cffc68c5044e37.js (dinehome.no)` | 738.2 KiB | 430.1 KiB |
| `…chunks/main-f725cdd634feee9a.js (dinehome.no)` | 35.6 KiB | 20.2 KiB |
| `Google Maps utility` | 359.2 KiB | 234.1 KiB |
| `…9c/main.js (maps.googleapis.com)` | 82.7 KiB | 54.0 KiB |
| `…9c/main.js (maps.googleapis.com)` | 82.7 KiB | 53.9 KiB |
| `…9c/common.js (maps.googleapis.com)` | 36.8 KiB | 27.3 KiB |
| `…9c/common.js (maps.googleapis.com)` | 36.8 KiB | 27.0 KiB |
| `…9c/util.js (maps.googleapis.com)` | 69.6 KiB | 26.3 KiB |
| `…9c/map.js (maps.googleapis.com)` | 25.3 KiB | 22.8 KiB |
| `…9c/map.js (maps.googleapis.com)` | 25.3 KiB | 22.8 KiB |
| `Other Google APIs/SDKs` | 190.2 KiB | 159.3 KiB |
| `/gsi/client (accounts.google.com)` | 95.1 KiB | 79.9 KiB |
| `/gsi/client (accounts.google.com)` | 95.1 KiB | 79.3 KiB |
| `Google Tag Manager` | 280.5 KiB | 120.3 KiB |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00 (www.googletagmanager.com)` | 140.3 KiB | 60.2 KiB |
| `/gtag/js?l=dataLayer&id=G-P1HD93BC00 (www.googletagmanager.com)` | 140.3 KiB | 60.1 KiB |

### Recommendation

- Run bundle analysis on `_app`, landing-page bundles, maps integration, auth SDKs, and marketing libraries.
- Split bundles aggressively and defer code that is not required for first render.

---

## 18. Image Elements Without Explicit Width and Height

Set explicit width and height on image elements to reduce layout shifts and improve CLS.

### Reported entries

| Element/label | URL |
|---|---|
| `logo` | `…business/2024-09-03-66d76dc87c010.png (dhpadmin.dinehome.no)` |
| `logo` | `…business/2024-09-03-66d76dc879321.png (dhpadmin.dinehome.no)` |
| `<img width="20px" src="/_next/static/media/us.b358a5c6.svg">` | `…media/us.b358a5c6.svg (dinehome.no)` |

### Recommendation

- Use the `next/image` component where possible.
- Define `width` and `height` with numeric intrinsic values, not just CSS sizing.
- Apply stable aspect ratio containers for logos and thumbnails.

---

## 19. Reduce Unused CSS

The audit reports **12 KiB** of unused CSS opportunity.

### Reported entry

| URL / rule | Transfer Size | Estimated savings |
|---|---:|---:|
| `.mui-style-1jnwjiq { top: 0px; animation: 0.4s ease 0s 1 normal none running fadeInDown; … } …` | 16.9 KiB | 11.5 KiB |

### Recommendation

- Review generated MUI styling and animation rules.
- Consider production CSS pruning/PurgeCSS-style cleanup where compatible with the app architecture.

---

## 20. Avoid Enormous Network Payloads

Large network payloads are highly correlated with long load times and increased user cost.

### Reported entries

| URL | Transfer Size |
|---|---:|
| `dinehome.no 1st party` | 8,878.1 KiB |
| `…cuisine/2025-03-11-67d0a765bdf7f.png (dhpadmin.dinehome.no)` | 1,634.9 KiB |
| `…media/footerBG.da97acc1.png (dinehome.no)` | 882.9 KiB |
| `…media/footerBG.da97acc1.png (dinehome.no)` | 882.9 KiB |
| `/static/workerWoman.svg (dinehome.no)` | 880.1 KiB |
| `/static/tabMen.svg (dinehome.no)` | 866.3 KiB |
| `/static/workerMen.svg (dinehome.no)` | 819.4 KiB |
| `…pages/_app-d3cffc68c5044e37.js (dinehome.no)` | 738.7 KiB |
| `…pages/_app-d3cffc68c5044e37.js (dinehome.no)` | 738.7 KiB |
| `…product/2025-10-08-68e64d89c75c2.png (dhpadmin.dinehome.no)` | 720.7 KiB |
| `…product/2025-10-08-68e652cb4e881.png (dhpadmin.dinehome.no)` | 713.6 KiB |

### Interpretation

This confirms that both media and JavaScript payloads are oversized. Several static decorative assets are also very heavy and should be reviewed, especially:

- `footerBG.da97acc1.png`
- `/static/workerWoman.svg`
- `/static/tabMen.svg`
- `/static/workerMen.svg`
- `_app` JavaScript bundle

---

## 21. Prioritized Action Plan

### Priority 1: Immediate high-impact work

1. Optimize and resize large images from `dhpadmin.dinehome.no`.
2. Fix hero-image priority and LCP discovery.
3. Add explicit dimensions for logos and content images.
4. Reduce `_app` bundle size and unused startup JavaScript.
5. Remove duplicate or unnecessary preconnects.

### Priority 2: Startup payload reduction

1. Defer Google Maps until needed.
2. Review GTM and Google Sign-In startup necessity.
3. Reduce unused third-party and landing page JavaScript.
4. Improve cache policy for versioned static assets.

### Priority 3: Layout and rendering stability

1. Reduce forced reflows.
2. Simplify slider/carousel rendering.
3. Reduce DOM depth and DOM child count.
4. Remove unused CSS and animation overhead.

---

## 22. Recommended Final Deliverables for the Development Team

To move this from audit to implementation, the development team should produce:

1. A full image optimization pass for hero, cuisine, product, restaurant logo, business logo, and decorative assets.
2. A landing page bundle analysis report.
3. A third-party script loading strategy document.
4. A cache-header strategy for `dhpadmin.dinehome.no` static assets.
5. A CLS stabilization pass for logos, hero, and above-the-fold content.
6. A retest on both desktop and mobile responsive after fixes are deployed.

---

## 23. Raw Audit Preservation Section

This section intentionally preserves the original phrasing and details that were supplied, so no source information is lost in this document.

### 23.1 Original headline notes

- Dinehome SEO and optimization
- Website Optimization checking.

Desktop and Mobile app.

- Performance (36% Desktop) (32% mobile App responsive)
- First Contentfull paint (0.9s desktop) (4.4s mobile app)
- Largest Contentfull Paint (9.1s Desktop) (34.1s mobile app)
- Total Blocking Time (1180ms desktop) (410ms mobile app)
- Cumulative Layout Shift (0.029 Desktop) (0.294 mobile app)
- Speed Index (7.1s Desktop) (18.8s mobile app)
- Render blocking requests (40ms Desktop) (150ms mobile app)
- Improve Image delivery (9,033 KiB Desktop) (8,152 KiB mobile app)

### 23.2 Original image delivery note

- Improve image delivery (of9,033 KiB)

```html
<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a76…" alt="Sushi" style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/product/2025-10-08-68e64d8…" alt="Taj Indisk Restaurant" style="width: 100%; height: 100%; object-fit: cover;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/product/2025-10-08-68e652c…" alt="Taj Indisk Restaurant" style="width: 100%; height: 100%; object-fit: cover;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a65…" alt="Italian" style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-11-67d0a65…" alt="Italian" style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d1403…" alt="Pasta" style="width: 100%; height: 100%; object-fit: contain;">

<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d143e…" alt="Afrikansk" style="width: 100%; height: 100%; object-fit: contain;">

<img class="MuiBox-root mui-style-vkzmdw" src="https://dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…">

<img src="https://dhpadmin.dinehome.no/storage/app/public/product/2026-02-15-6991afc…" alt="SMAK PIZZA OG GATEKJØKKEN" style="width: 100%; height: 100%; object-fit: cover;">

<img class="MuiBox-root mui-style-vkzmdw" src="https://dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…">

<div class="MuiBox-root mui-style-rabwsm">

Hamburger
<img src="https://dhpadmin.dinehome.no/storage/app/public/cuisine/2025-03-12-67d142e…" alt="Hamburger" style="width: 100%; height: 100%; object-fit: contain;">

logo
<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…" alt="logo">

logo
<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…" alt="logo">
div.slick-slide > div > div.MuiStack-root > img.MuiBox-root
<img class="MuiBox-root mui-style-vkzmdw" src="https://dhpadmin.dinehome.no/storage/app/public/react_restaurant_logos/202…">
```

### 23.3 Original cache lifetime note

- Use efficient cache lifetimes (934 KiB Desktop)

`dinehome.no`

`1st party Cache TTL Transfer Size`

- `…cuisine/2025-03-11-67d0a765bdf7f.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 1,635 KiB`
- `…product/2025-10-08-68e64d89c75c2.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 721 KiB`
- `…product/2025-10-08-68e652cb4e881.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 714 KiB`
- `…cuisine/2025-03-12-67d144036b262.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 651 KiB`
- `…cuisine/2025-03-11-67d0a651e8eb0.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 633 KiB`
- `…cuisine/2025-03-11-67d0a651e8eb0.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 633 KiB`
- `…cuisine/2025-03-12-67d140b9cf44c.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 575 KiB`
- `…cuisine/2025-03-12-67d1403fb00fa.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 539 KiB`
- `…cuisine/2025-03-12-67d13dc0bf97c.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 522 KiB`
- `…cuisine/2025-03-12-67d143e14aa97.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 357 KiB`
- `…react_restaurant_logos/2025-05-08-681c49df16972.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 308 KiB`
- `…react_delivery_section_image/2025-03-08-67cc229774d9c.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 303 KiB`
- `…product/2026-02-15-6991afcf0f1ff.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 179 KiB`
- `…react_restaurant_section_image/2024-10-29-6721055b2ac30.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 165 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a5323ac1f.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 164 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a517c94dd.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 91 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a5b76d6f7.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 89 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a4ff1c2a8.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 89 KiB`
- `…business/2024-09-03-66d76dc87c010.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 82 KiB`
- `…business/2024-09-03-66d76dc87c010.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 82 KiB`
- `…cuisine/2025-03-12-67d142ebc01b2.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 82 KiB`
- `…cuisine/2025-03-12-67d142ebc01b2.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 82 KiB`
- `…business/2024-09-03-66d76dc879321.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 79 KiB`
- `…business/2024-09-03-66d76dc879321.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 79 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a580ea639.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 78 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a5575b9c4.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 77 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a4f79ad8c.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 63 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a5093e4d1.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 62 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a52074c3d.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 58 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a5a1f1346.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 51 KiB`
- `…product/2025-12-01-692d55fb6638b.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 41 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a5ae7cd4d.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 39 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a53a91d69.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 37 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a576db781.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 37 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a099ecad5.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 36 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a529875b2.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 23 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a59409708.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 20 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a54d1eb9d.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 16 KiB`
- `…react_restaurant_logos/2025-03-30-67e9a544b9821.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 13 KiB`
- `…react_restaurant_logos/2025-05-08-681c49c4b3740.png (dhpadmin.dinehome.no) 15d 10h 26m 40s 8 KiB`

### 23.4 Original forced reflow note

- Forced reflow
- A forced reflow occurs when JavaScript queries geometric properties (such as offsetWidth) after styles have been invalidated by a change to the DOM state. This can result in poor performance. Learn more about forced reflows and possible mitigations. Unscored

Source / Total reflow time:

- `…pages/_app-d3cffc68c5044e37.js:151:2198628 (dinehome.no) 80 ms`
- `[unattributed] 24 ms`
- `…pages/_app-d3cffc68c5044e37.js:151:2198628 (dinehome.no) 21 ms`
- `…pages/_app-d3cffc68c5044e37.js:1:78820 (dinehome.no) 17 ms`

### 23.5 Original LCP breakdown note

- LCP breakdown
- Each subpart has specific improvement strategies. Ideally, most of the LCP time should be spent on loading the resources, not within delays. LCP Unscored

Subpart / Duration:

- `Time to first byte 0 ms`
- `Resource load delay 7,410 ms`
- `Resource load duration 230 ms`
- `Element render delay 690 ms`

Hero background:

```html
<img alt="Hero background" sizes="50vw" srcset="/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=384&amp;q=75 384w, /_next/image…" src="https://dinehome.no/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=750&amp;q=75" decoding="async" data-nimg="fill" style="position: absolute; inset: 0px; box-sizing: border-box; padding: 0px;">
```

### 23.6 Original LCP request recovery note

- LCP Request Recovery
- Optimize LCP by making the LCP image discoverable from the HTML immediately, and avoiding lazy-loading LCP Unscored
- lazy load not applied
- fetchpriority=high should be applied
- Request is discoverable in initial document

Hero background:

```html
<img alt="Hero background" sizes="50vw" srcset="/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=384&amp;q=75 384w, /_next/image…" src="https://dinehome.no/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=750&amp;q=75" decoding="async" data-nimg="fill" style="position: absolute; inset: 0px; box-sizing: border-box; padding: 0px;">
```

### 23.7 Original network dependency tree note

- Network dependency tree
- Warnings: More than 4 preconnect connections were found. These should be used sparingly and only to the most important origins.
- Avoid chaining critical requests by reducing the length of chains, reducing the download size of resources, or deferring the download of unnecessary resources to improve page load. LCP Unscored
- Maximum critical path latency: 5,176 ms
- Initial Navigation
- `https://dinehome.no`
- ` - 5,125 ms, 16.88 KiB`
- `…dinehome-v2/installations (firebaseinstallations.googleapis.com)`
- ` - 1,080 ms, 0.95 KiB`
- `/g/collect?v=… (www.google-analytics.com)`
- ` - 1,078 ms, 0.78 KiB`
- `/g/collect?v=… (www.google-analytics.com)`
- ` - 5,089 ms, 0.00 KiB`
- `/g/collect?v=… (www.google.com)`
- ` - 5,090 ms, 0.00 KiB`
- `/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31 (fonts.gstatic.com)`
- ` - 5,175 ms, 76.66 KiB`
- `…v31/iJWKBXyIf….woff2 (fonts.gstatic.com)`
- ` - 5,176 ms, 35.29 KiB`
- `/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31 (fonts.gstatic.com)`
- ` - 349 ms, 76.66 KiB`
- `…v31/iJWKBXyIf….woff2 (fonts.gstatic.com)`
- ` - 344 ms, 35.29 KiB`
- `…guest/request (dhpadmin.dinehome.no)`
- ` - 5,087 ms, 0.00 KiB`
- `…cart/list?guest_id=null (dhpadmin.dinehome.no)`
- ` - 4,830 ms, 0.50 KiB`
- `…v1/config (dhpadmin.dinehome.no)`
- ` - 5,059 ms, 5.79 KiB`
- `…v1/react-landing-page (dhpadmin.dinehome.no)`
- ` - 5,087 ms, 0.00 KiB`
- `…cuisine/random (dhpadmin.dinehome.no)`
- ` - 4,708 ms, 1.09 KiB`
- `…products/random-popular (dhpadmin.dinehome.no)`
- ` - 5,089 ms, 0.00 KiB`
- `…1:992…:web:0aa31f6…/webConfig (firebase.googleapis.com)`
- ` - 613 ms, 0.69 KiB`
- `…v1/react-landing-page (dhpadmin.dinehome.no)`
- ` - 5,089 ms, 0.00 KiB`

Preconnected origins:

- `https://fonts.googleapis.com/`
- `https://fonts.gstatic.com/`
- `https://fonts.gstatic.com/`
- `https://fonts.googleapis.com/ head > link`
- `<link rel="preconnect" href="https://fonts.googleapis.com" crossorigin="anonymous">`
- `https://fonts.gstatic.com/ head > link`
- `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous">`
- `https://fonts.gstatic.com/ head > link`
- `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">`

Preconnect candidates:

- Add preconnect hints to your most important origins, but try to use no more than 4.
- No additional origins are good candidates for preconnecting.

### 23.8 Original legacy JavaScript note

- Legacy JavaScript (22 KiB)

Polyfills and transforms enable older browsers to use new JavaScript features. However, many aren't necessary for modern browsers. Consider modifying your JavaScript build process to not transpile Baseline features, unless you know you must support older browsers. Learn why most sites can deploy ES6+ code without transpiling. LCP FCP Unscored

URL / Wasted bytes:

- `dinehome.no 1st party 22.0 KiB`
- `…chunks/main-f725cdd634feee9a.js (dinehome.no) 12.3 KiB`
- `…chunks/main-f725cdd634feee9a.js:1:1254 (dinehome.no) @babel/plugin-transform-classes`
- `…chunks/main-f725cdd634feee9a.js:1:5365 (dinehome.no) @babel/plugin-transform-spread`
- `…chunks/main-f725cdd634feee9a.js:1:8759 (dinehome.no) Array.prototype.flat`
- `…chunks/main-f725cdd634feee9a.js:1:8872 (dinehome.no) Array.prototype.flatMap`
- `…chunks/main-f725cdd634feee9a.js:1:9256 (dinehome.no) Object.fromEntries`
- `…chunks/main-f725cdd634feee9a.js:1:8501 (dinehome.no) String.prototype.trimEnd`
- `…chunks/main-f725cdd634feee9a.js:1:8416 (dinehome.no) String.prototype.trimStart`
- `…pages/_app-d3cffc68c5044e37.js (dinehome.no) 9.7 KiB`
- `…pages/_app-d3cffc68c5044e37.js:151:1964920 (dinehome.no) @babel/plugin-transform-classes`
- `…pages/_app-d3cffc68c5044e37.js:151:426658 (dinehome.no) @babel/plugin-transform-spread`
- `…pages/_app-d3cffc68c5044e37.js:151:2336391 (dinehome.no) Array.prototype.filter`
- `…pages/_app-d3cffc68c5044e37.js:151:2337758 (dinehome.no) Object.assign`

### 23.9 Original layout shift note

- Layout shift culprits
- Layout shifts occur when elements move absent any user interaction. Investigate the causes of layout shifts, such as elements being added, removed, or their fonts changing as the page loads. CLS Unscored
- Element / Layout shift score
- Total 0.029
- `Always Warm Food Over 60°C Fresh Lower Fees More Left For The Restaurant Fr…`
- `<div class="MuiContainer-root MuiContainer-maxWidthLg mui-style-159cdno"> 0.029`

### 23.10 Original DOM size note

- Optimize DOM size
- A large DOM can increase the duration of style calculations and layout reflows, impacting page responsiveness. A large DOM will also increase memory usage. Learn how to avoid an excessive DOM size. Unscored

Statistic / Element / Value:

- `Total elements 616`
- `DOM depth div.MuiInputBase-root > button.MuiButtonBase-root > svg.MuiSvgIcon-root > path 17`
- `<path d="M12 8c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4m8.94 3c-.46-4.17…">`
- `Most children div.MuiBox-root > div.slick-slider > div.slick-list > div.slick-track 46`
- `<div class="slick-track" style="opacity: 1; transform: translate3d(-5352px, 0px, 0px); width: 10258px;">`

### 23.11 Original 3rd-party note

- 3rd parties
- 3rd party code can significantly impact load performance. Reduce and defer loading of 3rd party code to prioritize your page's content. Unscored

Third party / Transfer size / Main thread time:

- `Google Tag Manager tag-manager 282 KiB 343 ms`
- `/gtag/js?l=dataLayer&id=G-P1HD93BC00 (www.googletagmanager.com) 282 KiB 343 ms`
- `Google Maps utility 373 KiB 283 ms`
- `…9c/main.js (maps.googleapis.com) 167 KiB 141 ms`
- `…9c/common.js (maps.googleapis.com) 75 KiB 77 ms`
- `…9c/util.js (maps.googleapis.com) 71 KiB 38 ms`
- `…9c/map.js (maps.googleapis.com) 52 KiB 21 ms`
- `…api/js?libraries=… (maps.googleapis.com) 6 KiB 5 ms`
- `…mapsjs/gen_204?csp_test=true (maps.googleapis.com) 1 KiB 0 ms`
- `Other Google APIs/SDKs utility 96 KiB 46 ms`
- `/gsi/client (accounts.google.com) 96 KiB 46 ms`
- `Google Fonts cdn 225 KiB 0 ms`
- `/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31 (fonts.gstatic.com) 153 KiB 0 ms`
- `…v31/iJWKBXyIf….woff2 (fonts.gstatic.com) 71 KiB 0 ms`
- `/css2?family=Signika+Negative:wght@400;600;700&display=swap (fonts.googleapis.com) 1 KiB 0 ms`
- `Firebase utility 2 KiB 0 ms`
- `…1:992…:web:0aa31f6…/webConfig (firebase.googleapis.com) 1 KiB 0 ms`
- `…dinehome-v2/installations (firebaseinstallations.googleapis.com) 1 KiB 0 ms`
- `Google Analytics analytics 2 KiB 0 ms`
- `/g/collect?v=… (www.google-analytics.com) 1 KiB 0 ms`
- `/g/collect?v=… (www.google-analytics.com) 1 KiB 0 ms`

### 23.12 Original JavaScript execution note

- Reduce JavaScript execution time (3.5s)
- Consider reducing the time spent parsing, compiling, and executing JS. You may find delivering smaller JS payloads helps with this. Learn how to reduce Javascript execution time. TBT Unscored

URL / Total CPU Time / Script Evaluation / Script Parse:

- `dinehome.no 1st party 6,967 ms 2,152 ms 651 ms`
- `https://dinehome.no 3,734 ms 3 ms 0 ms`
- `…pages/_app-d3cffc68c5044e37.js (dinehome.no) 1,572 ms 842 ms 577 ms`
- `…pages/index-73915a4a0340995a.js (dinehome.no) 944 ms 812 ms 1 ms`
- `…chunks/9160.a7b2c9ce8238c894.js (dinehome.no) 498 ms 425 ms 5 ms`
- `…chunks/framework-3dd0632da82b5311.js (dinehome.no) 127 ms 35 ms 40 ms`
- `…chunks/main-f725cdd634feee9a.js (dinehome.no) 92 ms 35 ms 28 ms`
- `Unattributable 479 ms 19 ms 0 ms`
- `Unattributable 479 ms 19 ms 0 ms`
- `Google Maps utility 466 ms 157 ms 123 ms`
- `…9c/util.js (maps.googleapis.com) 220 ms 15 ms 26 ms`
- `…9c/main.js (maps.googleapis.com) 168 ms 94 ms 68 ms`
- `…9c/common.js (maps.googleapis.com) 78 ms 48 ms 29 ms`
- `Google Tag Manager tag-manager 347 ms 237 ms 107 ms`
- `/gtag/js?l=dataLayer&id=G-P1HD93BC00 (www.googletagmanager.com) 347 ms 237 ms 107 ms`
- `Other Google APIs/SDKs utility 83 ms 26 ms 57 ms`
- `/gsi/client (accounts.google.com) 83 ms 26 ms 57 ms`

### 23.13 Original main-thread note

- Minimize main-thread work (8.4s)
- Consider reducing the time spent parsing, compiling and executing JS. You may find delivering smaller JS payloads helps with this. Learn how to minimize main-thread work. TBT Unscored

Category / Time Spent:

- `Script Evaluation 2,606 ms`
- `Style & Layout 2,147 ms`
- `Other 1,777 ms`
- `Script Parsing & Compilation 967 ms`
- `Rendering 536 ms`
- `Garbage Collection 346 ms`
- `Parse HTML & CSS 15 ms`

### 23.14 Original unused JavaScript note

- Reduce unused JavaScript (1,405 KiB Desktop)
- Reduce unused JavaScript and defer loading scripts until they are required to decrease bytes consumed by network activity. Learn how to reduce unused JavaScript. LCP FCP Unscored
- Use Webpack Bundle Analyzer to detect unused JavaScript code. Learn more
- If you are not server-side rendering, split your JavaScript bundles with React.lazy(). Otherwise, code-split using a third-party library such as loadable-components.

URL / Transfer Size / Est Savings:

- `dinehome.no 1st party 1,512.1 KiB 891.2 KiB`
- `…pages/_app-d3cffc68c5044e37.js (dinehome.no) 738.2 KiB 440.9 KiB`
- `…pages/_app-d3cffc68c5044e37.js (dinehome.no) 738.2 KiB 430.1 KiB`
- `…chunks/main-f725cdd634feee9a.js (dinehome.no) 35.6 KiB 20.2 KiB`
- `Google Maps utility 359.2 KiB 234.1 KiB`
- `…9c/main.js (maps.googleapis.com) 82.7 KiB 54.0 KiB`
- `…9c/main.js (maps.googleapis.com) 82.7 KiB 53.9 KiB`
- `…9c/common.js (maps.googleapis.com) 36.8 KiB 27.3 KiB`
- `…9c/common.js (maps.googleapis.com) 36.8 KiB 27.0 KiB`
- `…9c/util.js (maps.googleapis.com) 69.6 KiB 26.3 KiB`
- `…9c/map.js (maps.googleapis.com) 25.3 KiB 22.8 KiB`
- `…9c/map.js (maps.googleapis.com) 25.3 KiB 22.8 KiB`
- `Other Google APIs/SDKs 190.2 KiB 159.3 KiB`
- `/gsi/client (accounts.google.com) 95.1 KiB 79.9 KiB`
- `/gsi/client (accounts.google.com) 95.1 KiB 79.3 KiB`
- `Google Tag Manager 280.5 KiB 120.3 KiB`
- `/gtag/js?l=dataLayer&id=G-P1HD93BC00 (www.googletagmanager.com) 140.3 KiB 60.2 KiB`
- `/gtag/js?l=dataLayer&id=G-P1HD93BC00 (www.googletagmanager.com) 140.3 KiB 60.1 KiB`

### 23.15 Original width/height note

- Image elements do not have explicit width and height
- Set an explicit width and height on image elements to reduce layout shifts and improve CLS. Learn how to set image dimensions. CLS Unscored
- Use the next/image component to make sure images are always sized appropriately. Learn more.

URL:

- `logo <img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…" alt="logo"> …business/2024-09-03-66d76dc87c010.png (dhpadmin.dinehome.no)`
- `logo <img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…" alt="logo"> …business/2024-09-03-66d76dc879321.png (dhpadmin.dinehome.no)`
- `div.MuiStack-root > button.MuiButtonBase-root > div.MuiStack-root > img <img width="20px" src="/_next/static/media/us.b358a5c6.svg"> …media/us.b358a5c6.svg (dinehome.no)`

### 23.16 Original unused CSS note

- Reduce unused CSS (12 KiB)
- Reduce unused rules from stylesheets and defer CSS not used for above-the-fold content to decrease bytes consumed by network activity. Learn how to reduce unused CSS. LCP FCP Unscored
- Consider setting up PurgeCSS in Next.js configuration to remove unused rules from stylesheets. Learn more.

URL / Transfer Size / Est Savings:

- `.mui-style-1jnwjiq { top: 0px; animation: 0.4s ease 0s 1 normal none running fadeInDown; … } … 16.9 KiB 11.5 KiB`

### 23.17 Original enormous payload note

- Avoid enormous network payloads
- Large network payloads cost users real money and are highly correlated with long load times. Learn how to reduce payload sizes. Unscored

URL / Transfer Size:

- `dinehome.no 1st party 8,878.1 KiB`
- `…cuisine/2025-03-11-67d0a765bdf7f.png (dhpadmin.dinehome.no) 1,634.9 KiB`
- `…media/footerBG.da97acc1.png (dinehome.no) 882.9 KiB`
- `…media/footerBG.da97acc1.png (dinehome.no) 882.9 KiB`
- `/static/workerWoman.svg (dinehome.no) 880.1 KiB`
- `/static/tabMen.svg (dinehome.no) 866.3 KiB`
- `/static/workerMen.svg (dinehome.no) 819.4 KiB`
- `…pages/_app-d3cffc68c5044e37.js (dinehome.no) 738.7 KiB`
- `…pages/_app-d3cffc68c5044e37.js (dinehome.no) 738.7 KiB`
- `…product/2025-10-08-68e64d89c75c2.png (dhpadmin.dinehome.no) 720.7 KiB`
- `…product/2025-10-08-68e652cb4e881.png (dhpadmin.dinehome.no) 713.6 KiB`

---

## 24. Conclusion

This document reformats the provided Dinehome performance and SEO/optimization findings into a complete document while preserving all original audit content. The findings clearly indicate that the biggest gains will come from:

- image optimization,
- LCP prioritization,
- JavaScript reduction,
- third-party deferral,
- cache improvement,
- and CLS stabilization.

The mobile responsive experience is the most urgent area for improvement, particularly due to the reported **34.1s LCP**, **18.8s Speed Index**, and **0.294 CLS**.
