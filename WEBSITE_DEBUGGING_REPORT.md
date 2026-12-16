# Website Debugging & QA Inspection Report

**Target Website:** `https://sheetal.net/packers-and-movers-bangalore.php`  
**Inspection Date:** 2026-12-16  
**Viewports Tested:** Desktop (`1440x900`) and Mobile (`375x812`)  
**Scope & Authorization Notice:** No authorized local or server source code was provided for `sheetal.net`, and no unauthorized modification of the live third-party server was attempted. Accordingly, all findings below reflect verified live-browser inspection across desktop and mobile viewports, followed by concrete code-level remediation proposals. Post-fix testing and a ZIP archive of corrected source files are not applicable because writable source files are unavailable.

---

## 1. Navigation Inventory (All Pages Found in `<nav>`)

Inspecting `<nav>` on desktop (`1440x900`) and opening the mobile hamburger menu (`375x812`) revealed **7 navigation links** in total (**6 internal pages on `sheetal.net`** plus **1 external third-party link**), alongside an invisible empty `<a href="">` element inside `<nav>`:

| # | Navigation Label | Exact URL | Host / Scope | Inspected? |
|---|---|---|---|---|
| 1 | **HOME** | `https://sheetal.net/` (`href="https://sheetal.net"`) | `sheetal.net` | Yes (`200 OK`) |
| 2 | **PACKERS AND MOVERS BANGALORE** *(starting URL)* | `https://sheetal.net/packers-and-movers-bangalore.php` | `sheetal.net` | Yes (`200 OK`) |
| 3 | **PACKERS MOVERS DELHI** | `https://sheetal.net/Best-Packers-Movers.php` | `sheetal.net` | Yes (`200 OK`) |
| 4 | **ADVERTISE WITH US** | `https://sheetal.net/advertise-with-us.php` | `sheetal.net` | Yes (`200 OK`) |
| 5 | **PACKERS MUMBAI** | `https://sheetal.net/packers-movers.php` | `sheetal.net` | Yes (`200 OK`) |
| 6 | **SKYWING CARGO SINCE 1999 PACKERS & MOVERS HYDERABAD** | `https://www.skywingcargopackers.in/packer-movers-hyderabad.php` | External (`skywingcargopackers.in`) | Skipped (third-party external domain) |
| 7 | **CONTACT US** | `https://sheetal.net/contactus.php` | `sheetal.net` | Yes (`200 OK`) |

*Additional mobile nav observation:* When expanded at `375x812`, the hamburger menu bar renders an extra `Menu` link pointing to `https://sheetal.net/` next to the toggle button, and renders `7` hidden empty `<a href="">` anchors in the mobile DOM.

---

## 2. Site-Wide Defects (Observed Across All 6 `sheetal.net` Pages)

