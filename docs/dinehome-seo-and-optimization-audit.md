# Dinehome SEO and Optimization Audit

## Executive Summary

The audit indicates that Dinehome currently has significant performance bottlenecks on both desktop and mobile, with the most severe issues centered around Largest Contentful Paint, oversized image delivery, JavaScript execution cost, third-party script overhead, and network request chaining. Mobile responsiveness is impacted most heavily, with LCP reaching 34.1s and Speed Index reaching 18.8s.

The evidence in this document points to a small set of recurring root causes:

- Heavy image payloads from `dhpadmin.dinehome.no`
- Large JavaScript bundles, especially `_app` and index page assets
- Third-party overhead from Google Tag Manager, Google Maps, Google Sign-In, Firebase, and Google Analytics
- Long request chains during initial navigation
- Missing explicit image dimensions contributing to layout shift
- Opportunities to improve cache lifetimes, reduce unused CSS, and lower DOM and layout work

## Document Purpose

This document reformats the provided Dinehome website optimization findings into a structured report format without removing any original audit content.

## Scope

- Website Optimization checking
- Desktop and Mobile app

## Performance Snapshot

| Metric | Desktop | Mobile app responsive |
| --- | ---: | ---: |
| Performance | 36% | 32% |
| First Contentful Paint | 0.9s | 4.4s |
| Largest Contentful Paint | 9.1s | 34.1s |
| Total Blocking Time | 1180ms | 410ms |
| Cumulative Layout Shift | 0.029 | 0.294 |
| Speed Index | 7.1s | 18.8s |
| Render blocking requests | 40ms | 150ms |
| Image delivery opportunity | 9,033 KiB | 8,152 KiB |

## Priority Actions

Based on the supplied audit data, the highest-priority optimization areas are:

1. **Reduce large image payloads**
   - Several cuisine, product, logo, footer, and hero-related assets are disproportionately large.
   - The single biggest contributor in the report is image delivery, exceeding 9 MB on desktop.

2. **Improve LCP resource discovery and rendering**
   - The hero background is identified as the LCP element.
   - The report explicitly notes that `fetchpriority=high` should be applied and that resource load delay is the dominant part of the LCP timeline.

3. **Reduce JavaScript bundle cost**
   - `_app` and index bundles account for a large amount of execution time and unused JavaScript.
   - Main-thread work and total CPU time are heavily affected by script parsing, compilation, and evaluation.

4. **Defer or reduce third-party scripts**
   - Google Tag Manager, Google Maps, and Google Sign-In contribute materially to transfer size and main-thread work.
   - Network dependency chains show several third-party requests on the critical path.

5. **Improve CLS resilience**
   - Some images do not have explicit width and height.
   - A highlighted layout shift also points to above-the-fold content movement.

6. **Tighten caching and network strategy**
   - The report highlights cache lifetime opportunities and excessive preconnect usage.
   - The request chain also suggests several early API and analytics calls competing with render-critical work.

## Detailed Findings

### 1) Improve image delivery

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

### 2) Use efficient cache lifetimes

- Use efficient cache lifetimes (934 KiB Desktop)

| Origin / Asset | Cache TTL | Transfer Size |
| --- | --- | ---: |
| dinehome.no 1st party | Cache TTL | Transfer Size |
| …cuisine/2025-03-11-67d0a765bdf7f.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 1,635 KiB |
| …product/2025-10-08-68e64d89c75c2.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 721 KiB |
| …product/2025-10-08-68e652cb4e881.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 714 KiB |
| …cuisine/2025-03-12-67d144036b262.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 651 KiB |
| …cuisine/2025-03-11-67d0a651e8eb0.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 633 KiB |
| …cuisine/2025-03-11-67d0a651e8eb0.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 633 KiB |
| …cuisine/2025-03-12-67d140b9cf44c.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 575 KiB |
| …cuisine/2025-03-12-67d1403fb00fa.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 539 KiB |
| …cuisine/2025-03-12-67d13dc0bf97c.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 522 KiB |
| …cuisine/2025-03-12-67d143e14aa97.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 357 KiB |
| …react_restaurant_logos/2025-05-08-681c49df16972.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 308 KiB |
| …react_delivery_section_image/2025-03-08-67cc229774d9c.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 303 KiB |
| …product/2026-02-15-6991afcf0f1ff.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 179 KiB |
| …react_restaurant_section_image/2024-10-29-6721055b2ac30.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 165 KiB |
| …react_restaurant_logos/2025-03-30-67e9a5323ac1f.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 164 KiB |
| …react_restaurant_logos/2025-03-30-67e9a517c94dd.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 91 KiB |
| …react_restaurant_logos/2025-03-30-67e9a5b76d6f7.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 89 KiB |
| …react_restaurant_logos/2025-03-30-67e9a4ff1c2a8.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 89 KiB |
| …business/2024-09-03-66d76dc87c010.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 82 KiB |
| …business/2024-09-03-66d76dc87c010.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 82 KiB |
| …cuisine/2025-03-12-67d142ebc01b2.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 82 KiB |
| …cuisine/2025-03-12-67d142ebc01b2.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 82 KiB |
| …business/2024-09-03-66d76dc879321.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 79 KiB |
| …business/2024-09-03-66d76dc879321.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 79 KiB |
| …react_restaurant_logos/2025-03-30-67e9a580ea639.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 78 KiB |
| …react_restaurant_logos/2025-03-30-67e9a5575b9c4.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 77 KiB |
| …react_restaurant_logos/2025-03-30-67e9a4f79ad8c.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 63 KiB |
| …react_restaurant_logos/2025-03-30-67e9a5093e4d1.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 62 KiB |
| …react_restaurant_logos/2025-03-30-67e9a52074c3d.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 58 KiB |
| …react_restaurant_logos/2025-03-30-67e9a5a1f1346.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 51 KiB |
| …product/2025-12-01-692d55fb6638b.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 41 KiB |
| …react_restaurant_logos/2025-03-30-67e9a5ae7cd4d.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 39 KiB |
| …react_restaurant_logos/2025-03-30-67e9a53a91d69.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 37 KiB |
| …react_restaurant_logos/2025-03-30-67e9a576db781.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 37 KiB |
| …react_restaurant_logos/2025-03-30-67e9a099ecad5.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 36 KiB |
| …react_restaurant_logos/2025-03-30-67e9a529875b2.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 23 KiB |
| …react_restaurant_logos/2025-03-30-67e9a59409708.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 20 KiB |
| …react_restaurant_logos/2025-03-30-67e9a54d1eb9d.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 16 KiB |
| …react_restaurant_logos/2025-03-30-67e9a544b9821.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 13 KiB |
| …react_restaurant_logos/2025-05-08-681c49c4b3740.png (dhpadmin.dinehome.no) | 15d 10h 26m 40s | 8 KiB |

