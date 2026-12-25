# 1DMD General Contracting

Business website for [1DMD General Contracting Inc.](https://1dmdgeneralcontracting.com/), a residential and commercial contractor serving Maryland, Washington, D.C., and Northern Virginia.

Live site: https://1dmdgeneralcontracting.com/

## Preview

Desktop homepage:

![Desktop homepage of the 1DMD website](docs/preview-desktop.png)

Mobile homepage:

![Mobile homepage of the 1DMD website](docs/preview-mobile.png)

## Features

- Home, Services, and Our Work pages with a shared layout
- Responsive navigation, stacked sections on smaller screens, and a sticky call button on phones
- Before-and-after photo sliders on the homepage and Our Work page
- Filterable project gallery with a lightbox for larger photos
- Job videos on Our Work, plus extra project cards the owner can add from the editor
- Estimate form that saves requests and emails the owner
- Password-protected owner login, project editor, and estimate inbox
- SEO basics: page titles, meta descriptions, Open Graph tags, JSON-LD, `sitemap.xml`, and `robots.txt`

## Tech stack

- HTML, CSS, and vanilla JavaScript
- Node.js 22 and Express 5
- JSON files for the public gallery, saved projects, and estimate requests
- Render config in `render.yaml`, including a persistent disk for project data

## Project structure

```
index.html          Home page
services.html       Residential and commercial service lists
our-work.html       Gallery, before-and-after sliders, and job videos
login.html          Owner sign-in
admin.html          Project editor and estimate inbox
site.js             Menu, lightbox, gallery, and sliders
style.css           Layout and responsive styles
server.mjs          Express server, login, and APIs
gallery.json        Public project photos and categories
media/              Logo, work photos, and job videos
docs/               README screenshots
render.yaml         Render web service config
.env.example        Local environment template
```

## Run locally

Requires Node.js 22 or newer.

```bash
cp .env.example .env
```

Edit `.env` and set `ADMIN_PASSWORD` to at least 16 characters. The other example values are fine for local use:

- `ADMIN_USER` — owner username
- `ESTIMATE_EMAIL` — inbox that receives estimate requests
- `PUBLIC_ORIGIN` — site origin used for form checks (`http://127.0.0.1:3000` locally)

```bash
npm install
npm start
```

The site runs at http://127.0.0.1:3000. Owner login is at http://127.0.0.1:3000/login.

The server reads `.env` on startup. Saved projects and estimate requests are written to `data/`, which is gitignored.
