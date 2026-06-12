# nasar17.github.io — Nasarvali Shaik Portfolio

Personal portfolio website for Nasarvali Shaik — Data Analyst & Data Scientist.
Single static `index.html`, no frameworks, no build step. Live at **https://nasar17.github.io**.

---

## Deploy to GitHub Pages

1. Create a **public** repo on GitHub named exactly **`nasar17.github.io`**
2. In this folder, run:

   ```bash
   git init
   git add index.html README.md .gitignore
   git commit -m "Launch portfolio v1"
   git branch -M main
   git remote add origin https://github.com/Nasar17/nasar17.github.io.git
   git push -u origin main
   ```

3. Go to **Settings → Pages → Source → Deploy from branch → `main` → Save**
4. Wait ~1 minute, then visit **https://nasar17.github.io**

---

## How to preview locally

```bash
python -m http.server 8000
```
Open `http://localhost:8000` in your browser.

---

## Add a new featured project

Each project card in `index.html` is wrapped with a comment:

```html
<!-- PROJECT CARD: copy this block to add a new project -->
<article class="project-card">
  ...
</article>
<!-- END PROJECT CARD -->
```

Copy one of these blocks, paste it inside `.projects-grid`, and update:
- `<h3 class="proj-title">` — project name
- `<p class="proj-year">` — year range
- `<li>` bullets — key outcomes with metrics
- `<span class="tag">` chips — tech stack
- `<!-- PROJECT LINK -->` anchor `href` — your repo URL

---

## How the "More on GitHub" row works

Below the featured cards, a small JS snippet calls the GitHub API:

```
https://api.github.com/users/Nasar17/repos?sort=updated&per_page=100
```

It prefers repos whose **Topics** include **`portfolio`**. To feature a repo:

1. Open the repo on GitHub
2. Click the gear icon next to **About**
3. Under **Topics**, add `portfolio`
4. Save — it appears on the portfolio within seconds (API rate-limit permitting)

If the API call fails or rate-limits, the row stays empty and the four featured cards are unaffected.

---

## After deploying

- Add `https://nasar17.github.io` to your **LinkedIn profile URL** field
- Add it to the header of your resume
