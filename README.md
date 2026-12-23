# getstayonthemap.com

One-page site for Stay on the Map, a service of Wasatch Growth Group. Plain HTML and CSS, served by GitHub Pages from `main`.
Until Dec 22, 2026 this repo only redirected to https://wasatchgrowthgroup.com/gbp/ (to go back, restore commit 3990d81).

- Every "Book a call" button goes to `https://wasatchgrowthgroup.com/book-a-call/?service=stay-on-the-map`. There is no form, tracking, or phone number here.
- Plan names and scope come from the Service Agreement master. No dollar amounts anywhere on the page, in meta tags, or in schema (Jackson, Dec 22, 2026).
- `styles.css`, logos, and favicons are copies from the wasatch-growth-group repo.
- No street address, legal entity name, ranking promises, made-up numbers, or the word "exclusive".
- Don't change `CNAME`. DNS (Namecheap) points here; the email records (MX, SPF, DKIM, DMARC) are separate and must not be changed.
