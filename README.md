# MaxSwipe 碌邊張 — Landing Page

Marketing landing page for **MaxSwipe 碌邊張** ("which HK credit card to swipe"), built for [maxswipe.cc](https://maxswipe.cc).

A single self-contained `index.html` (inline CSS / JS / SVG — no build step, no external requests) plus the Privacy Policy and Terms of Use pages it links to.

## Features
- Bilingual **English / 繁中** toggle and **light / dark** theme toggle (both persisted)
- App signature colours and system-font UI; CSS-built iPhone + Apple Watch mockups
- Official-style App Store & Google Play badges
- Privacy Policy / Terms of Use open as in-page popups

## Files
| File | Purpose |
|------|---------|
| `index.html` | The landing page (site root) |
| `privacy.html` | Privacy Policy (opens in a modal; also standalone) |
| `terms.html` | Terms of Use (opens in a modal; also standalone) |
| `icon.svg` / `icon.png` | App icon (favicon + apple-touch-icon) |

## Deploy
It's static — host the folder anywhere (GitHub Pages, Netlify, Cloudflare Pages, etc.); `index.html` is the entry point.

## Before going live
- Replace the placeholder `#` links in the `LINKS` block near the top of `index.html`'s `<script>` with the real **App Store**, **Google Play**, and social URLs.
- The Privacy / Terms pages are pending legal review.

Contact: info@maxswipe.cc
