# Amy Metcalfe: practice website

A small static website for a psychotherapy practice. Plain HTML and CSS: no build step, no JavaScript, no cookies, no external fonts or services.

## Pages

- `index.html`: Therapy (home page)
- `about.html`: About me
- `faq.html`: FAQs (fees, location, consultations, frequency, length of therapy)
- `contact.html`: Contact details and a button that opens the enquiry form
- `privacy.html`: Privacy notice (linked from the footer and the contact page)
- `styles.css`: all the styling, shared by every page
- `images/`: photos and the BACP logo

## Preview it locally

From this folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000, or just open `index.html` in a browser.

## Placeholders

There are no unfinished placeholders at the moment. If you add new ones, highlight them with `<mark class="ph">` (or `class="ph-block"` on a paragraph); the styles for these are still in `styles.css`. To list any that remain:

```
grep -n 'class="ph' *.html
```

## Contact form

The Contact page has a button that opens a Google Form, so the site needs no server code and sets no cookies itself. The form link is in `contact.html` (the "Open the contact form" button). If you ever create a new form, replace that link. Keep the form's fields in line with the privacy notice (name, email, optional phone, message), and keep email notifications for new responses switched on in the form's Responses tab.

## Photos

- `images/room.jpg`: your room, wide banner at the top of the Therapy page (check you have permission to use it)
- `images/session.jpg`: you in the room, in the "Where I work" section of the Therapy page
- `images/portrait.jpg`: About page
- `images/bacp-logo.png`: BACP registered member logo, About page (follow BACP's rules for using it)

Resize photos before adding them (around 1800px wide is plenty) and remove location data (EXIF) from any photo you take yourself. Give every image a short `alt` description.

## Before publishing

- Check no yellow placeholders remain.
- Check `privacy.html` matches how you actually work, and update it if you add analytics, cookies or new suppliers. Consider having BACP or your insurer look it over.
- Check the confidentiality wording against BACP and UKCP codes of ethics.
- Open the contact form link in a private window to check that it works.

## Hosting

Any host that serves static files works: GitHub Pages, Netlify, Cloudflare Pages, or any web server. Upload the files in this folder as they are.
