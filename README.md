# Sheetal.net Website QA Inspection & UI Debugging Report

## Overview
Comprehensive Senior Frontend Developer & QA Engineer inspection of:
- **Target URL:** `https://sheetal.net/packers-and-movers-bangalore.php`
- **Pages Audited:** All 6 internal `sheetal.net` navigation pages across **Desktop (`1440x900`)** and **Mobile (`375x812`)** viewports (plus inventory of 1 external third-party link in `<nav>`).

## Key Audit Highlights
- **JavaScript & Assets:** `Uncaught ReferenceError: Validator is not defined` and `404 /fonts/fontname.woff2` across all 6 pages.
- **Navigation & Responsiveness:** Desktop `<nav>` wraps onto 2 rows at `1440x900`; mobile hamburger dropdown requires internal scrolling; `Packers Mumbai` highlights `Packers and Movers Bangalore` as active.
- **Mobile Image & Element Overlaps (`375x812`):** `business-directory.jpg` (`x: -295`), `advertise-here.jpg` (`x: -15`), and `contact-us.jpg` (`x: -103`) clip horizontally off-screen; fixed `"GET FREE QUOTE"` tab overlaps quote-form inputs, header text, and body copy.
- **Encoding, Contrast & Markup:** UTF-8 mojibake (`â€œ`, `â€“`, `â€™`), replacement character `` in `<title>`, `AdobeStock` watermark behind breadcrumb, red-on-blue caption contrast on Mumbai, dead `href="#"` Call CTAs, and `7` duplicate `<h1>Recent Review</h1>` headings on Delhi.

## Deliverables
- [`WEBSITE_DEBUGGING_REPORT.md`](./WEBSITE_DEBUGGING_REPORT.md) — Navigation inventory, site-wide & per-page bug tables, desktop/mobile test matrix, and screenshot evidence.
- [`CHANGES_SUMMARY.md`](./CHANGES_SUMMARY.md) — Target file map and ready-to-apply CSS, HTML, PHP, and JavaScript fixes.
- [`screenshots/bangalore_mobile_evidence.png`](./screenshots/bangalore_mobile_evidence.png) — Captured mobile inspection evidence.
