# Rivera's Auto Repair

Website for Rivera's Auto Repair, 4304 Lilburn Industrial Way SW, Lilburn, GA 30047.
It is in English and Spanish, and it is hosted for free with GitHub Pages at https://riveras-auto-repair.github.io/shop/.

- `index.html` is the home page and the quote form.
- `photos/index.html` is the tire photos page.
- `tires/` holds the tire photos (from the tire makers, shown without the wheel).
- `js/` holds the GSAP animation library, served from this site (https://gsap.com/standard-license).
- `favicon-48.png`, `icon-192.png` and `apple-touch-icon.png` are the site icon (browser tabs, search results, phone home screens).

The quote form opens the customer's text or email app with the request already written, addressed to the shop. When `INBOX_URL` in `index.html` is filled in (always refresh the script hash in the page's Content-Security-Policy at the same time, or the whole script stops), the form sends the request to the shop's private inbox script (Google Apps Script, emails the shop) instead, and falls back to the text and email buttons if the script does not confirm. The website itself stores nothing and takes no payments.

Both pages carry a Content-Security-Policy that only runs scripts from this site.
