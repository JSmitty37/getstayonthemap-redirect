# getstayonthemap-redirect

Forwards getstayonthemap.com and www.getstayonthemap.com to https://wasatchgrowthgroup.com/gbp/ using GitHub Pages (free HTTPS certificate).

- `index.html` and `404.html` redirect every path to the GBP page.
- `CNAME` sets the custom domain.

DNS (Namecheap) points the apex at GitHub Pages A records and `www` at `jsmitty37.github.io`. Email records (MX, SPF, DKIM, DMARC) for getstayonthemap.com are separate and must not be changed.
