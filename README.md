# IPFO Website

## 📁 Project Structure

```
ipfo-website/
├── .github/workflows/
│   └── deploy-dev.yml        # Deploys the dev branch to GitHub Pages (preview)
├── apps-script/              # Google Apps Script form backend (pasted into Apps Script, not run by the site)
├── blog/                     # Generated article pages, one per article (scripts/build_blog.py)
├── scripts/
│   ├── build_blog.py         # Builds blog/ pages + sitemap entries from the blog Google Sheet
│   └── templates/
│       └── blog-article.html # Template for the generated article pages
├── assets/
│   ├── data/
│   │   ├── projects.json     # Projects in the current catalogue (used by the enquiry form)
│   │   └── blog-articles.json # Generated: article id -> blog/ page (scripts/build_blog.py)
│   ├── favicons/
│   ├── images/
│   └── project-catalogue/
│       ├── editions.json     # Catalogue editions (rendered by catalogue.js)
│       ├── cover-missing.svg # Fallback cover
│       └── <edition id>/     # cover + catalogue.pdf per edition (e.g. 2026-q4/)
├── css/
│   ├── common.css            # Shared styles across all pages
│   ├── index.css             # Homepage-specific styles
│   ├── contact.css           # Contact page styles
│   ├── blog.css              # Blog listing page styles
│   ├── blog-article.css      # Individual article page styles
│   ├── project-catalogue.css # Project catalogue page styles
│   ├── privacy.css           # Privacy notice styles
│   └── share.css             # Share / copy-link button styles
├── js/
│   ├── config.js             # Form endpoint (Apps Script URL) + Turnstile site key
│   ├── components.js         # Reusable HTML components (header, nav, footer)
│   ├── common.js             # Shared JavaScript functions (incl. form submission)
│   ├── analytics.js          # Google Analytics 4 setup + custom events (IPFOAnalytics)
│   ├── share.js              # Share / copy-link buttons (IPFOShare)
│   ├── catalogue.js          # Project catalogue rendering (editions.json)
│   ├── contact.js            # Enquiry form (project list, URL prefill)
│   ├── blog.js               # Blog functionality module
│   └── seo-config.js         # SEO metadata (not loaded by any page at the moment)
├── index.html                # Homepage
├── project-catalogue.html    # Project catalogue (rendered from assets/project-catalogue/editions.json)
├── contact-us.html           # Contact form page
├── blog.html                 # Blog listing page
├── blog-article.html         # Forwards old ?id= links to blog/; shows not-yet-built articles (noindex)
├── privacy.html              # Privacy notice (legal sign-off 2026-11-13)
├── robots.txt, sitemap.xml   # Search engine files
├── site.webmanifest, favicon.ico
├── README.md                 # This file
├── ARCHITECTURE.md           # How the pieces fit together
├── DEPLOYMENT.md             # How to deploy
└── QUICK-START.md            # Short guide for common edits
```

## 🎯 Key Improvements

### 1. **Separation of Concerns**
- **CSS**: Styles are separated into modular files
  - `common.css`: Shared styles (navigation, footer, utilities)
  - Page-specific CSS files for unique page styles
  
- **JavaScript**: Logic is organized into modules
  - `common.js`: Shared functions (scroll effects, animations, form submission)
  - `components.js`: Reusable HTML components
  - `analytics.js` / `share.js`: GA4 tracking and share buttons
  - `blog.js`, `catalogue.js`, `contact.js`: Page-specific functionality

### 2. **Reusable Components**
The `components.js` file provides functions to generate:
- Header top bar
- Navigation menu (desktop & mobile)
- Footer
- These components are inserted dynamically into placeholder elements

### 3. **DRY (Don't Repeat Yourself) Principle**
- Common functionality is centralized
- HTML components are defined once and reused
- CSS variables for consistent theming

### 4. **Better Code Organization**
- Clear file structure
- Modular JavaScript with IIFE pattern
- Comments and documentation throughout

### 5. **Easier Maintenance**
- Update header/footer in one place
- Modify styles without searching through large files
- Add new pages easily by following the template

## 🚀 Quick Start Guide

### For Beginners

#### 1. **File Structure Setup**
Create the folder structure as shown above. Place all files in their respective directories.

#### 2. **Understanding the HTML Pages**