| ID | Category | Affected Scope | Observed Issue & Evidence | Proposed Correction |
|---|---|---|---|---|
| **SW-01** | JavaScript / Functionality | All 6 `sheetal.net` pages | Console error on every page load: `Uncaught ReferenceError: Validator is not defined` (Bangalore `:749`, Home `:688`, Delhi `:709`, Advertise `:535`, Mumbai `:683`, Contact `:528`). Inline quote-form validation script fails because `gen_validatorv4.js` (or equivalent `Validator` library) is missing or fails to load before inline execution. | Include the `Validator` library synchronously (or `defer` + `DOMContentLoaded` wrapper) before instantiating `new Validator(...)`, or replace with native HTML5 constraint validation + a lightweight `submit` event listener. |
| **SW-02** | Network / Assets | All 6 `sheetal.net` pages | Failed network request on every page: `GET https://sheetal.net/fonts/fontname.woff2` returns `404` (`net::ERR_ABORTED`, server responds with `text/html`). | Remove the unused `@font-face` placeholder rule referencing `fonts/fontname.woff2` from the stylesheet, or upload the valid `.woff2` font file to `/fonts/fontname.woff2`. |
| **SW-03** | Layout / Navigation (Desktop) | All 6 `sheetal.net` pages (`1440x900`) | `<nav>` items wrap onto **2 rows** at `1440x900` because item #6 (`SKYWING CARGO SINCE 1999 PACKERS & MOVERS HYDERABAD`) is 54 characters long, pushing `CONTACT US` onto a second line. | Shorten the sponsored label (e.g., `Packers Hyderabad`), tighten horizontal nav link padding (`padding: 12px 14px`), and use `display: flex; flex-wrap: wrap; align-items: center;` so desktop items fit cleanly on a single row. |
| **SW-04** | Layout / Overlap (Mobile) | All 6 `sheetal.net` pages (`375x812`) | Fixed right-edge vertical tab (`GET FREE QUOTE`) sits over the right edge of quote-form inputs (`Mobile`, `Email`, `Date of Shifting`, `Shifting From Address`), clips the header `<h2>` text (`FatShe™`), overlaps the open hamburger menu border, and covers body text while scrolling (`They had provided m[e]`). | Add right safe-area padding or dock the mobile CTA to a non-overlapping bottom sticky bar (`@media (max-width: 767px)`) instead of a right-edge vertical tab over a `375px` viewport. |
| **SW-05** | Navigation (Mobile) | All 6 `sheetal.net` pages (`375x812`) | Opening the hamburger menu produces an internally scrollable dropdown (`SKYWING CARGO SINCE 1999...` and `CONTACT US` require scrolling inside the menu box), displays a redundant `Menu` link pointing to `https://sheetal.net/`, and contains invisible empty `<a href="">` elements (`1` desktop, `7` mobile). | Remove empty `<a href="">` anchors, change the `Menu` label from `<a href="https://sheetal.net/">` to non-link label/button trigger, and remove `max-height` / `overflow-y: auto` restriction on `.navbar-collapse` so all 7 items display cleanly without an inner scrollbar. |
| **SW-06** | Broken Links / Invalid HTML | All 6 `sheetal.net` pages | Bottom `"To Place your Advertisement"` CTA wraps a `<button>` inside `<a href="<current-page>#">` (dead fragment link). Nesting `<button>` inside `<a>` is invalid HTML5 and clicking the button does not dial. | Replace `<a href="...#"><button>Call : 8121951331</button></a>` with a direct `<a class="cta-call-btn" href="tel:+918121951331">Call : 8121951331</a>` styled as a button. |
| **SW-07** | Content / Branding | Pages 1, 2, 3, 4, 5 (non-Bangalore pages) | Shared header renders `images/shifting.jpg` (bearing graphic `"PACKERS & MOVERS — BANGALORE —"` and `alt="Packers and Movers Bangalore"`) plus `"Packers and Movers Bangalore"` caption text beneath the logo and banner on Home, Delhi, Advertise, Mumbai, and Contact pages. | Parameterize the header banner image, `alt` text, and city subtitle per page in the shared PHP header partial (e.g., `$pageCity = 'Mumbai';`), or use city-neutral `FatShe™` directory branding on non-Bangalore routes. |

---

## 3. Page-by-Page Error Tables

### Page 0: Packers and Movers Bangalore (`https://sheetal.net/packers-and-movers-bangalore.php`)
*Status: `200 OK` | `<meta charset="utf-8">` | Title: `Packers and Movers in Bangalore Surprise!!! Cost Book Now FatShe™ Top5`*