### 3) Forced reflow

Forced reflow occurs when JavaScript queries geometric properties (such as offsetWidth) after styles have been invalidated by a change to the DOM state. This can result in poor performance. Learn more about forced reflows and possible mitigations. Unscored

| Source | Total reflow time |
| --- | ---: |
| …pages/_app-d3cffc68c5044e37.js:151:2198628 (dinehome.no) | 80 ms |
| [unattributed] | 24 ms |
| …pages/_app-d3cffc68c5044e37.js:151:2198628 (dinehome.no) | 21 ms |
| …pages/_app-d3cffc68c5044e37.js:1:78820 (dinehome.no) | 17 ms |

### 4) LCP breakdown

Each subpart has specific improvement strategies. Ideally, most of the LCP time should be spent on loading the resources, not within delays. LCP Unscored

| Subpart | Duration |
| --- | ---: |
| Time to first byte | 0 ms |
| Resource load delay | 7,410 ms |
| Resource load duration | 230 ms |
| Element render delay | 690 ms |

Hero background

```html
<img alt="Hero background" sizes="50vw" srcset="/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=384&amp;q=75 384w, /_next/image…" src="https://dinehome.no/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=750&amp;q=75" decoding="async" data-nimg="fill" style="position: absolute; inset: 0px; box-sizing: border-box; padding: 0px;">
```

### 5) LCP Request Recovery

Optimize LCP by making the LCP image discoverable from the HTML immediately, and avoiding lazy-loading. LCP Unscored

- lazy load not applied
- fetchpriority=high should be applied
- Request is discoverable in initial document

Hero background

```html
<img alt="Hero background" sizes="50vw" srcset="/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=384&amp;q=75 384w, /_next/image…" src="https://dinehome.no/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=750&amp;q=75" decoding="async" data-nimg="fill" style="position: absolute; inset: 0px; box-sizing: border-box; padding: 0px;">
```

### 6) Network dependency tree

- Warnings: More than 4 preconnect connections were found. These should be used sparingly and only to the most important origins.
- Avoid chaining critical requests by reducing the length of chains, reducing the download size of resources, or deferring the download of unnecessary resources to improve page load. LCP Unscored
- Maximum critical path latency: 5,176 ms

#### Initial Navigation

- https://dinehome.no
-  - 5,125 ms, 16.88 KiB
- …dinehome-v2/installations (firebaseinstallations.googleapis.com)
-  - 1,080 ms, 0.95 KiB
- /g/collect?v=… (www.google-analytics.com)
-  - 1,078 ms, 0.78 KiB
- /g/collect?v=… (www.google-analytics.com)
-  - 5,089 ms, 0.00 KiB
- /g/collect?v=… (www.google.com)
-  - 5,090 ms, 0.00 KiB
- /l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31 (fonts.gstatic.com)
-  - 5,175 ms, 76.66 KiB
- …v31/iJWKBXyIf….woff2 (fonts.gstatic.com)
-  - 5,176 ms, 35.29 KiB
- /l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31 (fonts.gstatic.com)
-  - 349 ms, 76.66 KiB
- …v31/iJWKBXyIf….woff2 (fonts.gstatic.com)
-  - 344 ms, 35.29 KiB
- …guest/request (dhpadmin.dinehome.no)
-  - 5,087 ms, 0.00 KiB
- …cart/list?guest_id=null (dhpadmin.dinehome.no)
-  - 4,830 ms, 0.50 KiB
- …v1/config (dhpadmin.dinehome.no)
-  - 5,059 ms, 5.79 KiB
- …v1/react-landing-page (dhpadmin.dinehome.no)
-  - 5,087 ms, 0.00 KiB
- …cuisine/random (dhpadmin.dinehome.no)
-  - 4,708 ms, 1.09 KiB
- …products/random-popular (dhpadmin.dinehome.no)
-  - 5,089 ms, 0.00 KiB
- …1:992…:web:0aa31f6…/webConfig (firebase.googleapis.com)
-  - 613 ms, 0.69 KiB
- …v1/react-landing-page (dhpadmin.dinehome.no)
-  - 5,089 ms, 0.00 KiB

#### Preconnected origins

Preconnect hints help the browser establish a connection earlier in the page load, saving time when the first request for that origin is made. The following are the origins that the page preconnected to.

| Origin | Source |
| --- | --- |
| https://fonts.googleapis.com/ |  |
| https://fonts.gstatic.com/ |  |
| https://fonts.gstatic.com/ |  |
| https://fonts.googleapis.com/ | head > link `<link rel="preconnect" href="https://fonts.googleapis.com" crossorigin="anonymous">` |
| https://fonts.gstatic.com/ | head > link `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous">` |
| https://fonts.gstatic.com/ | head > link `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">` |

#### Preconnect candidates

