# Changes Summary & Proposed Code Fixes

**Target Website:** `https://sheetal.net/packers-and-movers-bangalore.php` (and its 5 internal sibling pages)  
**Source Code Availability:** **None.** No authorized local or server source files exist for `sheetal.net`. Therefore, **0 live files were modified**, and no ZIP archive was generated.

Below is the structured list of **proposed source-code modifications** organized by component/file type so an authorized developer can apply and verify them directly against the `sheetal.net` codebase.

---

## 1. Files Requiring Modification (Proposed Map)

| Target Component / File Role | Scope | Issues Addressed |
|---|---|---|
| Shared CSS stylesheet (e.g., `css/style.css`) | All 6 `sheetal.net` pages | Missing `fonts/fontname.woff2` 404, responsive image overflow (`business-directory.jpg`, `advertise-here.jpg`, `contact-us.jpg`), desktop 2-row `<nav>` wrap, mobile hamburger dropdown scrollbar, mobile `"GET FREE QUOTE"` overlap, red-on-blue caption contrast, breadcrumb watermark contrast |
| Shared Header & Nav PHP include (e.g., `header.php`) | All 6 `sheetal.net` pages | Empty `<a href="">` anchors, active nav class mismatch on `packers-movers.php`, overly long Hyderabad link text, redundant mobile `Menu` link, hardcoded `"Packers and Movers Bangalore"` banner/caption, Delhi `<h2>` bleed |
| Shared Footer & CTA PHP include (e.g., `footer.php`) | All 6 `sheetal.net` pages | Invalid `<a href="...#"><button>...</button></a>` markup, missing `Contact Us` column on Bangalore page, inconsistent phone number on Delhi page (`9137674096` vs `8121951331`) |
| Page templates & DB/encoding layer | `packers-and-movers-bangalore.php`, `packers-movers.php`, `Best-Packers-Movers.php`, `advertise-with-us.php`, `contactus.php`, `index.php` | UTF-8 mojibake (`â€œ`, `â€“`, `â€™`), `<title>` replacement char ``, duplicate `<h1>` tags (`7x Recent Review`), empty `<form></form>`, missing image `alt` attributes, missing `Validator` JS dependency, copy/grammar errors |

---

## 2. Concrete Proposed Corrections (CSS / HTML / PHP / JS)

### A. Responsive Images & Overflow Fix (`css/style.css`)
Fixes `business-directory.jpg` (`640x400` at `x: -295` on mobile), `advertise-here.jpg` (`x: -15` on mobile), and `contact-us.jpg` (`448x280` at `x: -103` on mobile):

```css
/* Ensure all content images stay inside their parent containers on mobile */
img {
  max-width: 100%;
  height: auto;
}

.content-image,
.directory-image,
.contact-image,
.advertise-image {
  display: block;
  max-width: 100%;
  height: auto;
  margin: 0 auto 1rem;
  float: none;
}

html,
body {
  overflow-x: hidden;
}
```

### B. Desktop & Mobile Navigation Fixes (`header.php` + `css/style.css`)
Fixes 2-row desktop wrap, mobile dropdown scrollbar, hidden empty `<a href="">`, and Mumbai active-tab bug:

```php
<?php $currentPage = basename($_SERVER['PHP_SELF']); ?>
<nav class="site-nav" aria-label="Main Navigation">
  <button type="button" class="nav-toggle" aria-expanded="false" aria-controls="main-menu">
    Menu
  </button>
  <ul id="main-menu" class="nav-list">
    <li class="<?= $currentPage === 'index.php' ? 'active' : '' ?>">
      <a href="/">Home</a>
    </li>
    <li class="<?= $currentPage === 'packers-and-movers-bangalore.php' ? 'active' : '' ?>">
      <a href="/packers-and-movers-bangalore.php">Packers Bangalore</a>
    </li>
    <li class="<?= $currentPage === 'Best-Packers-Movers.php' ? 'active' : '' ?>">
      <a href="/Best-Packers-Movers.php">Packers Delhi</a>
    </li>
    <li class="<?= $currentPage === 'advertise-with-us.php' ? 'active' : '' ?>">
      <a href="/advertise-with-us.php">Advertise With Us</a>
    </li>
    <li class="<?= $currentPage === 'packers-movers.php' ? 'active' : '' ?>">
      <a href="/packers-movers.php">Packers Mumbai</a>
    </li>
    <li>
      <a href="https://www.skywingcargopackers.in/packer-movers-hyderabad.php" rel="noopener">
        Packers Hyderabad
      </a>
    </li>
    <li class="<?= $currentPage === 'contactus.php' ? 'active' : '' ?>">
      <a href="/contactus.php">Contact Us</a>
    </li>
  </ul>
</nav>
```