| ID | Category | Viewport | Specific Location / Element | Observed Error | Proposed Correction |
|---|---|---|---|---|---|
| **P0-01** | Encoding / Mojibake | Both | Body copy (`body.innerText`) | Visible UTF-8/Windows-1252 mojibake sequences rendered in live text: `I prefer â€œ Fatshe packers and movers in Bangalore â€œover`, `Rs. 4,000 â€“ 8,000`, and `Expertsâ€™ team`. | Ensure PHP/MySQL connection uses `utf8mb4` (`mysqli_set_charset($conn, 'utf8mb4')`), save template files as UTF-8 without BOM, send `header('Content-Type: text/html; charset=utf-8')`, and replace corrupted strings with proper UTF-8 characters (`“`, `”`, `–`, `’`) or HTML entities (`&ldquo;`, `&rdquo;`, `&ndash;`, `&rsquo;`). |
| **P0-02** | Visual / Contrast & Asset | Both | Breadcrumb bar below `<nav>` | Breadcrumb `Home > packers and movers Bangalore` (linking to `index.php` instead of `/`) renders directly over a visible **`AdobeStock` watermarked background photo** with low text contrast. | Replace the watermarked stock photo with a licensed or solid/gradient banner background (`background: #1b4f72;`), add a dark overlay (`rgba(0,0,0,0.55)`) behind light text, and point `Home` breadcrumb to `/`. |
| **P0-03** | Text / Alignment (Mobile) | `375x812` | Header `<h2>` & body text | `"GET FREE QUOTE"` fixed tab clips the right edge of `"FatShe™"` in the header `<h2>` and covers the trailing characters of body copy (`"They had provided m[e]"`). | Move `"GET FREE QUOTE"` to a full-width bottom bar on mobile (`<= 767px`) and add `padding-right: 16px` cleanly within `.container`. |
| **P0-04** | Layout / Footer | Both | Footer section | Footer renders only `Office Timings` (`Monday To Saturday`, `Sunday`), omitting the `Contact Us` address/phone/email column present on the other 5 pages. | Include the shared footer partial used on the other pages so `Contact Us` and `Office Timings` render in a consistent 2-column grid. |
| **P0-05** | Broken CTA / Invalid HTML | Both | `"To Place your Advertisement"` section | Button `Call : 8121951331` is wrapped in `<a href="https://sheetal.net/packers-and-movers-bangalore.php#">`. | Convert to `<a class="cta-call-btn" href="tel:+918121951331">Call : 8121951331</a>`. |
| **P0-06** | Content / Grammar | Both | Review & body sections | Multiple grammatical/copy defects: `"I did feel pressure and comfort"`, `"Sachin Debu write a review"`, `"I am reliable movers and packers"`, `"They reliable service"`. | Proofread and correct copy (e.g., `"I felt zero pressure and complete comfort"`, `"Sachin Debu wrote a review"`, `"Looking for reliable movers and packers..."`, `"They provide reliable service"`). |
| **P0-07** | Console / Network | Both | Document `<script>` & CSS | `Uncaught ReferenceError: Validator is not defined` (`:749`); `404 https://sheetal.net/fonts/fontname.woff2`. | See **SW-01** and **SW-02**. |

---

### Page 1: Home (`https://sheetal.net/`)
*Status: `200 OK` | Title: `FatShe Business Directory`*

| ID | Category | Viewport | Specific Location / Element | Observed Error | Proposed Correction |
|---|---|---|---|---|---|
| **P1-01** | Image Alignment & Overflow | `375x812` | `img[src="images/business-directory.jpg"]` | **Critical mobile overflow/clipping:** Image renders unscaled at `640x400` at **`x: -295`** inside a `360px` parent container (`pW: 360`), overflowing horizontally off-screen. Also missing `alt` attribute (`alt=null`). | Apply `img { max-width: 100%; height: auto; display: block; }` globally, remove any negative horizontal margin/float offset, and add descriptive `alt="FatShe Business Directory illustration"`. |
| **P1-02** | Layout / Overlap | `375x812` | Quote form & fixed tab | `"GET FREE QUOTE"` overlaps the right edge of form inputs (`Mobile`, `Email`, `Date of Shifting`, `Shifting From Address`). | See **SW-04**. |
| **P1-03** | Branding Mismatch | Both | Header image & subtitle | Displays `images/shifting.jpg` (`350x260` desktop, `330x260` mobile, `alt="Packers and Movers Bangalore"`) and `"Packers and Movers Bangalore"` under the directory logo on the root Home page. | See **SW-07**. |
| **P1-04** | Broken CTA / Grammar | Both | Bottom CTA & Intro paragraph | `Call : 8121951331` uses `href="#"`; intro reads `"a online business listing directory"`. | Fix `href="tel:+918121951331"` and change `"a online"` to `"an online"`. |
| **P1-05** | Console / Network | Both | Document `<script>` & CSS | `Uncaught ReferenceError: Validator is not defined` (`:688`); `404 https://sheetal.net/fonts/fontname.woff2`. | See **SW-01** and **SW-02**. |

