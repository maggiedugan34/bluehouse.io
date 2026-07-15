# Nutritionist Website — Jekyll + GitHub Pages

A four-page website for a solo nutrition practice: **Home · Services · Scheduling · Provider**.
Built with Jekyll so GitHub Pages builds and hosts it automatically — no build tools needed on your machine.

## Deploy to GitHub Pages (5 minutes)

1. Create a new repository on GitHub (e.g. `nutrition-site`). For a `https://username.github.io` address, name the repo exactly `username.github.io`.
2. Push these files to the repo's `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git remote add origin https://github.com/USERNAME/REPO.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / (root) → Save**.
4. Wait ~1 minute. The site is live at `https://USERNAME.github.io/REPO/`.
5. **Important if the repo is NOT named `username.github.io`:** open `_config.yml` and set `baseurl: "/REPO"` (with the leading slash), then push again. This keeps CSS and links working.

### Custom domain (optional)
Settings → Pages → Custom domain. Add the domain, follow GitHub's DNS instructions, and set `url:` in `_config.yml` to the domain. Leave `baseurl: ""`.

## Customize the site

Almost everything personal lives in **`_config.yml`** — name, credentials, email, phone, location, Instagram, and the booking link. Edit that one file and it updates every page.

Then work through the pages and replace anything marked `[Edit this]` or `[Placeholder]`:

| File | Page |
|---|---|
| `index.html` | Home |
| `services.html` | Services (prices, insurance list) |
| `scheduling.html` | Scheduling (embed the real booking widget) |
| `provider.html` | Provider bio & credentials |

### Photos — no code edits needed
The pages already point at two image files. Just replace them with real photos **using the same filenames** (in the GitHub repo: open `assets/img`, click "Add file → Upload files", and upload photos named exactly):

- `maggie.jpg` — the main headshot (used on the Home hero and the Meet Maggie page; portrait orientation works best)
- `maggie-casual.jpg` — a more casual photo (used in the "Hi, I'm Maggie" section on Home; roughly square works best)

The logo lives at `assets/img/logo.svg` — a vector recreation of the Blue House Nutrition mark. If you have the original logo file, you can drop it in as `assets/img/logo.svg` (or update the filename referenced in `_includes/header.html`).

### Booking widget
On `scheduling.html`, replace the dashed placeholder box with the embed snippet from your scheduler. **Practice Better** or **Healthie** are built for dietitians (HIPAA-compliant intake forms, telehealth, superbills); **Calendly**/**Acuity** are simpler and fine for discovery calls. Also update `booking_url` in `_config.yml`.

> **HIPAA note:** if the site collects any health information (intake forms), use a HIPAA-compliant tool for those forms — don't build them as plain web forms.

### Colors & fonts
All colors are CSS variables at the top of `assets/css/style.css` (`--pine`, `--sage`, `--accent`, …). Change them there and the whole site follows. Fonts are Fraunces (headings) + Inter (body), loaded from Google Fonts in `_layouts/default.html`.

## Run locally (optional)

```bash
gem install bundler
bundle install
bundle exec jekyll serve
# → http://localhost:4000
```

Not required — pushing to GitHub is enough to build and deploy.

## Structure

```
_config.yml          # site settings: names, contact info, booking link
_layouts/default.html    # page shell (head, fonts, header/footer)
_includes/header.html    # nav bar + Book CTA
_includes/footer.html    # contact, links, disclaimer
index.html           # Home
services.html        # Services  → /services/
scheduling.html      # Scheduling → /scheduling/
provider.html        # Provider  → /provider/
assets/css/style.css # all styling (colors are CSS variables at the top)
assets/img/          # put photos here
```