Each HTML page follows this structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <!-- Meta tags -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page Title</title>
    
    <!-- External Libraries -->
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" rel="stylesheet">
    
    <!-- Your Styles -->
    <link rel="stylesheet" href="css/common.css">      <!-- Always include -->
    <link rel="stylesheet" href="css/page-specific.css"> <!-- Page-specific -->
</head>
<body>
    <!-- Components (automatically populated) -->
    <div id="header-top-placeholder"></div>
    <div id="navigation-placeholder"></div>
    
    <!-- Your Page Content Here -->
    <section class="your-content">
        <!-- ... -->
    </section>
    
    <!-- Components (automatically populated) -->
    <div id="footer-placeholder"></div>
    <div id="mobile-nav-placeholder"></div>
    
    <!-- Scripts -->
    <script src="js/components.js"></script>
    <script src="js/common.js"></script>
    <script src="js/analytics.js"></script>
    <script>
        // Initialize components with current page
        IPFOComponents.insertComponents('your-page.html');
    </script>
</body>
</html>
```

#### 3. **How Components Work**

The placeholder `<div>` elements are replaced with actual HTML by JavaScript:

```javascript
// In your page's script section
IPFOComponents.insertComponents('index.html');
```

This automatically:
- Adds the header top bar
- Adds navigation (with active link highlighting)
- Adds footer
- Adds mobile navigation

#### 4. **Adding a New Page**

**Step 1**: Create HTML file
```html
<!-- new-page.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>New Page - IPFO</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" rel="stylesheet">
    <link rel="stylesheet" href="css/common.css">
    <link rel="stylesheet" href="css/new-page.css">
</head>
<body>
    <div id="header-top-placeholder"></div>
    <div id="navigation-placeholder"></div>
    
    <section class="page-header">
        <div class="container">
            <h1>My New Page</h1>
        </div>
    </section>
    
    <section class="content-section">
        <div class="container">
            <p>Your content here...</p>
        </div>
    </section>
    
    <div id="footer-placeholder"></div>
    <div id="mobile-nav-placeholder"></div>
    
    <script src="js/components.js"></script>
    <script src="js/common.js"></script>
    <script src="js/analytics.js"></script>
    <script>
        IPFOComponents.insertComponents('new-page.html');
    </script>
</body>
</html>
```

**Step 2**: Create CSS file (optional)
```css
/* css/new-page.css */
.content-section {
    padding: 80px 0;
}

.content-section p {
    font-size: 1.1rem;
    line-height: 1.8;
}
```

**Step 3**: Add to navigation (in `js/components.js`)
```javascript
const menuItems = [
    { href: 'index.html', label: 'Home', icon: 'home' },
    { href: 'new-page.html', label: 'New Page', icon: 'star' }, // Add this
    // ... other items
];
```

## 📝 Common Tasks

### Task 1: Change Website Colors

Edit `css/common.css`:
```css
:root {
    --primary-blue: #1e40af;    /* Change this */
    --dark-blue: #1e3a8a;       /* And this */
    --yellow-accent: #fbbf24;   /* And this */
}
```

### Task 2: Update Contact Information

Edit `js/components.js`, find the `createHeaderTop()` and `createFooter()` functions:
```javascript
// Header email
<a href="mailto:newemail@example.com">newemail@example.com</a>

// Footer phone
<a href="tel:+6281234567890">+6281234567890</a>
```

### Task 3: Add Social Media Links

Edit `js/components.js` in the `createFooter()` function:
```javascript
<div class="social-links">
    <a href="https://facebook.com/yourpage" target="_blank">
        <i class="fab fa-facebook"></i> Facebook
    </a>
    <a href="https://twitter.com/yourhandle" target="_blank">
        <i class="fab fa-twitter"></i> Twitter
    </a>
</div>
```

### Task 4: Modify Form Submission

Forms post to a Google Apps Script web app that writes to a Google Sheet (see
[`apps-script/README.md`](apps-script/README.md) for deployment). The endpoint URL and the
Cloudflare Turnstile site key are set once in **`js/config.js`**. Include it before `common.js`:

```html
<form id="myForm" novalidate>
    <input type="hidden" name="form_type" value="enquiry">
    <!-- form fields -->
    <div class="hp-field" aria-hidden="true">
        <input type="text" name="ipfo_hp" tabindex="-1" autocomplete="off" aria-label="Leave this field empty"> <!-- honeypot -->
    </div>
    <div data-turnstile></div> <!-- optional: Turnstile widget -->
    <button type="submit">Submit</button>
