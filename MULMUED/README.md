# MULUMED Trading PLC website

Static website (HTML + CSS), hosted on GitHub Pages.

## Pages
- `index.html` - Home
- `services.html` - Products & Services
- `news.html` - News & Updates (category filter uses a few lines of inline JS)
- `about.html` - About Us
- `contact.html` - Contact form (sent through Formspree) and map
- `404.html` - shown for wrong addresses

## Folders
- `css/global.css` - all shared styles (including the phone/burger menu)
- `css/home.css` - extra styles for the home page only
- `assets/` - images and logo. `assets/unused/` holds images no page uses yet.

## Things to know
- The header and footer are written into every page. If you change the menu or footer, change it in all 5 pages.
- Contact form: the `action` line in `contact.html` must contain the real Formspree form ID.
- Search for `TODO (client)` in the HTML files to find images that are still missing.
