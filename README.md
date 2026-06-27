# DeadLands Bot — Legal Pages

Ready-to-host **Terms of Service** and **Privacy Policy** pages for the DeadLands
Discord bot. Pure static HTML/CSS — no build step, no dependencies, no tracking.

```
deadlands-legal/
├─ index.html      ← landing page (links to both)
├─ terms.html      ← Terms of Service   → use this URL in the Discord portal
├─ privacy.html    ← Privacy Policy     → use this URL in the Discord portal
├─ style.css       ← shared western/parchment theme
├─ terms.md        ← plain-text copy (Markdown)
└─ privacy.md      ← plain-text copy (Markdown)
```

Fonts load from Google Fonts over HTTPS; everything else is self-contained.

---

## Option A — GitHub Pages (free, recommended)

1. Create a new public repo, e.g. `deadlands-legal`.
2. Upload the contents of this folder to the repo root.
3. **Settings → Pages → Build and deployment → Source:** *Deploy from a branch*,
   branch `main`, folder `/ (root)`. Save.
4. Wait ~1 minute. Your URLs will be:
   - Terms:   `https://<username>.github.io/deadlands-legal/terms.html`
   - Privacy: `https://<username>.github.io/deadlands-legal/privacy.html`

## Option B — Cloudflare Pages (free)

1. Push this folder to a Git repo (GitHub/GitLab) **or** use *Direct Upload*.
2. Cloudflare dashboard → **Workers & Pages → Create → Pages**.
3. No framework — set **Build command:** *(empty)*, **Output directory:** `/`.
4. Deploy. You get a `*.pages.dev` URL; map a custom domain if you have one.

## Custom domain (optional)

If you own `deadlands-rp.com`, point it at your host and the URLs become:
- `https://deadlands-rp.com/terms`  (rename `terms.html` → `terms/index.html`, or use a clean-URL host)
- `https://deadlands-rp.com/privacy`

On GitHub Pages, add a `CNAME` file containing `deadlands-rp.com` and configure DNS.

---

## Add to the Discord Developer Portal

1. Go to <https://discord.com/developers/applications> → select your bot.
2. **General Information** tab:
   - **Terms of Service URL** → your `terms.html` link
   - **Privacy Policy URL** → your `privacy.html` link
3. Save Changes.

Discord requires these to be **public, reachable URLs** — verify each opens in an
incognito window before saving.

---

## Editing

- Update the copy directly in `terms.html` / `privacy.html` (and the `.md` mirrors).
- Bump the **Last Updated** date in the `.stamp` element near the top of each page.
- All colors, fonts, and spacing live as CSS variables at the top of `style.css`.

> Note: these documents are a solid starting point for a hobby/community bot. They
> are **not legal advice** — if you process data for users in the EU/EEA, UK, or
> California, review GDPR/CCPA obligations or consult a professional.
