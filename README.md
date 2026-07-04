# Portfolio Website

A fast, minimal, single-page portfolio built with plain HTML, CSS, and
JavaScript — no build tools, no frameworks. Just open the files and edit.

```
├── index.html      ← all the content (text, projects, links)
├── css/styles.css  ← all the styling (colors, fonts, layout)
├── js/main.js      ← small interactions (theme toggle, menu, animations)
├── assets/         ← images, favicon, project screenshots
└── .nojekyll       ← tells GitHub Pages to serve the files as-is
```

---

## 1. Make it yours (start here)

Open **`index.html`** and search for **`EDIT:`** — every spot you should
change is marked. Work top to bottom:

1. **Your details** — name, tab title, description (top of the file).
2. **Hero** — your headline and one-line intro.
3. **Projects** — replace the three placeholder projects. To add another,
   copy one `<article class="work-card">…</article>` block and paste it.
4. **About** — your story and skills.
5. **Services** — what you offer.
6. **Contact** — your email (already set to `jjcalh@gmail.com` — change the
   two places if needed) and social links.

### Add project screenshots

Drop an image into `assets/` (e.g. `assets/project-one.jpg`), then in
`index.html` replace the placeholder thumbnail:

```html
<!-- from this -->
<div class="work-thumb work-thumb--a"><span>◈</span></div>

<!-- to this -->
<img class="work-thumb" src="assets/project-one.jpg" alt="Project One screenshot" />
```

### Change the colors

In `css/styles.css`, near the top, edit `--accent` (used in both the light
and dark `:root` blocks). Everything else re-skins automatically.

---

## 2. Preview it locally

Just double-click `index.html` to open it in your browser. That's it.

(Optional, if you have Python installed, you can run a little server so links
behave exactly like they will live:)

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

---

## 3. Publish it free with GitHub Pages

1. Push this repo to GitHub (see below).
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Pick the branch (e.g. `main`) and folder **`/ (root)`**, then **Save**.
5. Wait ~1 minute — your site goes live at
   `https://<your-username>.github.io/<repo-name>/`.

---

## 4. Connect your custom domain

You already have a domain — here's how to point it at the site:

1. Create a file named **`CNAME`** in this folder (no extension) containing
   **only** your domain, for example:

   ```
   www.yourdomain.com
   ```

2. At your domain registrar, add these DNS records:

   - A **CNAME** record: host `www` → value `<your-username>.github.io`
   - Four **A** records for the root/apex domain (`@`) pointing to GitHub's IPs:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`

3. Back in **Settings → Pages**, enter your domain under **Custom domain**
   and tick **Enforce HTTPS** once it's available.

DNS changes can take a little while (minutes to a few hours) to take effect.

---

## Notes

- The dark/light theme follows the visitor's system setting and remembers
  their choice via the toggle in the header.
- Everything is responsive and accessible (keyboard navigation, reduced-motion
  support, semantic HTML).
- No dependencies means nothing to update or break — it'll just keep working.
