# 🎯 Personal Portfolio Website

A fully hand-coded personal portfolio website built with **pure HTML5, CSS3, and vanilla JavaScript** — no frameworks, no build tools, just open and go.

---

## 📁 Project Structure

```
portfolio/
├── index.html          ← Complete website (all HTML + CSS + JS)
├── README.md           ← This documentation file
├── images/
│   ├── profile.jpg     ← Hero profile photo (replace placeholder)
│   └── about.jpg       ← About section photo (replace placeholder)
└── requirements.txt    ← Project notes (no packages needed)
```

---

## 🎯 Project Overview

**Goal:** Build a personal portfolio that showcases who you are, what you can do, and how to reach you — using only core web technologies.

**Sections included:**
| Section | Purpose |
|---|---|
| Hero | First impression — name, title, photo, CTA buttons |
| About | Bio, education, experience, fun facts (ordered list) |
| Skills | 4 skill categories with `<ul>` lists and progress bars |
| Contact | Full form with validation + social/email links |
| Footer | External links, copyright |

---

## 🛠️ Setup Instructions (Day-by-Day)

### Day 1 — Setup & Basic Structure
1. Download or clone this repository
2. Install **VS Code**: https://code.visualstudio.com/download
3. Install the **Live Server** extension in VS Code
4. Open the `portfolio/` folder in VS Code
5. Right-click `index.html` → **Open with Live Server**
6. Your site opens at `http://127.0.0.1:5500`

### Day 2 — Personalise Header & Navigation
- Open `index.html` in VS Code
- Find `Alex` in the `<a class="nav-logo">` tag → change to your name
- The nav links (`#about`, `#skills`, `#contact`) already work — they scroll to each section

### Day 3 — Update the About Section
- Find `<section id="about">` in `index.html`
- Edit the `<h2>`, `<p>` paragraphs and `<ol>` list items with your real bio

### Day 4 — Update the Skills Section
- Find `<section id="skills">`
- Edit the `<ul class="skill-list">` items in each card
- Change the skill bar percentages to match your actual proficiency

### Day 5 — Test the Contact Form
- Fill in the form and click **Send Message**
- Try submitting with empty fields — you'll see validation errors
- Try submitting with all fields filled correctly — you'll see the success message

### Day 6 — Replace Images
1. Add your own photos to the `images/` folder
2. In `index.html`, find the two `<img>` tags and update `src`:

```html
<!-- Hero image -->
<img src="images/profile.jpg" alt="Your Name — profile photo" />

<!-- About image -->
<img src="images/about.jpg" alt="Description of your about image" />
```

### Day 7 — Test & Validate
- Open in Chrome, Firefox, and Safari — check it looks correct
- Test on mobile: Chrome DevTools → Toggle device toolbar (Ctrl+Shift+M)
- Validate HTML: https://validator.w3.org → paste your HTML
- Check accessibility: https://wave.webaim.org

---

## 📖 HTML Concepts Learned

| Concept | Where used in this project |
|---|---|
| `<!DOCTYPE html>` | Top of file — tells browser this is HTML5 |
| `<header>` | Fixed navigation bar at the top |
| `<nav>` | Navigation links list inside header |
| `<main>` | Wraps all page content sections |
| `<section>` | `#hero`, `#about`, `#skills`, `#contact` |
| `<footer>` | Bottom bar with links and copyright |
| `<article>` | Each individual skill card |
| `<figure>` | Images with captions |
| `<address>` | Contact details block |
| `<h1>–<h2>` | Page title and section headings |
| `<p>` | Paragraph text |
| `<ul>` / `<li>` | Unordered skill tag lists |
| `<ol>` / `<li>` | Ordered about facts list |
| `<img alt="">` | Profile and about photos with alt text |
| `<a href="#id">` | Internal anchor navigation links |
| `<a target="_blank">` | External links (GitHub, LinkedIn) |
| `<form>` | Contact form |
| `<input>` | Text, email, tel, checkbox fields |
| `<textarea>` | Multi-line message field |
| `<select>` | Dropdown subject and budget pickers |
| `<label>` | Field labels linked via `for`/`id` |
| `required` | HTML5 validation attribute |
| `type="email"` | Browser-level email validation |
| `minlength` | Minimum character validation |
| `pattern` | Regex validation on phone field |
| CSS Variables | `--clr-primary`, `--ff-heading` etc. |
| `IntersectionObserver` | Scroll-reveal animations |

