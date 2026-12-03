# Deploying the Regify Aura Advisory site

The site is plain HTML, CSS and a little JavaScript. There is nothing to build
and no server to run. Any static host will serve this folder as-is.

---

## Fastest way to get it live (about two minutes, free)

**Netlify Drop** — no account needed to try it.

1. Go to https://app.netlify.com/drop
2. Drag the whole `site` folder onto the page.
3. You get a live URL immediately, something like
   `random-name-123.netlify.app`.
4. Create a free account to keep it, then **Site settings → Change site name**
   to pick something like `regify-aura-advisory.netlify.app`.
5. To use your own domain: **Domain management → Add a domain**, then point
   your registrar's nameservers or add the CNAME record Netlify shows you.
   HTTPS is issued automatically and is free.

`netlify.toml` is already in the folder. It sets caching and security headers,
so nothing else needs configuring.

### Other free hosts, same drag-and-drop idea

| Host | How | Custom domain | Notes |
|---|---|---|---|
| Netlify | Drag the folder to app.netlify.com/drop | Free | Config file already included |
| Cloudflare Pages | Upload the folder in the dashboard | Free | Fastest global network |
| Vercel | Drag the folder, or connect a repo | Free | Built for this |
| GitHub Pages | Push the folder to a repo, then **Settings → Pages** | Free | Needs a GitHub account |

All four give free HTTPS. None of them need a build step for this site.

---

## Before you go live, replace these

Search every file for `REPLACE`:

1. **`YOUR-DOMAIN.com`** — appears in `sitemap.xml`, `robots.txt`, and the
   social-sharing tags in each page's `<head>`. Swap in the real domain so
   link previews and Google indexing work.
2. **Postal address** — still `000 Street Name, Suite 000` on the contact page
   and in every footer.

Phone (`+91 90002 55763`) and email (`regifyauraadvisory@gmail.com`) are live
and correct across all 16 pages.

### After the domain is live

- Submit `sitemap.xml` at https://search.google.com/search-console
- Test a link preview at https://www.opengraph.xyz

---

## Forms: what you have, and the free alternatives

### What is already working

The contact page embeds your **Google Form** (the "Info Request" form at
`forms.gle/a7j1fESDs7FKZeAp8`). This is already the free answer:

- **Cost:** free, with no submission cap.
- **Where replies go:** the Google Form's own response sheet, plus email
  notifications if you switch them on (open the form → **Responses** → the
  three-dot menu → **Get email notifications for new responses**).
- **To change the questions:** edit the form in Google Forms. The website
  updates itself; you do not touch the code.

The only downsides are cosmetic: the embed carries Google's styling rather than
the site's, and it adds an iframe to the page.

### If you want a form that matches the site's design

Swap the embed for a normal HTML form pointed at a free form backend. These are
the current free tiers (checked November 2026 — verify before you commit, they
change):

| Service | Free allowance | Catch |
|---|---|---|
| **Web3Forms** | 250 submissions/month, unlimited forms | Email delivery only, no stored dashboard copy |
| **Netlify Forms** | Unlimited on current credit-based plans | Only works if the site is hosted on Netlify |
| **FormSubmit** | Unlimited | Email only, no account, fewest features |
| **Formspree** | 50 submissions/month | Smallest free tier; 30-day archive |

**If you host on Netlify**, Netlify Forms is the least work. Replace the
`<div class="gform">…</div>` block in `contact.html` with:

```html
<form class="form" name="enquiry" method="POST" data-netlify="true">
  <input type="hidden" name="form-name" value="enquiry">
  <div class="form__row">
    <div class="field">
      <label for="name">Full name</label>
      <input type="text" id="name" name="name" required>
    </div>
    <div class="field">
      <label for="company">Company</label>
      <input type="text" id="company" name="company">
    </div>
  </div>
  <div class="field">
    <label for="email">Work email</label>
    <input type="email" id="email" name="email" required>
  </div>
  <div class="field">
    <label for="phone">Phone</label>
    <input type="tel" id="phone" name="phone">
  </div>
  <div class="field">
    <label for="message">About your programme</label>
    <textarea id="message" name="message"></textarea>
  </div>
  <button type="submit" class="btn btn--solid">Send enquiry</button>
</form>
```

Then in Netlify: **Forms → enable form detection**, and add your email under
**Form notifications**. The `.form`, `.field` and `.btn` styles already exist,
so it will match the rest of the site.

**For any other host**, use Web3Forms: sign up, copy your access key, and use
the same markup with `action="https://api.web3forms.com/submit"`,
`method="POST"`, and a hidden field
`<input type="hidden" name="access_key" value="YOUR-KEY">`.

Keeping the Google Form is a perfectly good decision. Only switch if the
mismatched styling bothers you.

---

## What is in the folder

```
index.html                        Home
about.html                        About
services.html                     Services hub (all 12)
contact.html                      Contact + embedded Google Form
404.html                          Not-found page, links to everything
12 service pages                  regulatory-submission.html, etc.

images/                           All photography and diagrams
regify-logo-mark.png              Monogram, transparent
regify-logo-full.png              Full lockup, transparent
favicon-32.png, icon-512.png, apple-touch-icon.png
og-image.jpg                      Social sharing card

sitemap.xml, robots.txt           Search engines
netlify.toml                      Headers and caching
README.txt                        Design system and WordPress import notes
```

Images are referenced as ordinary files, so browsers cache them across pages.
Each page is roughly 40–60 KB.

---

## If you import into WordPress / UiCore instead

See `README.txt` — it lists the colour variables, the two fonts and their
weights, and how the CSS is organised.
