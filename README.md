# Writeit – Health & Social Care Tutor Support Website

A single-file website for **Writeit**, a UK-based private tutor and assessor support service specialising in Health and Social Care qualifications at Level 1 through to Level 7.

---

## Files

| File | Description |
|------|-------------|
| `writeit.html` | The complete website — everything is self-contained in this one file |
| `README.md` | This file |

---

## What's on the site

- **Navigation** — sticky header with links to all sections and a contact CTA
- **Hero** — headline, level pills (Level 1–7), and a qualifications sidebar
- **Trust strip** — key confidence signals for prospective students
- **Services** — six service cards covering: Assignment Guidance, Research Support, Proofreading & Editing, AI Content Reduction, Work Cleaning, and Assessor Coaching
- **Levels** — dedicated cards for every qualification level from BTEC L1/2 through to MSc/MA L7
- **Why Writeit** — four key differentiators alongside three student testimonials
- **How It Works** — a five-step process timeline
- **FAQ** — six interactive accordion questions specific to HSC students
- **Contact / CTA** — direct email links to writeit.student@gmail.com
- **Footer** — full navigation, contact, and legal links

---

## How to go live

### Option 1 — Netlify Drop (easiest, free)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop `writeit.html` onto the page
3. Your site is live instantly at a Netlify URL (e.g. `random-name.netlify.app`)
4. Optionally connect a custom domain in Netlify's settings

### Option 2 — GitHub Pages (free, good for version control)
1. Create a free account at [github.com](https://github.com)
2. Create a new repository (e.g. `writeit`)
3. Upload `writeit.html` and rename it to `index.html`
4. Go to **Settings → Pages**, set source to `main` branch
5. Your site goes live at `https://yourusername.github.io/writeit`

### Option 3 — Tiiny.host (simplest, no account needed)
1. Go to [tiiny.host](https://tiiny.host)
2. Upload `writeit.html`
3. Get a shareable link within seconds

### Option 4 — Any web host (cPanel, etc.)
1. Log into your hosting control panel
2. Upload `writeit.html` to the `public_html` folder
3. Rename it to `index.html` if you want it to load as the homepage

---

## Adding a custom domain

Once hosted on Netlify or GitHub Pages, you can connect a custom domain (e.g. `writeit.co.uk`):

1. Buy a domain from [Namecheap](https://namecheap.com), [GoDaddy](https://godaddy.com), or [123-reg](https://www.123-reg.co.uk)
2. In your hosting provider's settings, add your custom domain
3. Update your domain's DNS records to point to your host (they'll give you the values)
4. Wait up to 24 hours for DNS to propagate — usually much faster

---

## Customising the site

All content is in `writeit.html`. Open it in any text editor (Notepad, VS Code, etc.) to make changes.

### Things you may want to update

| What | Where to find it |
|------|-----------------|
| Contact email | Search for `writeit.student@gmail.com` — appears in the CTA section and footer |
| WhatsApp button | Add an `<a href="https://wa.me/44XXXXXXXXXX">` button in the `.cta-buttons` div |
| Testimonials | Find the `.tcard` blocks in the "Why Writeit" section |
| Pricing | Not currently shown — add a pricing section if needed |
| Colours | Edit the CSS variables at the top of the `<style>` block (`:root { ... }`) |
| Business name | Search for `Writeit` or `Write<span>it</span>` |
| Copyright year | Find `&copy; 2025 Writeit` in the footer |

### Key colour variables

```css
--teal: #0e6b5e;        /* Primary brand colour */
--teal-mid: #1a8c7a;    /* Hover states */
--teal-light: #e4f4f1;  /* Light teal backgrounds */
--ink: #1a2235;         /* Dark backgrounds & text */
--cream: #f6f4ef;       /* Page sections background */
```

---

## Technical notes

- **No dependencies** — no JavaScript frameworks, no build tools, no npm
- **No backend** — contact is handled via `mailto:` links (email client opens directly)
- **Fonts** — loaded from Google Fonts (Lora + IBM Plex Sans). Requires internet connection to display correctly
- **Responsive** — mobile-friendly layout at breakpoints below 860px
- **FAQ accordion** — powered by ~10 lines of vanilla JavaScript at the bottom of the file
- **Browser support** — works in all modern browsers (Chrome, Firefox, Safari, Edge)

---

## Contact

All enquiries go to: **writeit.student@gmail.com**

Monday – Saturday, 8am – 9pm UK time
