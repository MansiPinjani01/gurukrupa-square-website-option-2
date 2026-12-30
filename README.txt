GURUKRUPA SQUARE MICROSITE

To preview: unzip, then double-click index.html. Keep index.html, img and fonts together.
To go live: upload everything in this folder to any web host. There is nothing to build.

1. CONNECT THE FORM (required before running ads)
   Open index.html, search for LEADS_URL and paste the address that should
   receive enquiries. Each one is sent as a normal form POST with:
   name, mobile, email, enquiry, source (which button was used), plus any
   utm_ tags and fbclid / gclid in the page address.
   The endpoint must reply with a 2xx status and allow requests from your domain.
   While LEADS_URL is empty, nothing is sent and the form says so.

2. META PIXEL
   Paste your Pixel base code before </head>. A "Lead" event then fires
   after each successful enquiry.

3. SHARE IMAGE
   Change img/share.jpg in the og:image tag to its full https:// address.

The digits in fonts/head.woff2 were raised to capital height (font renamed).
Both fonts are under the SIL Open Font License, included in fonts/.
Map drawn from OpenStreetMap data; keep the credit in the location section.