- Add preconnect hints to your most important origins, but try to use no more than 4.
- No additional origins are good candidates for preconnecting

### 7) Legacy JavaScript

Legacy JavaScript (22 KiB)

Polyfills and transforms enable older browsers to use new JavaScript features. However, many aren't necessary for modern browsers. Consider modifying your JavaScript build process to not transpile Baseline features, unless you know you must support older browsers. Learn why most sites can deploy ES6+ code without transpiling. LCP FCP Unscored

| URL | Wasted bytes | Notes |
| --- | ---: | --- |
| dinehome.no 1st party | 22.0 KiB |  |
| …chunks/main-f725cdd634feee9a.js (dinehome.no) | 12.3 KiB |  |
| …chunks/main-f725cdd634feee9a.js:1:1254 (dinehome.no) |  | @babel/plugin-transform-classes |
| …chunks/main-f725cdd634feee9a.js:1:5365 (dinehome.no) |  | @babel/plugin-transform-spread |
| …chunks/main-f725cdd634feee9a.js:1:8759 (dinehome.no) |  | Array.prototype.flat |
| …chunks/main-f725cdd634feee9a.js:1:8872 (dinehome.no) |  | Array.prototype.flatMap |
| …chunks/main-f725cdd634feee9a.js:1:9256 (dinehome.no) |  | Object.fromEntries |
| …chunks/main-f725cdd634feee9a.js:1:8501 (dinehome.no) |  | String.prototype.trimEnd |
| …chunks/main-f725cdd634feee9a.js:1:8416 (dinehome.no) |  | String.prototype.trimStart |
| …pages/_app-d3cffc68c5044e37.js (dinehome.no) | 9.7 KiB |  |
| …pages/_app-d3cffc68c5044e37.js:151:1964920 (dinehome.no) |  | @babel/plugin-transform-classes |
| …pages/_app-d3cffc68c5044e37.js:151:426658 (dinehome.no) |  | @babel/plugin-transform-spread |
| …pages/_app-d3cffc68c5044e37.js:151:2336391 (dinehome.no) |  | Array.prototype.filter |
| …pages/_app-d3cffc68c5044e37.js:151:2337758 (dinehome.no) |  | Object.assign |

### 8) Layout shift culprits

Layout shifts occur when elements move absent any user interaction. Investigate the causes of layout shifts, such as elements being added, removed, or their fonts changing as the page loads. CLS Unscored

| Element | Layout shift score |
| --- | ---: |
| Total | 0.029 |
| Always Warm Food Over 60°C Fresh Lower Fees More Left For The Restaurant Fr… `<div class="MuiContainer-root MuiContainer-maxWidthLg mui-style-159cdno">` | 0.029 |

### 9) Optimize DOM size

A large DOM can increase the duration of style calculations and layout reflows, impacting page responsiveness. A large DOM will also increase memory usage. Learn how to avoid an excessive DOM size. Unscored

| Statistic | Element | Value |
| --- | --- | --- |
| Total elements |  | 616 |
| DOM depth | `div.MuiInputBase-root > button.MuiButtonBase-root > svg.MuiSvgIcon-root > path` `<path d="M12 8c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4m8.94 3c-.46-4.17…">` | 17 |
| Most children | `div.MuiBox-root > div.slick-slider > div.slick-list > div.slick-track` `<div class="slick-track" style="opacity: 1; transform: translate3d(-5352px, 0px, 0px); width: 10258px;">` | 46 |

### 10) 3rd parties

3rd party code can significantly impact load performance. Reduce and defer loading of 3rd party code to prioritize your page's content. Unscored

| 3rd party | Type | Transfer size | Main thread time |
| --- | --- | ---: | ---: |
| Google Tag Manager | tag-manager | 282 KiB | 343 ms |
| /gtag/js?l=dataLayer&id=G-P1HD93BC00 (www.googletagmanager.com) |  | 282 KiB | 343 ms |
| Google Maps | utility | 373 KiB | 283 ms |
| …9c/main.js (maps.googleapis.com) |  | 167 KiB | 141 ms |
| …9c/common.js (maps.googleapis.com) |  | 75 KiB | 77 ms |
| …9c/util.js (maps.googleapis.com) |  | 71 KiB | 38 ms |
| …9c/map.js (maps.googleapis.com) |  | 52 KiB | 21 ms |
| …api/js?libraries=… (maps.googleapis.com) |  | 6 KiB | 5 ms |
| …mapsjs/gen_204?csp_test=true (maps.googleapis.com) |  | 1 KiB | 0 ms |
| Other Google APIs/SDKs | utility | 96 KiB | 46 ms |
| /gsi/client (accounts.google.com) |  | 96 KiB | 46 ms |
| Google Fonts | cdn | 225 KiB | 0 ms |
| /l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31 (fonts.gstatic.com) |  | 153 KiB | 0 ms |
| …v31/iJWKBXyIf….woff2 (fonts.gstatic.com) |  | 71 KiB | 0 ms |
| /css2?family=Signika+Negative:wght@400;600;700&display=swap (fonts.googleapis.com) |  | 1 KiB | 0 ms |
| Firebase | utility | 2 KiB | 0 ms |
| …1:992…:web:0aa31f6…/webConfig (firebase.googleapis.com) |  | 1 KiB | 0 ms |
| …dinehome-v2/installations (firebaseinstallations.googleapis.com) |  | 1 KiB | 0 ms |
| Google Analytics | analytics | 2 KiB | 0 ms |
| /g/collect?v=… (www.google-analytics.com) |  | 1 KiB | 0 ms |
| /g/collect?v=… (www.google-analytics.com) |  | 1 KiB | 0 ms |

These insights are also available in the Chrome DevTools Performance Panel - record a trace to view more detailed information.

### 11) Reduce JavaScript execution time