</form>
<p id="formStatus"></p>

<script src="js/config.js"></script>
<script src="js/common.js"></script>
<script>
    IPFOCommon.handleFormSubmission('myForm', 'formStatus', 'Thank you!');
</script>
```

The status element is optional: if it is missing, one is created after the form. While the endpoint
in `js/config.js` is still a placeholder, forms show a "not connected yet, please email us" message.

## 🎨 CSS Architecture

### Variables (Customization)
All colors and common values are defined as CSS variables in `common.css`:
```css
:root {
    --primary-blue: #1e40af;
    --dark-blue: #1e3a8a;
    --light-blue: #3b82f6;
    --yellow-accent: #fbbf24;
    --white: #ffffff;
    --gray-light: #f5f5f5;
    --gray-medium: #6b7280;
    --text-dark: #1f2937;
}
```

### Utility Classes
Common utility classes available:
- `.text-center` - Center text
- `.text-primary` - Primary blue color
- `.text-accent` - Yellow accent color
- `.mt-2`, `.mb-2` - Margins
- `.container` - Max-width container with padding

## 📱 Responsive Design

The site is mobile-responsive with breakpoints:
- **Desktop**: > 768px (full navigation)
- **Tablet**: 481px - 768px (adapted layouts)
- **Mobile**: ≤ 480px (mobile navigation, stacked layouts)

Mobile navigation automatically appears on small screens.

## 🔧 JavaScript API

### Common Functions (`IPFOCommon`)
```javascript
// Smooth scrolling
IPFOCommon.initSmoothScrolling();

// Navbar scroll effect
IPFOCommon.initNavbarScrollEffect();

// Scroll animations
IPFOCommon.initScrollAnimations();

// Form submission
IPFOCommon.handleFormSubmission(formId, statusElementId, successMessage);

// Date formatting
IPFOCommon.formatDate(dateString, options);
```

### Component Functions (`IPFOComponents`)
```javascript
// Insert all components
IPFOComponents.insertComponents('current-page.html');

// Get individual components
const header = IPFOComponents.createHeaderTop();
const nav = IPFOComponents.createNavigation('active-page.html');
const footer = IPFOComponents.createFooter();
```

### Blog Functions (`BlogModule`)
```javascript
// Load blog posts (for blog.html)
BlogModule.loadBlogPosts();
BlogModule.initializeFilters();