---

### Page 2: Packers Movers Delhi (`https://sheetal.net/Best-Packers-Movers.php`)
*Status: `200 OK` | Title: `FatShe™ Packers Movers Delhi - Online Directory`*

| ID | Category | Viewport | Specific Location / Element | Observed Error | Proposed Correction |
|---|---|---|---|---|---|
| **P2-01** | Text Alignment / Broken Markup | Both (`375x812` visible) | Quote form `<h2>` | Heading reads `"Want To Shift House / Office? Share Your Details here Packers and Movers Bangalore"` — stray `"Packers and Movers Bangalore"` bleeds directly into the `<h2>`, wrapping `"Bangalore"` onto a centered orphan line. | Close the `<h2>` cleanly after `"Share Your Details here"` and remove the stray Bangalore text from the Delhi page template. |
| **P2-02** | Heading Hierarchy / Duplicates | Both | Main content headings | `10` `<h1>` elements on a single page, including **`7` duplicate `<h1>Recent Review</h1>`** headings. | Reserve `<h1>` strictly for the main page title (`FatShe™ Packers Movers Delhi - Online Directory`) and demote section/review labels to `<h2>` / `<h3>`. |
| **P2-03** | Broken CTA & Inconsistent Phone | Both | Bottom `"To Place your Advertisement"` | Button reads `Call : 9137674096` with dead `href="#"`, conflicting with header/footer number `8121951331`. | Standardize the canonical business phone number across header, CTA, and footer, and link via `tel:`. |
| **P2-04** | Layout / Overlap | `375x812` | Quote form & fixed tab | `"GET FREE QUOTE"` overlaps right edge of form inputs; stray Bangalore header banner (`images/shifting.jpg`). | See **SW-04** and **SW-07**. |
| **P2-05** | Content / Grammar | Both | Reviews & body copy | Multiple spelling/grammar errors: `"house hold"`, `"1rst floor"`, `"whatsaap"`, `"I m found"`, `"My professional is"`, `"I am a businessmen"`, `"…etc"`. | Correct to `"household"`, `"1st floor"`, `"WhatsApp"`, `"I found"`, `"My profession is"`, `"I am a businessman"`, `"etc."`. |
| **P2-06** | Console / Network | Both | Document `<script>` & CSS | `Uncaught ReferenceError: Validator is not defined` (`:709`); `404 https://sheetal.net/fonts/fontname.woff2`. | See **SW-01** and **SW-02**. |

---

### Page 3: Advertise With Us (`https://sheetal.net/advertise-with-us.php`)
*Status: `200 OK` | Title: `Advertise Your Business`*

| ID | Category | Viewport | Specific Location / Element | Observed Error | Proposed Correction |
|---|---|---|---|---|---|
| **P3-01** | Image Alignment & Clipping | `375x812` | `img[src="images/advertise-here.jpg"]` | **Mobile left-edge clipping:** Image stays `360x240` positioned at **`x: -15`** inside a `360px` parent (`pW: 360`), clipping `15px` off the left edge. Missing `alt` attribute (`alt=null`). | Apply `max-width: 100%; height: auto; margin: 0 auto; display: block;` and remove negative margin/offset; add `alt="Advertise your business on FatShe Directory"`. |
| **P3-02** | Layout / Overlap | `375x812` | Quote form & header | `"GET FREE QUOTE"` overlaps mobile form inputs; stray `"Packers and Movers Bangalore"` header branding. | See **SW-04** and **SW-07**. |
| **P3-03** | Content / Consistency | Both | Body vs Footer email; body copy | Body lists `info@sheetal.net` while footer lists `contact@sheetal.net`; dead `href="#"` on `Call : 8121951331`; grammar errors (`"help business in getting"`, `"service needy"`, `"custom plan based"`, `"number of listing"`). | Unify contact email address, fix `tel:` link, and revise copy grammar (`"help businesses get"`, `"those seeking services"`, `"custom plans based"`, `"number of listings"`). |
| **P3-04** | Console / Network | Both | Document `<script>` & CSS | `Uncaught ReferenceError: Validator is not defined` (`:535`); `404 https://sheetal.net/fonts/fontname.woff2`. | See **SW-01** and **SW-02**. |