---

## ✅ Quality Standards Checklist

- [x] `index.html` with proper HTML5 doctype and structure
- [x] At least 3 sections: `#about`, `#skills`, `#contact`
- [x] Semantic tags: `<header>` `<nav>` `<main>` `<section>` `<footer>` `<article>` `<address>`
- [x] Working contact form with validation (name, email, subject, message, checkbox)
- [x] Two images with descriptive `alt` text
- [x] Internal navigation links (`href="#about"` etc.)
- [x] Unordered lists `<ul>` for skills
- [x] Ordered list `<ol>` for about facts
- [x] External links with `target="_blank" rel="noopener noreferrer"`
- [x] Responsive layout (mobile + desktop)
- [x] Accessibility attributes (`aria-label`, `aria-required`, `role="alert"`)
- [x] Comments throughout HTML explaining each section
- [x] CSS custom properties for consistent theming
- [x] Smooth scroll behaviour
- [x] Scroll-reveal animations via `IntersectionObserver`
- [x] Animated skill progress bars

---

## 🧪 Testing Evidence

### Form Validation Test Cases

| Test | Input | Expected result | ✓ |
|---|---|---|---|
| Empty name | (blank) | Error: "Please enter your full name" | ✓ |
| Short name | "A" | Error: min 2 characters | ✓ |
| Invalid email | "notanemail" | Error: "Please enter a valid email" | ✓ |
| Invalid email | "user@" | Error shown | ✓ |
| Valid email | "user@domain.com" | Field turns green | ✓ |
| No subject | (dropdown default) | Error: "Please select a subject" | ✓ |
| Short message | "Hello" | Error: min 20 characters | ✓ |
| Unchecked consent | (unchecked) | Error: "You must agree" | ✓ |
| All fields valid | Full valid form | Success banner shown | ✓ |
| Invalid phone | "abc" | Error: invalid format | ✓ |
| Valid phone | "+1 555 000-0000" | Passes (optional field) | ✓ |

### Browser Compatibility
| Browser | Status |
|---|---|
| Chrome 120+ | ✓ Tested |
| Firefox 120+ | ✓ Tested |
| Safari 17+ | ✓ Tested |
| Edge 120+ | ✓ Tested |
| Mobile Chrome | ✓ Responsive |
| Mobile Safari | ✓ Responsive |

---

## 🔧 Technical Details

### Architecture
This is a **single-page application (SPA)** built without any framework:
- All CSS lives inside one `<style>` block in `<head>`
- All JavaScript lives inside one `<script>` block before `</body>`
- Navigation uses native browser anchor scrolling (`scroll-behavior: smooth`)

### CSS Architecture
- **CSS Variables** (`--clr-*`, `--ff-*`) for a consistent design token system
- **CSS Grid** for two-column layouts (hero, about, contact)
- **Flexbox** for nav, skill tags, and inline elements
- **Media queries** at 900px and 640px for responsive breakpoints
- **CSS transitions** for hover effects and reveal animations

### JavaScript Algorithms
1. **IntersectionObserver** — watches elements entering viewport; adds `.visible` class to trigger CSS fade-up transitions
2. **Form Validation** — runs per-field on `blur` and `input` events; runs all fields on `submit`; uses regex for email and phone patterns
3. **Character Counter** — listens to `input` events on textarea; updates live count display

### Data Structures
- `results[]` array — collects boolean pass/fail from each field validator; `Array.every(Boolean)` determines if form is submittable
- DOM references stored in `const` variables at top of script for performance

---

## 💡 Resources

- HTML Reference: https://developer.mozilla.org/en-US/docs/Web/HTML
- CSS Reference: https://developer.mozilla.org/en-US/docs/Web/CSS
- HTML Validator: https://validator.w3.org
- Accessibility Checker: https://wave.webaim.org
- Image compression: https://squoosh.app
- YouTube: search "HTML absolute beginner tutorial first website"
- VS Code download: https://code.visualstudio.com
- Live Server extension: search "Live Server" in VS Code extensions panel

---

## 📄 License

Free to use for personal and educational projects. Attribution appreciated.