- Reduce JavaScript execution time (3.5s)
- Consider reducing the time spent parsing, compiling, and executing JS. You may find delivering smaller JS payloads helps with this. Learn how to reduce Javascript execution time. TBT Unscored

| URL | Total CPU Time | Script Evaluation | Script Parse |
| --- | ---: | ---: | ---: |
| dinehome.no 1st party | 6,967 ms | 2,152 ms | 651 ms |
| https://dinehome.no | 3,734 ms | 3 ms | 0 ms |
| …pages/_app-d3cffc68c5044e37.js (dinehome.no) | 1,572 ms | 842 ms | 577 ms |
| …pages/index-73915a4a0340995a.js (dinehome.no) | 944 ms | 812 ms | 1 ms |
| …chunks/9160.a7b2c9ce8238c894.js (dinehome.no) | 498 ms | 425 ms | 5 ms |
| …chunks/framework-3dd0632da82b5311.js (dinehome.no) | 127 ms | 35 ms | 40 ms |
| …chunks/main-f725cdd634feee9a.js (dinehome.no) | 92 ms | 35 ms | 28 ms |
| Unattributable | 479 ms | 19 ms | 0 ms |
| Unattributable | 479 ms | 19 ms | 0 ms |
| Google Maps utility | 466 ms | 157 ms | 123 ms |
| …9c/util.js (maps.googleapis.com) | 220 ms | 15 ms | 26 ms |
| …9c/main.js (maps.googleapis.com) | 168 ms | 94 ms | 68 ms |
| …9c/common.js (maps.googleapis.com) | 78 ms | 48 ms | 29 ms |
| Google Tag Manager tag-manager | 347 ms | 237 ms | 107 ms |
| /gtag/js?l=dataLayer&id=G-P1HD93BC00 (www.googletagmanager.com) | 347 ms | 237 ms | 107 ms |
| Other Google APIs/SDKs utility | 83 ms | 26 ms | 57 ms |
| /gsi/client (accounts.google.com) | 83 ms | 26 ms | 57 ms |

### 12) Minimize main-thread work

- Minimize main-thread work (8.4s)
- Consider reducing the time spent parsing, compiling and executing JS. You may find delivering smaller JS payloads helps with this. Learn how to minimize main-thread work. TBT Unscored

| Category | Time Spent |
| --- | ---: |
| Script Evaluation | 2,606 ms |
| Style & Layout | 2,147 ms |
| Other | 1,777 ms |
| Script Parsing & Compilation | 967 ms |
| Rendering | 536 ms |
| Garbage Collection | 346 ms |
| Parse HTML & CSS | 15 ms |

### 13) Reduce unused JavaScript

- Reduce unused JavaScript (1,405 KiB Desktop)

Reduce unused JavaScript and defer loading scripts until they are required to decrease bytes consumed by network activity. Learn how to reduce unused JavaScript. LCP FCP Unscored

- Use Webpack Bundle Analyzer to detect unused JavaScript code. Learn more
- If you are not server-side rendering, split your JavaScript bundles with React.lazy(). Otherwise, code-split using a third-party library such as loadable-components.

| URL | Transfer Size | Est Savings |
| --- | ---: | ---: |
| dinehome.no 1st party | 1,512.1 KiB | 891.2 KiB |
| …pages/_app-d3cffc68c5044e37.js (dinehome.no) | 738.2 KiB | 440.9 KiB |
| …pages/_app-d3cffc68c5044e37.js (dinehome.no) | 738.2 KiB | 430.1 KiB |
| …chunks/main-f725cdd634feee9a.js (dinehome.no) | 35.6 KiB | 20.2 KiB |
| Google Maps utility | 359.2 KiB | 234.1 KiB |
| …9c/main.js (maps.googleapis.com) | 82.7 KiB | 54.0 KiB |
| …9c/main.js (maps.googleapis.com) | 82.7 KiB | 53.9 KiB |
| …9c/common.js (maps.googleapis.com) | 36.8 KiB | 27.3 KiB |
| …9c/common.js (maps.googleapis.com) | 36.8 KiB | 27.0 KiB |
| …9c/util.js (maps.googleapis.com) | 69.6 KiB | 26.3 KiB |
| …9c/map.js (maps.googleapis.com) | 25.3 KiB | 22.8 KiB |
| …9c/map.js (maps.googleapis.com) | 25.3 KiB | 22.8 KiB |
| Other Google APIs/SDKs | 190.2 KiB | 159.3 KiB |
| /gsi/client (accounts.google.com) | 95.1 KiB | 79.9 KiB |
| /gsi/client (accounts.google.com) | 95.1 KiB | 79.3 KiB |
| Google Tag Manager | 280.5 KiB | 120.3 KiB |
| /gtag/js?l=dataLayer&id=G-P1HD93BC00 (www.googletagmanager.com) | 140.3 KiB | 60.2 KiB |
| /gtag/js?l=dataLayer&id=G-P1HD93BC00 (www.googletagmanager.com) | 140.3 KiB | 60.1 KiB |

### 14) Image elements do not have explicit width and height

- Image elements do not have explicit width and height
- Set an explicit width and height on image elements to reduce layout shifts and improve CLS. Learn how to set image dimensions. CLS Unscored
- Use the next/image component to make sure images are always sized appropriately. Learn more.

| URL / Element | Asset |
| --- | --- |
| dinehome.no 1st party |  |
| logo `<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…" alt="logo">` | …business/2024-09-03-66d76dc87c010.png (dhpadmin.dinehome.no) |
| logo `<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…" alt="logo">` | …business/2024-09-03-66d76dc879321.png (dhpadmin.dinehome.no) |
| `div.MuiStack-root > button.MuiButtonBase-root > div.MuiStack-root > img` `<img width="20px" src="/_next/static/media/us.b358a5c6.svg">` | …media/us.b358a5c6.svg (dinehome.no) |

### 15) Reduce unused CSS

