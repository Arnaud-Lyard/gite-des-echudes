# Gîte des Echudes

Source code of the website for **Gîte des Echudes**, a guest house in Saint-Étienne-sur-Chalaronne (Ain, France), between the Dombes, the Beaujolais and the Val de Saône. The gîte welcomes 2 to 6 guests in the owners' house, with an independent entrance.

🌐 Live site: [gitedesechudes.fr](https://gitedesechudes.fr)

## About the project

The site was originally built on WordPress. It has been redesigned and rebuilt as a fully static website with **Bootstrap 5**: no backend, no database and no build step. This makes it fast, cheap to host and easy to maintain.

The site content is in French.

## Pages

| File | Page | Content |
| --- | --- | --- |
| `index.html` | Accueil (Home) | Introduction to the gîte, photo carousel, overview of services |
| `descriptif.html` | Descriptif | Living spaces: bedrooms, bathroom, kitchen, lounge, terrace, garden |
| `situation.html` | Situation | Location and access, near Mâcon and Châtillon-sur-Chalaronne |
| `tarifs.html` | Tarifs | Pricing and services |
| `a-visiter.html` | À visiter | Places to visit nearby (Dombes ponds, Beaujolais, Cluny, Brou, Solutré…) |
| `contact.html` | Contact | Contact and booking information |
| `mentions-legales.html` | Mentions légales | Legal notice |
| `polithique-de-confidentialite.html` | Politique de confidentialité | Privacy policy |

## Tech stack

- **HTML5 / CSS3**: one HTML file per page, with shared styles in `style.css`
- **Bootstrap 5.1.3**: layout, responsive navbar and carousel, loaded from the jsDelivr CDN
- **Google Fonts**: Playfair Display for headings, Nunito Sans for body text
- **SEO**: meta descriptions, canonical URLs, Open Graph and Twitter cards, Schema.org `BedAndBreakfast` structured data (JSON-LD), `sitemap.xml` and `robots.txt`

## Project structure

```
.
├── index.html                          # Home page
├── descriptif.html                     # Description of the gîte
├── situation.html                      # Location
├── tarifs.html                         # Pricing
├── a-visiter.html                      # Things to see nearby
├── contact.html                        # Contact
├── mentions-legales.html               # Legal notice
├── polithique-de-confidentialite.html  # Privacy policy
├── style.css                           # Custom styles
├── img/                                # Photos, icons (iconmonstr SVGs)
│   └── logo/                           # Logo and favicon
├── sitemap.xml                         # Sitemap for search engines
├── robots.txt                          # Crawler rules
├── CNAME                               # Custom domain (gitedesechudes.fr)
└── deploy-production.sh                # Production deployment script
```

## Running locally

There is nothing to install or build. Serve the repository root with any static web server, for example:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

Using a local server rather than opening the files directly keeps root-relative paths such as the favicon (`/img/logo/...`) working.

## Deployment

The `main` branch is the production version of the site.

`deploy-production.sh` is meant to be run on the production server, from the site's directory. It syncs the working copy with `origin/main`:

```bash
./deploy-production.sh
```

> ⚠️ The script runs `git reset --hard` and `git clean -f -d`. Any local change or untracked file on the server is discarded.

The `CNAME` file sets the custom domain `gitedesechudes.fr` for hosting on GitHub Pages.

When you add or rename a page, also update `sitemap.xml`, including the `<lastmod>` dates.

## Credits

- Website development: Prochainweb
- Icons: [iconmonstr](https://iconmonstr.com)