```css
.nav-list {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  list-style: none;
  margin: 0;
  padding: 0;
}

.nav-list a {
  display: block;
  padding: 12px 14px;
  white-space: nowrap;
}

@media (max-width: 767px) {
  .nav-list {
    display: none;
    flex-direction: column;
    align-items: stretch;
    max-height: none;
    overflow-y: visible;
  }
  .nav-list.is-open {
    display: flex;
  }
}
```

### C. Mobile `"GET FREE QUOTE"` Tab Overlap & Contrast Fixes (`css/style.css`)
Fixes right-edge overlap on `375x812` viewports, red-on-blue caption on Mumbai, and watermarked breadcrumb contrast on Bangalore:

```css
@media (max-width: 767px) {
  .get-free-quote-tab {
    position: fixed;
    right: 0;
    left: 0;
    bottom: 0;
    top: auto;
    width: 100%;
    transform: none;
    text-align: center;
    padding: 12px 16px;
    z-index: 1000;
  }

  body {
    padding-bottom: 52px; /* Reserve space for bottom sticky CTA */
  }
}

.banner-caption {
  color: #ffffff;
}

.breadcrumb-banner {
  background: #1b4f72; /* Remove AdobeStock watermarked image */
  color: #ffffff;
  padding: 12px 16px;
}

.breadcrumb-banner a {
  color: #e8f4fd;
}
```

### D. Remove Missing Font 404 & Fix `Validator` Error (`css/style.css` & form `<script>`)
1. Remove the broken placeholder `@font-face` rule referencing `fonts/fontname.woff2` (or point to an existing font file).
2. Guard or replace the missing `Validator` call:

```html
<script>
document.addEventListener('DOMContentLoaded', function () {
  var form = document.forms['myform'];
  if (!form) return;

  if (typeof Validator === 'function') {
    var frmvalidator = new Validator('myform');
    /* existing validation rules */
  } else {
    form.addEventListener('submit', function (e) {
      if (!form.checkValidity()) {
        e.preventDefault();
        form.reportValidity();
      }
    });
  }
});
</script>
```

### E. UTF-8 Encoding, Valid CTA Markup & Heading Hierarchy (`PHP / HTML`)
1. **UTF-8 headers & DB charset (fixes `â€œ`, `â€“`, `â€™`, and ``):**
   ```php
   header('Content-Type: text/html; charset=utf-8');
   // If reading from MySQL:
   mysqli_set_charset($conn, 'utf8mb4');
   ```
   And fix `<title>` on `packers-movers.php`:
   ```html
   <title>FatShe&trade; Packers and Movers in Mumbai &ndash; Business Directory</title>
   ```
2. **Valid Call CTA (replaces `<a href="...#"><button>...</button></a>`):**
   ```html
   <a class="cta-call-btn" href="tel:+918121951331">Call : 8121951331</a>
   ```
3. **Delhi (`Best-Packers-Movers.php`) heading cleanup:**
   - Remove stray `Packers and Movers Bangalore` text inside the form `<h2>`.
   - Keep a single `<h1>` (`FatShe™ Packers Movers Delhi - Online Directory`) and demote the `7` repeated `<h1>Recent Review</h1>` tags to `<h3>Recent Review</h3>`.
4. **Mumbai (`packers-movers.php`) cleanup:**
   - Remove the empty `<form></form>` tag and stray `"."` list item.
   - Add `alt` attributes to `images/sheetal-packers.jpg` and `images/sheetal-packers2.jpg`.
5. **Bangalore (`packers-and-movers-bangalore.php`) footer cleanup:**
   - Include the shared `Contact Us` footer column (`Address`, `Mobile No : 8121951331`, `E-mail : contact@sheetal.net`) alongside `Office Timings`.