- Reduce unused CSS (12 KiB)

Reduce unused rules from stylesheets and defer CSS not used for above-the-fold content to decrease bytes consumed by network activity. Learn how to reduce unused CSS. LCP FCP Unscored

- Consider setting up PurgeCSS in Next.js configuration to remove unused rules from stylesheets. Learn more.

| URL / CSS block | Transfer Size | Est Savings |
| --- | ---: | ---: |
| `.mui-style-1jnwjiq { top: 0px; animation: 0.4s ease 0s 1 normal none running fadeInDown; … } …` | 16.9 KiB | 11.5 KiB |

### 16) Avoid enormous network payloads

- Avoid enormous network payloads

Large network payloads cost users real money and are highly correlated with long load times. Learn how to reduce payload sizes. Unscored

| URL | Transfer Size |
| --- | ---: |
| dinehome.no 1st party | 8,878.1 KiB |
| …cuisine/2025-03-11-67d0a765bdf7f.png (dhpadmin.dinehome.no) | 1,634.9 KiB |
| …media/footerBG.da97acc1.png (dinehome.no) | 882.9 KiB |
| …media/footerBG.da97acc1.png (dinehome.no) | 882.9 KiB |
| /static/workerWoman.svg (dinehome.no) | 880.1 KiB |
| /static/tabMen.svg (dinehome.no) | 866.3 KiB |
| /static/workerMen.svg (dinehome.no) | 819.4 KiB |
| …pages/_app-d3cffc68c5044e37.js (dinehome.no) | 738.7 KiB |
| …pages/_app-d3cffc68c5044e37.js (dinehome.no) | 738.7 KiB |
| …product/2025-10-08-68e64d89c75c2.png (dhpadmin.dinehome.no) | 720.7 KiB |
| …product/2025-10-08-68e652cb4e881.png (dhpadmin.dinehome.no) | 713.6 KiB |

## Verbatim Source Notes

The following section preserves the original source wording and ordering exactly as provided:

