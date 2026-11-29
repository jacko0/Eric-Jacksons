# Eric Jacksons Ltd website

Source for https://ericjacksons.co.uk, built with Jekyll and published by GitHub Pages. This README is for the repo only and is excluded from the website.

## Pages

| File | URL |
| --- | --- |
| `index.md` | `/` |
| `services.md` | `/services/` |
| `about.md` | `/about/` (the old `/HISTORY.html` redirects here) |
| `contact.md` | `/contact/` |
| `404.md` | not-found page |

Phone, email, social links and the Yell/Google links live in `_config.yml`, so change them once there. Layout is `_layouts/default.html`, styles are `_includes/style.css`, and structured data (Electrician / LocalBusiness) is `_includes/schema.html`.

## Preview locally

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Open TODOs

Search the files for `TODO(Steve)`:

- Company registered number, registered office and VAT number in the footer (`_layouts/default.html`).
- Check the services list matches what is offered (`services.md`).
- Check the history and the "oldest established business" claim (`about.md`).
- Optional: NICEIC registration number. Confirm the business is on the Approved Contractor scheme (the logo used is that scheme's mark). Official high-resolution logos are only in the NICEIC customer portal marketing kit (https://niceic.com/views/niceic-logo/); the file in `assets/img/niceic-approved-contractor.png` was taken from NICEIC's public Approved Contractor scheme page.

## Notes

- `CNAME` keeps the custom domain. Don't delete it.
- `_archive/` holds old files not used on the site (old shop-hours image, team photo, old SVG logo). It is excluded from the build.
- No cookies, no analytics, no external fonts or scripts.
