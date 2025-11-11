# TechStack — Bootstrap 5 UI (Internship Task)

A clean, modern, **tech-themed** 3‑page site built with **Bootstrap 5** using **defaults only** (no custom CSS).  
Pages: `index.html`, `about.html`, `contact.html` (with live Formspree-ready contact form).

---

## ✅ How I built this (step‑by‑step)
1. Reviewed **Bootstrap 5 Examples** and **Components** (navbar, cards, modals, forms).
2. Sketched a 3‑page layout:
   - **Home**: Navbar → Hero → Features (cards) → Showcase (cards + modals) → CTA → Footer
   - **About**: Services (card), Why Bootstrap? (card), Stats grid, Tech Stack (modal)
   - **Contact**: Bootstrap form with HTML5 validation, consent checkbox, honeypot
3. Used **Bootstrap 5 via CDN** to avoid build tooling and keep it deploy‑ready.
4. Composed pages by **remixing components** (not copying full examples).
5. Ensured **responsiveness** using the grid and spacing utilities.
6. Added **accessibility** basics: labels, landmarks, alt text, focusable controls.
7. Prepared **hosting** for GitHub Pages or Netlify.

---

## 📨 Live contact form (Formspree)
This repo includes a live-ready form in `contact.html`.

1. Go to **https://formspree.io** and create a new project → new form.  
2. Copy your endpoint ID that looks like: `https://formspree.io/f/abcdwxyz`.
3. In `contact.html`, replace:
   ```
   action="https://formspree.io/f/YOUR_FORM_ID"
   ```
   with your actual endpoint URL.
4. Optional: set `_next` to a thank‑you page you host (or remove the field).
5. Deploy, submit a test message, and check the Formspree inbox.

> Alternative: Use **Netlify Forms** by adding `data-netlify="true"` and deploying on Netlify.

---

## 🚀 Run locally
Just open `index.html` in your browser. No build step required.

---

## 🌎 Deploy

### GitHub Pages
1. Create a new GitHub repo and push these files.
2. In **Settings → Pages**, select branch `main` (or `master`) and folder `/root`.
3. Wait for the green check and open: `https://<your-username>.github.io/<repo-name>/`.

### Netlify
1. Go to **https://app.netlify.com** → “Add new site” → “Deploy manually”.
2. Drag‑and‑drop the project folder or connect your GitHub repo.
3. For Netlify Forms, ensure the form has `name="contact"` and `data-netlify="true"` (if you use Netlify instead of Formspree).

---

## 🧭 What I used (sources)
- Bootstrap 5 Components: navbar, cards, modals, forms
- Bootstrap utilities: spacing, grid, ratio, badges, buttons

---

## 📝 Reflection (fill this in for submission)
- **Did I use AI/tools?** Yes — I used ChatGPT for scaffolding and explanations; I verified all components with Bootstrap docs.
- **Challenges faced & solutions:**  
  - Composing components without copying entire examples → sketched sections, then mapped each to Bootstrap components.  
  - Ensuring responsiveness → tested at common breakpoints and used `.row`/`.col-*` patterns.  
  - Live form without backend → integrated Formspree endpoint.
- **Learning outcomes:** Improved understanding of Bootstrap’s grid/utilities, component composition, and deployment flow.
- **Total time taken:** ____ hours (fill your actual effort).

---

## 🧹 Code style & guidelines
- Bootstrap defaults only (no custom CSS).
- Semantic HTML and clear indentation.
- Minimal JavaScript; Bootstrap’s bundle handles interactivity.

---

## 📂 Structure
```
/bootstrap-tech-site
  ├── index.html
  ├── about.html
  ├── contact.html
  └── README.md
```

Good luck with your submission!