// Load article (for blog-article.html)
BlogModule.loadArticle();
```

## 🐛 Debugging Tips

### Problem: Components not showing
**Solution**: Check if placeholder divs have correct IDs:
- `header-top-placeholder`
- `navigation-placeholder`
- `footer-placeholder`
- `mobile-nav-placeholder`

### Problem: Styles not applying
**Solution**: Check:
1. CSS file paths are correct
2. `common.css` is loaded before page-specific CSS
3. Browser cache (hard refresh: Ctrl+Shift+R)

### Problem: JavaScript errors
**Solution**: Check:
1. Scripts are loaded in correct order (components.js first, then common.js)
2. Check browser console (F12) for error messages
3. Ensure all referenced element IDs exist in HTML

## 📦 Dependencies

### External Libraries
- **Font Awesome 6.5.2**: Icons
- **PapaParse 5.4.1**: CSV parsing for blog (only on blog pages)

Both are loaded from CDN, no installation needed.

## 📰 Publishing a blog article

Articles are written in the blog Google Sheet (the published CSV URL is `SHEET_URL` in `js/blog.js`).
For Google to index an article, it needs its own static page, so **after adding or editing an
article in the sheet**, run:

```bash
python scripts/build_blog.py
```

This (re)writes `blog/<id>-<slug>.html` for every article, `assets/data/blog-articles.json`, and the
article entries in `sitemap.xml`, and deletes pages for articles removed from the sheet. Commit the
results and release as usual. Only Python 3.8+ is needed, no packages.

- An article's URL is fixed the first time its page is built. Renaming it in the sheet later does not
  change the URL, so shared links keep working.
- `ID` must be a number and unique. `Date` is `M/D/YYYY` (the sheet's format) or `YYYY-MM-DD`.
- `Content` is HTML and is published as written.
- Until the script is run, a new article still appears on `blog.html` and opens through
  `blog-article.html?id=N`, but that page is `noindex`, so Google will not list it.
- Old `blog-article.html?id=N` links forward to the static page automatically.
- To change the article page layout, edit `scripts/templates/blog-article.html` (not the files in
  `blog/`, which are overwritten) and run the script.

After a release with new articles, ask Google to index them: Search Console → URL Inspection → paste the
article URL → **Request indexing**. The sitemap also lets Google find them on its own, more slowly.

## 📚 Publishing a new catalogue edition

`project-catalogue.html` is rendered by `js/catalogue.js` from
`assets/project-catalogue/editions.json`. Publishing a new edition needs **no HTML edits**.

1. **Add the files** in a new folder named after the edition id (lowercase, no spaces):
   ```
   assets/project-catalogue/2027-q2/
   ├── cover.png        # 16:9 image, ideally 1600×900
   ├── catalogue.pdf    # optional if the PDF is hosted elsewhere (e.g. Google Drive)
   └── kepmenko.pdf     # optional legal basis
   ```
2. **Edit `assets/project-catalogue/editions.json`:**
   - Set `"current": false` on the edition that is current now.
   - Add the new entry with `"current": true`:
   ```json
   {
     "id": "2027-q2",
     "label": "Q2 2027",
     "releaseDate": "2027-06-15",
     "cover": "assets/project-catalogue/2027-q2/cover.png",
     "pdf": "assets/project-catalogue/2027-q2/catalogue.pdf",
     "kepmenko": "assets/project-catalogue/2027-q2/kepmenko.pdf",
     "current": true,
     "note": ""
   }
   ```
3. **Update `sitemap.xml`:** set `<lastmod>` for `project-catalogue.html` to today.
4. Commit to `dev`, check the GitHub Pages preview, then release to production as usual.

**Field reference**

| Field | Required | Notes |
|---|---|---|
| `id` | yes | Permanent anchor: `project-catalogue.html#2027-q2`. Never rename it once published, because shared links depend on it. |
| `label` | yes | Shown as "IPFO `<label>` Project Catalogue". |
| `releaseDate` | no | `YYYY-MM-DD` or `YYYY-MM`. `null` shows "Release date to be announced". |
| `cover` | no | Missing or broken covers fall back to `cover-missing.svg`. |
| `pdf` | no | Relative path or full URL. Empty shows a disabled "Catalogue file coming soon" button. |
| `kepmenko` | no | Shows a "Legal basis (Kepmenko)" link when set. |
| `current` | yes | Exactly one edition should be `true`. If none is, the newest is used. |
| `note` | no | Short line shown under the date. |

Previous editions are sorted newest first (by `releaseDate`, falling back to `id`) and carry the
"Superseded by the current edition" notice automatically. Views and document clicks are sent to GA4 as
`catalogue_view` and `catalogue_open`, each with `edition_id`.

> **No-JavaScript fallback:** the `<noscript>` block in `project-catalogue.html` links to the current
> edition's PDF at a fixed path. If the new edition's PDF lives somewhere else, update that one link too.

## ♻️ Cache busting (bump on every release that changes CSS/JS)

The production server sends no `Cache-Control` header, so browsers can keep old CSS/JS for days.
Every page links its CSS/JS with a version tag, e.g. `css/common.css?v=20261113`.
When a release changes any CSS or JS file, bump the tag in all pages at once, then rebuild the blog
pages (they copy the tag from `blog.html`):

```bash
sed -i -E 's/\?v=[0-9a-z]+"/?v=YYYYMMDD"/g' *.html
python scripts/build_blog.py
```

`editions.json`, `projects.json` and `blog-articles.json` are fetched with `cache: 'no-cache'`, so they need no tag.

## 🚢 Deployment

### For GitHub Pages:
1. Upload all files maintaining the folder structure
2. Set the repository to serve from main branch
3. Your site will be at `https://username.github.io/repository-name/`

### For Traditional Web Hosting:
1. Upload all files via FTP maintaining the folder structure
2. Keep the homepage as `index.html`
3. Configure your server to serve static files

## 📞 Support

For questions or issues:
- Check this README first
- Look at code comments in the files
- Console.log() is your friend for debugging!

## 🎓 Learning Resources

- **HTML/CSS**: [MDN Web Docs](https://developer.mozilla.org/)
- **JavaScript**: [JavaScript.info](https://javascript.info/)
- **CSS Grid**: [CSS Tricks Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)

---

**Happy Coding! 🚀**