---

### Page 4: Packers Mumbai (`https://sheetal.net/packers-movers.php`)
*Status: `200 OK` | Title: `FatShe Packers and Movers in Mumbai ➤ Business Directory`*

| ID | Category | Viewport | Specific Location / Element | Observed Error | Proposed Correction |
|---|---|---|---|---|---|
| **P4-01** | Encoding / Corrupted `<title>` | Both | `<title>` element | `<title>` renders Unicode replacement character `` (`\uFFFD`) in `"FatShe Packers and Movers in Mumbai ➤ Business Directory"`. | Replace corrupted byte with proper UTF-8 `™` (`&trade;`). |
| **P4-02** | Navigation Active State | Both | `<nav>` bar | **`PACKERS AND MOVERS BANGALORE` is highlighted as active (light blue)** instead of `PACKERS MUMBAI`. | Fix server-side active class logic (`basename($_SERVER['PHP_SELF']) === 'packers-movers.php'`) so `PACKERS MUMBAI` receives the active class. |
| **P4-03** | Visual / Color Contrast | Desktop (`1440x900`) | Caption under `images/shifting.jpg` | Caption `"Packers and Movers Bangalore"` renders in **red text on a dark blue/indigo background** (severe contrast failure), and still references Bangalore on the Mumbai page. | Change caption color to `#ffffff` (and update caption/image to Mumbai branding). |
| **P4-04** | Images / Accessibility & Aspect | Both | `sheetal-packers.jpg`, `sheetal-packers2.jpg` | Both banner images lack `alt` attributes (`alt=null`); scale down from `1133x306` on desktop to `324x88` on mobile (very short banner height, potentially unreadable text inside image). | Add descriptive `alt` text and serve mobile-cropped/responsive variants via `<picture>` if images contain text. |
| **P4-05** | Invalid / Duplicate Markup | Both | Main content forms | Contains a second inline quote form (`"Just fill in the form"`) followed immediately by an **empty `<form></form>` element**; stray `"."` bullet line in `"Why choose..."` list. | Remove the orphaned empty `<form></form>` tag and stray `"."` list item. |
| **P4-06** | Layout / Overlap & Content | Both | Mobile form, CTA, reviews | `"GET FREE QUOTE"` overlaps mobile form inputs; dead `href="#"` on `Call : 8121951331`; typos (`"After searing a lot"`, `"very fewer amounts"`, `"in a very less amount of time"`, `"Client review 9"` casing). | Apply **SW-04**, **SW-06**, and proofread review copy (`"searching"`, `"much lower rates"`, `"much less time"`, `"Client Review 9"`). |
| **P4-07** | Console / Network | Both | Document `<script>` & CSS | `Uncaught ReferenceError: Validator is not defined` (`:683`); `404 https://sheetal.net/fonts/fontname.woff2`. | See **SW-01** and **SW-02**. |

---

### Page 5: Contact Us (`https://sheetal.net/contactus.php`)
*Status: `200 OK` | Title: `Contact Us`*

| ID | Category | Viewport | Specific Location / Element | Observed Error | Proposed Correction |
|---|---|---|---|---|---|
| **P5-01** | Image Alignment & Overflow | `375x812` | `img[src="images/contact-us.jpg"]` | **Critical mobile overflow/clipping:** Image remains unscaled at `448x280` at **`x: -103`** inside a `360px` parent (`pW: 360`), overflowing horizontally off-screen. Also missing `alt` attribute (`alt=null`). | Apply `max-width: 100%; height: auto; display: block; margin: 0 auto;` and remove negative horizontal offset; add `alt="Contact FatShe Business Directory"`. |
| **P5-02** | Layout / Overlap & Branding | Both | Mobile form & header | `"GET FREE QUOTE"` overlaps mobile form inputs; stray `"Packers and Movers Bangalore"` header branding; dead `href="#"` on `Call : 8121951331`. | Apply **SW-04**, **SW-06**, and **SW-07**. |
| **P5-03** | Console / Network | Both | Document `<script>` & CSS | `Uncaught ReferenceError: Validator is not defined` (`:528`); `404 https://sheetal.net/fonts/fontname.woff2`. | See **SW-01** and **SW-02**. |

