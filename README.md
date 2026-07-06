# LOOM LABEL

A premium, black & white one-page website for the clothing brand **LOOM LABEL** — built with plain HTML, CSS, and JavaScript (no frameworks, no build step).

## Structure

```
loom-label/
├── index.html        All sections: Home, Drop, About, Journal, Contact
├── css/
│   └── style.css      Design system + layout + responsive rules
├── js/
│   └── script.js       Nav, scroll reveal, marquee, form, header state
└── README.md
```

## Features

- Fixed navigation with animated mobile menu
- Full-bleed hero with outline typography and scroll cue
- Infinite marquee strip
- Product "drop" grid with clothing-tag-style metadata cards
- Brand philosophy statement section
- About section with three pillars (Material / Construction / Silhouette)
- Journal grid (4 editorial entries)
- Contact section with a working `mailto:` form fallback
- Floating WhatsApp button linked to **+92 349 1922546**
- Scroll-triggered reveal animations (respects `prefers-reduced-motion`)
- Fully responsive from ~360px mobile up to large desktop
- Zero dependencies — only Google Fonts are loaded externally

## Before you launch

1. **Email address** — the site currently points to `hello@loomlabel.com` in two places:
   - `index.html` (the "Email" contact method + the `mailto:` link)
   - `js/script.js` (the contact form's mailto fallback)

   Replace both with your real inbox address.

2. **WhatsApp number** — the number `03491922546` has been converted to the international
   WhatsApp link format `https://wa.me/923491922546` (Pakistan country code `92`, leading `0` dropped).
   This appears in three places: the nav "Enquire" button, the drop CTA, the contact section,
   and the floating WhatsApp button. Update all instances if the number changes.

3. **Copy & imagery** — the "drop" and "journal" sections use placeholder woven-texture
   swatches instead of real photography, so the site works without any image assets.
   Swap `.drop-visual` and `.about-frame` for real `<img>` tags whenever you have
   lookbook photography ready — the layout and hover effects will keep working as-is.

## Running locally

No build tools needed. Either:

- Open `index.html` directly in a browser, or
- Serve it locally for the most accurate experience:
  ```bash
  npx serve .
  # or
  python3 -m http.server
  ```

## Deploying to GitHub Pages

1. Create a new GitHub repository (e.g. `loom-label`).
2. Push this folder's contents to the repository root:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: LOOM LABEL site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/loom-label.git
   git push -u origin main
   ```
3. In the repository on GitHub, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, select **Deploy from a branch**.
5. Choose the **main** branch and **/ (root)** folder, then **Save**.
6. GitHub will publish the site at:
   ```
   https://<your-username>.github.io/loom-label/
   ```
   (it can take a minute or two for the first deploy to go live).

No further configuration is required — there's no build step, backend, or environment
variables involved.