```text
Dinehome SEO and optimization
Website Optimization checking.

Desktop and Mobile app.
•	Performance (36% Desktop) (32% mobile App responsive)
•	First Contentfull paint (0.9s desktop) (4.4s mobile app)
•	Largest Contentfull Paint (9.1s Desktop) (34.1s mobile app)
•	Total Blocking Time (1180ms desktop) (410ms mobile app)
•	Cumulative Layout Shift (0.029 Desktop) (0.294 mobile app)
•	Speed Index (7.1s Desktop) (18.8s mobile app)
•	Render blocking requests (40ms Desktop) (150ms mobile app)
•	Improve Image delivery (9,033 KiB Desktop) (8,152 KiB mobile app)

•	Improve image delivery (of9,033 KiB)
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


•	Use efficient cache lifetimes (934 KiB Desktop)

dinehome.no
 1st party	Cache TTL	Transfer Size
…cuisine/2025-03-11-67d0a765bdf7f.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	1,635 KiB
…product/2025-10-08-68e64d89c75c2.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	721 KiB
…product/2025-10-08-68e652cb4e881.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	714 KiB
…cuisine/2025-03-12-67d144036b262.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	651 KiB
…cuisine/2025-03-11-67d0a651e8eb0.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	633 KiB
…cuisine/2025-03-11-67d0a651e8eb0.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	633 KiB
…cuisine/2025-03-12-67d140b9cf44c.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	575 KiB
…cuisine/2025-03-12-67d1403fb00fa.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	539 KiB
…cuisine/2025-03-12-67d13dc0bf97c.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	522 KiB
…cuisine/2025-03-12-67d143e14aa97.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	357 KiB
…react_restaurant_logos/2025-05-08-681c49df16972.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	308 KiB
…react_delivery_section_image/2025-03-08-67cc229774d9c.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	303 KiB
…product/2026-02-15-6991afcf0f1ff.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	179 KiB
…react_restaurant_section_image/2024-10-29-6721055b2ac30.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	165 KiB
…react_restaurant_logos/2025-03-30-67e9a5323ac1f.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	164 KiB
…react_restaurant_logos/2025-03-30-67e9a517c94dd.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	91 KiB
…react_restaurant_logos/2025-03-30-67e9a5b76d6f7.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	89 KiB
…react_restaurant_logos/2025-03-30-67e9a4ff1c2a8.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	89 KiB
…business/2024-09-03-66d76dc87c010.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	82 KiB
…business/2024-09-03-66d76dc87c010.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	82 KiB
…cuisine/2025-03-12-67d142ebc01b2.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	82 KiB
…cuisine/2025-03-12-67d142ebc01b2.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	82 KiB
…business/2024-09-03-66d76dc879321.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	79 KiB
…business/2024-09-03-66d76dc879321.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	79 KiB
…react_restaurant_logos/2025-03-30-67e9a580ea639.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	78 KiB
…react_restaurant_logos/2025-03-30-67e9a5575b9c4.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	77 KiB
…react_restaurant_logos/2025-03-30-67e9a4f79ad8c.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	63 KiB
…react_restaurant_logos/2025-03-30-67e9a5093e4d1.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	62 KiB
…react_restaurant_logos/2025-03-30-67e9a52074c3d.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	58 KiB
…react_restaurant_logos/2025-03-30-67e9a5a1f1346.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	51 KiB
…product/2025-12-01-692d55fb6638b.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	41 KiB
…react_restaurant_logos/2025-03-30-67e9a5ae7cd4d.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	39 KiB
…react_restaurant_logos/2025-03-30-67e9a53a91d69.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	37 KiB
…react_restaurant_logos/2025-03-30-67e9a576db781.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	37 KiB
…react_restaurant_logos/2025-03-30-67e9a099ecad5.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	36 KiB
…react_restaurant_logos/2025-03-30-67e9a529875b2.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	23 KiB
…react_restaurant_logos/2025-03-30-67e9a59409708.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	20 KiB
…react_restaurant_logos/2025-03-30-67e9a54d1eb9d.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	16 KiB
…react_restaurant_logos/2025-03-30-67e9a544b9821.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	13 KiB
…react_restaurant_logos/2025-05-08-681c49c4b3740.png
(dhpadmin.dinehome.no)	15d 10h 26m 40s	8 KiB

•	Forced reflow
A forced reflow occurs when JavaScript queries geometric properties (such as offsetWidth) after styles have been invalidated by a change to the DOM state. This can result in poor performance. Learn more about forced reflows and possible mitigations.Unscored
Source	Total reflow time
…pages/_app-d3cffc68c5044e37.js:151:2198628  (dinehome.no)	80 ms
[unattributed]	24 ms
…pages/_app-d3cffc68c5044e37.js:151:2198628   (dinehome.no)	21 ms
…pages/_app-d3cffc68c5044e37.js:1:78820            (dinehome.no)	17 ms


•	LCP breakdown
Each subpart has specific improvement strategies. Ideally, most of the LCP time should be spent on loading the resources, not within delays.LCPUnscored
Subpart	Duration
Time to first byte	0 ms
Resource load delay	7,410 ms
Resource load duration	230 ms
Element render delay	690 ms
Hero background
<img alt="Hero background" sizes="50vw" srcset="/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=384&amp;q=75 384w, /_next/image…" src="https://dinehome.no/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=750&amp;q=75" decoding="async" data-nimg="fill" style="position: absolute; inset: 0px; box-sizing: border-box; padding: 0px;">

•	LCP Request Recovery
Optimize LCP by making the LCP image discoverable from the HTML immediately, and avoiding lazy-loadingLCPUnscored
•	lazy load not applied
•	fetchpriority=high should be applied
•	Request is discoverable in initial document
Hero background
<img alt="Hero background" sizes="50vw" srcset="/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=384&amp;q=75 384w, /_next/image…" src="https://dinehome.no/_next/image?url=%2Fstatic%2Fherosection.svg&amp;w=750&amp;q=75" decoding="async" data-nimg="fill" style="position: absolute; inset: 0px; box-sizing: border-box; padding: 0px;">

•	Network dependency tree
•	Warnings: More than 4 preconnect connections were found. These should be used sparingly and only to the most important origins.
•	Avoid chaining critical requests by reducing the length of chains, reducing the download size of resources, or deferring the download of unnecessary resources to improve page load.LCPUnscored
•	Maximum critical path latency: 5,176 ms
•	Initial Navigation
•	https://dinehome.no
•	 - 5,125 ms, 16.88 KiB
•	…dinehome-v2/installations
•	(firebaseinstallations.googleapis.com)
•	 - 1,080 ms, 0.95 KiB
•	/g/collect?v=…
•	(www.google-analytics.com)
•	 - 1,078 ms, 0.78 KiB
•	/g/collect?v=…
•	(www.google-analytics.com)
•	 - 5,089 ms, 0.00 KiB
•	/g/collect?v=…
•	(www.google.com)
•	 - 5,090 ms, 0.00 KiB
•	/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31
•	(fonts.gstatic.com)
•	 - 5,175 ms, 76.66 KiB
•	…v31/iJWKBXyIf….woff2
•	(fonts.gstatic.com)
•	 - 5,176 ms, 35.29 KiB
•	/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31
•	(fonts.gstatic.com)
•	 - 349 ms, 76.66 KiB
•	…v31/iJWKBXyIf….woff2
•	(fonts.gstatic.com)
•	 - 344 ms, 35.29 KiB
•	…guest/request
•	(dhpadmin.dinehome.no)
•	 - 5,087 ms, 0.00 KiB
•	…cart/list?guest_id=null
•	(dhpadmin.dinehome.no)
•	 - 4,830 ms, 0.50 KiB
•	…v1/config
•	(dhpadmin.dinehome.no)
•	 - 5,059 ms, 5.79 KiB
•	…v1/react-landing-page
•	(dhpadmin.dinehome.no)
•	 - 5,087 ms, 0.00 KiB
•	…cuisine/random
•	(dhpadmin.dinehome.no)
•	 - 4,708 ms, 1.09 KiB
•	…products/random-popular
•	(dhpadmin.dinehome.no)
•	 - 5,089 ms, 0.00 KiB
•	…1:992…:web:0aa31f6…/webConfig
•	(firebase.googleapis.com)
•	 - 613 ms, 0.69 KiB
•	…v1/react-landing-page
•	(dhpadmin.dinehome.no)
•	 - 5,089 ms, 0.00 KiB
•	Preconnected origins
•	preconnect hints help the browser establish a connection earlier in the page load, saving time when the first request for that origin is made. The following are the origins that the page preconnected to.
Origin	Source
https://fonts.googleapis.com/	
https://fonts.gstatic.com/	
https://fonts.gstatic.com/	
https://fonts.googleapis.com/	head > link
<link rel="preconnect" href="https://fonts.googleapis.com" crossorigin="anonymous">
https://fonts.gstatic.com/	head > link
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous">
https://fonts.gstatic.com/	head > link
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
•	Preconnect candidates
•	Add preconnect hints to your most important origins, but try to use no more than 4.
•	No additional origins are good candidates for preconnecting

•	Legacy JavaScript (22 KiB)

Polyfills and transforms enable older browsers to use new JavaScript features. However, many aren't necessary for modern browsers. Consider modifying your JavaScript build process to not transpile Baseline features, unless you know you must support older browsers. Learn why most sites can deploy ES6+ code without transpilingLCPFCPUnscored
URL		Wasted bytes
dinehome.no
 1st party		22.0 KiB
…chunks/main-f725cdd634feee9a.js
(dinehome.no)		12.3 KiB
…chunks/main-f725cdd634feee9a.js:1:1254
(dinehome.no)	@babel/plugin-transform-classes	
…chunks/main-f725cdd634feee9a.js:1:5365
(dinehome.no)	@babel/plugin-transform-spread	
…chunks/main-f725cdd634feee9a.js:1:8759
(dinehome.no)	Array.prototype.flat	
…chunks/main-f725cdd634feee9a.js:1:8872
(dinehome.no)	Array.prototype.flatMap	
…chunks/main-f725cdd634feee9a.js:1:9256
(dinehome.no)	Object.fromEntries	
…chunks/main-f725cdd634feee9a.js:1:8501
(dinehome.no)	String.prototype.trimEnd	
…chunks/main-f725cdd634feee9a.js:1:8416
(dinehome.no)	String.prototype.trimStart	
…pages/_app-d3cffc68c5044e37.js
(dinehome.no)		9.7 KiB
…pages/_app-d3cffc68c5044e37.js:151:1964920
(dinehome.no)	@babel/plugin-transform-classes	
…pages/_app-d3cffc68c5044e37.js:151:426658
(dinehome.no)	@babel/plugin-transform-spread	
…pages/_app-d3cffc68c5044e37.js:151:2336391
(dinehome.no)	Array.prototype.filter	
…pages/_app-d3cffc68c5044e37.js:151:2337758
(dinehome.no)	Object.assign	
Layout shift culprits
Layout shifts occur when elements move absent any user interaction. Investigate the causes of layout shifts, such as elements being added, removed, or their fonts changing as the page loads.CLSUnscored
Element	Layout shift score
Total	0.029
Always Warm Food Over 60°C Fresh Lower Fees More Left For The Restaurant Fr…
<div class="MuiContainer-root MuiContainer-maxWidthLg mui-style-159cdno">	0.029
Optimize DOM size
A large DOM can increase the duration of style calculations and layout reflows, impacting page responsiveness. A large DOM will also increase memory usage. Learn how to avoid an excessive DOM size.Unscored
Statistic	Element	Value
Total elements		616
DOM depth	div.MuiInputBase-root > button.MuiButtonBase-root > svg.MuiSvgIcon-root > path
<path d="M12 8c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4m8.94 3c-.46-4.17…">	17
Most children	div.MuiBox-root > div.slick-slider > div.slick-list > div.slick-track
<div class="slick-track" style="opacity: 1; transform: translate3d(-5352px, 0px, 0px); width: 10258px;">	46
3rd parties
3rd party code can significantly impact load performance. Reduce and defer loading of 3rd party code to prioritize your page's content.Unscored
3rd party	Transfer size	Main thread time
Google Tag Manager
 tag-manager 	282 KiB	343 ms
/gtag/js?l=dataLayer&id=G-P1HD93BC00
(www.googletagmanager.com)	282 KiB	343 ms
Google Maps
 utility 	373 KiB	283 ms
…9c/main.js
(maps.googleapis.com)	167 KiB	141 ms
…9c/common.js
(maps.googleapis.com)	75 KiB	77 ms
…9c/util.js
(maps.googleapis.com)	71 KiB	38 ms
…9c/map.js
(maps.googleapis.com)	52 KiB	21 ms
…api/js?libraries=…
(maps.googleapis.com)	6 KiB	5 ms
…mapsjs/gen_204?csp_test=true
(maps.googleapis.com)	1 KiB	0 ms
Other Google APIs/SDKs
 utility 	96 KiB	46 ms
/gsi/client
(accounts.google.com)	96 KiB	46 ms
Google Fonts
 cdn 	225 KiB	0 ms
/l/font?kit=iJWZBXyIf…&skey=cee854e66788286d&v=v31
(fonts.gstatic.com)	153 KiB	0 ms
…v31/iJWKBXyIf….woff2
(fonts.gstatic.com)	71 KiB	0 ms
/css2?family=Signika+Negative:wght@400;600;700&display=swap
(fonts.googleapis.com)	1 KiB	0 ms
Firebase
 utility 	2 KiB	0 ms
…1:992…:web:0aa31f6…/webConfig
(firebase.googleapis.com)	1 KiB	0 ms
…dinehome-v2/installations
(firebaseinstallations.googleapis.com)	1 KiB	0 ms
Google Analytics
 analytics 	2 KiB	0 ms
/g/collect?v=…
(www.google-analytics.com)	1 KiB	0 ms
/g/collect?v=…
(www.google-analytics.com)	1 KiB	0 ms
These insights are also available in the Chrome DevTools Performance Panel - record a trace to view more detailed information.


•	Reduce JavaScript execution time (3.5s)
•	Consider reducing the time spent parsing, compiling, and executing JS. You may find delivering smaller JS payloads helps with this. Learn how to reduce Javascript execution time.TBTUnscored
URL	Total CPU Time	Script Evaluation	Script Parse
dinehome.no
 1st party	6,967 ms	2,152 ms	651 ms
https://dinehome.no
3,734 ms	3 ms	0 ms
…pages/_app-d3cffc68c5044e37.js
(dinehome.no)	1,572 ms	842 ms	577 ms
…pages/index-73915a4a0340995a.js
(dinehome.no)	944 ms	812 ms	1 ms
…chunks/9160.a7b2c9ce8238c894.js
(dinehome.no)	498 ms	425 ms	5 ms
…chunks/framework-3dd0632da82b5311.js
(dinehome.no)	127 ms	35 ms	40 ms
…chunks/main-f725cdd634feee9a.js
(dinehome.no)	92 ms	35 ms	28 ms
Unattributable	479 ms	19 ms	0 ms
Unattributable	479 ms	19 ms	0 ms
Google Maps
 utility 	466 ms	157 ms	123 ms
…9c/util.js
(maps.googleapis.com)	220 ms	15 ms	26 ms
…9c/main.js
(maps.googleapis.com)	168 ms	94 ms	68 ms
…9c/common.js
(maps.googleapis.com)	78 ms	48 ms	29 ms
Google Tag Manager
 tag-manager 	347 ms	237 ms	107 ms
/gtag/js?l=dataLayer&id=G-P1HD93BC00
(www.googletagmanager.com)	347 ms	237 ms	107 ms
Other Google APIs/SDKs
 utility 	83 ms	26 ms	57 ms
/gsi/client
(accounts.google.com)	83 ms	26 ms	57 ms



•	Minimize main-thread work (8.4s)
•	Consider reducing the time spent parsing, compiling and executing JS. You may find delivering smaller JS payloads helps with this. Learn how to minimize main-thread workTBTUnscored
Category	Time Spent
Script Evaluation	2,606 ms
Style & Layout	2,147 ms
Other	1,777 ms
Script Parsing & Compilation	967 ms
Rendering	536 ms
Garbage Collection	346 ms
Parse HTML & CSS	15 ms


•	Reduce unused JavaScript (1,405 KiB Desktop)
Reduce unused JavaScript and defer loading scripts until they are required to decrease bytes consumed by network activity. Learn how to reduce unused JavaScript.LCPFCPUnscored
 Use Webpack Bundle Analyzer to detect unused JavaScript code. Learn more
 If you are not server-side rendering, split your JavaScript bundles with React.lazy(). Otherwise, code-split using a third-party library such as loadable-components.
URL	Transfer Size	Est Savings
dinehome.no
 1st party	1,512.1 KiB	891.2 KiB
…pages/_app-d3cffc68c5044e37.js
(dinehome.no)	738.2 KiB	440.9 KiB
…pages/_app-d3cffc68c5044e37.js
(dinehome.no)	738.2 KiB	430.1 KiB
…chunks/main-f725cdd634feee9a.js
(dinehome.no)	35.6 KiB	20.2 KiB
Google Maps
 utility 	359.2 KiB	234.1 KiB
…9c/main.js
(maps.googleapis.com)	82.7 KiB	54.0 KiB
…9c/main.js
(maps.googleapis.com)	82.7 KiB	53.9 KiB
…9c/common.js
(maps.googleapis.com)	36.8 KiB	27.3 KiB
…9c/common.js
(maps.googleapis.com)	36.8 KiB	27.0 KiB
…9c/util.js
(maps.googleapis.com)	69.6 KiB	26.3 KiB
…9c/map.js
(maps.googleapis.com)	25.3 KiB	22.8 KiB
…9c/map.js
(maps.googleapis.com)	25.3 KiB	22.8 KiB
Other Google APIs/SDKs
 utility 	190.2 KiB	159.3 KiB
/gsi/client
(accounts.google.com)	95.1 KiB	79.9 KiB
/gsi/client
(accounts.google.com)	95.1 KiB	79.3 KiB
Google Tag Manager
 tag-manager 	280.5 KiB	120.3 KiB
/gtag/js?l=dataLayer&id=G-P1HD93BC00
(www.googletagmanager.com)	140.3 KiB	60.2 KiB
/gtag/js?l=dataLayer&id=G-P1HD93BC00
(www.googletagmanager.com)	140.3 KiB	60.1 KiB


•	Image elements do not have explicit width and height
•	Set an explicit width and height on image elements to reduce layout shifts and improve CLS. Learn how to set image dimensionsCLSUnscored
•	 Use the next/image component to make sure images are always sized appropriately. Learn more.
	URL
dinehome.no
 1st party	
logo
<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…" alt="logo">	…business/2024-09-03-66d76dc87c010.png
(dhpadmin.dinehome.no)
logo
<img src="https://dhpadmin.dinehome.no/storage/app/public/business/2024-09-03-66d76d…" alt="logo">	…business/2024-09-03-66d76dc879321.png
(dhpadmin.dinehome.no)
div.MuiStack-root > button.MuiButtonBase-root > div.MuiStack-root > img
<img width="20px" src="/_next/static/media/us.b358a5c6.svg">	…media/us.b358a5c6.svg
(dinehome.no)


•	Reduce unused CSS (12 KiB)
Reduce unused rules from stylesheets and defer CSS not used for above-the-fold content to decrease bytes consumed by network activity. Learn how to reduce unused CSS.LCPFCPUnscored
 Consider setting up PurgeCSS in Next.js configuration to remove unused rules from stylesheets. Learn more.
URL	Transfer Size	Est Savings
.mui-style-1jnwjiq { top: 0px; animation: 0.4s ease 0s 1 normal none running fadeInDown; … } …	16.9 KiB	11.5 KiB


•	Avoid enormous network payloads
Large network payloads cost users real money and are highly correlated with long load times. Learn how to reduce payload sizes.Unscored
URL	Transfer Size
dinehome.no
 1st party	8,878.1 KiB
…cuisine/2025-03-11-67d0a765bdf7f.png
(dhpadmin.dinehome.no)	1,634.9 KiB
…media/footerBG.da97acc1.png
(dinehome.no)	882.9 KiB
…media/footerBG.da97acc1.png
(dinehome.no)	882.9 KiB
/static/workerWoman.svg
(dinehome.no)	880.1 KiB
/static/tabMen.svg
(dinehome.no)	866.3 KiB
/static/workerMen.svg
(dinehome.no)	819.4 KiB
…pages/_app-d3cffc68c5044e37.js
(dinehome.no)	738.7 KiB
…pages/_app-d3cffc68c5044e37.js
(dinehome.no)	738.7 KiB
…product/2025-10-08-68e64d89c75c2.png
(dhpadmin.dinehome.no)	720.7 KiB
…product/2025-10-08-68e652cb4e881.png
(dhpadmin.dinehome.no)	713.6 KiB
```