---

## 4. Testing Results (Baseline Live Inspection)

> **Note:** Because authorized source code for `sheetal.net` is not available, post-correction testing could not be executed on the live site. The table below records the **actual observed baseline test results** on the live pages before any fixes.

### Desktop (`1440x900`) & Mobile (`375x812`) Summary

| Page | HTTP Status | Desktop Nav (`1440x900`) | Mobile Menu (`375x812`) | Mobile Image Overflow (`375x812`) | Mobile Quote Tab Overlap (`375x812`) | Console Errors | Failed Network Requests |
|---|---|---|---|---|---|---|---|
| Bangalore (`packers-and-movers-bangalore.php`) | `200` | Fails (wraps to 2 rows) | Fails (inner scrollbar, redundant `Menu` link) | Pass (`336x246` inside `360px`) | Fails (clips `FatShe™` & body copy) | `ReferenceError: Validator is not defined` (`:749`) | `404 /fonts/fontname.woff2` |
| Home (`/`) | `200` | Fails (wraps to 2 rows) | Fails (inner scrollbar, redundant `Menu` link) | **Fails** (`business-directory.jpg` `640x400` at `x: -295`) | Fails (overlaps form inputs) | `ReferenceError: Validator is not defined` (`:688`) | `404 /fonts/fontname.woff2` |
| Delhi (`Best-Packers-Movers.php`) | `200` | Fails (wraps to 2 rows) | Fails (inner scrollbar, redundant `Menu` link) | Pass (`330x260` inside `360px`) | Fails (overlaps form inputs) | `ReferenceError: Validator is not defined` (`:709`) | `404 /fonts/fontname.woff2` |
| Advertise (`advertise-with-us.php`) | `200` | Fails (wraps to 2 rows) | Fails (inner scrollbar, redundant `Menu` link) | **Fails** (`advertise-here.jpg` `360x240` at `x: -15`) | Fails (overlaps form inputs) | `ReferenceError: Validator is not defined` (`:535`) | `404 /fonts/fontname.woff2` |
| Mumbai (`packers-movers.php`) | `200` | Fails (wraps to 2 rows; **wrong active tab**) | Fails (inner scrollbar, redundant `Menu` link) | Pass (`324x88` inside `324px`) | Fails (overlaps form inputs) | `ReferenceError: Validator is not defined` (`:683`) | `404 /fonts/fontname.woff2` |
| Contact (`contactus.php`) | `200` | Fails (wraps to 2 rows) | Fails (inner scrollbar, redundant `Menu` link) | **Fails** (`contact-us.jpg` `448x280` at `x: -103`) | Fails (overlaps form inputs) | `ReferenceError: Validator is not defined` (`:528`) | `404 /fonts/fontname.woff2` |

---

## 5. Evidence & Screenshots

- **Host-verified latest screenshot (Mobile bottom view of `packers-and-movers-bangalore.php` showing `Expertsâ€™` mojibake, `GET FREE QUOTE` overlapping body text, `Call : 8121951331` button, and single-column `OFFICE TIMINGS` footer):**  
  [bangalore_mobile_evidence.png](./screenshots/bangalore_mobile_evidence.png)

  ![Mobile screenshot showing mojibake and GET FREE QUOTE overlap](./screenshots/bangalore_mobile_evidence.png)
- **Additional before-correction captures:** Desktop (`1440x900`) and Mobile (`375x812`) screenshots (including open mobile menu, form overlap, Mumbai wrong active tab / red-on-blue caption, and Delhi broken `<h2>`) were captured and visually inspected across all 6 `sheetal.net` routes during browser subagent execution.
- **After-correction screenshots:** Not available (live site source code is unauthorized/read-only).
