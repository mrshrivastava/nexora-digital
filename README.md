# Nexora Digital — React website

A responsive, static React + Vite marketing website for a digital services and SaaS company.

## Run locally

1. Install Node.js 20+.
2. In this folder run `npm install`.
3. Run `npm run dev` and open the local URL shown by Vite.
4. Run `npm run build` to create the production build in `dist/`.

## Before publishing

Update the contact placeholders in `src/main.jsx`:
- `hello@nexoradigital.in` (shown in the contact section and used by the enquiry form's mailto action)
- `+91 XXXXX XXXXX` and `tel:+910000000000`

The enquiry form is frontend-only. It validates the required fields and opens the visitor's default email app with the enquiry pre-filled; it does not store or submit data to a server. Replace this with an API or form service if you later want submissions collected automatically.

The restaurant photo is loaded from Unsplash and requires an internet connection. Product visuals for Shipwell and Qxerox are CSS-built illustrative dashboard mockups and can be replaced with actual product screenshots when available.

The ₹499 website offer is presented as a starting price and includes a terms/scope disclaimer. Confirm your actual scope and commercial terms before launch.


## SEO included

- Search-friendly page title, meta description, robots directives and canonical URL.
- Open Graph and Twitter metadata for social sharing.
- JSON-LD structured data for the business and visible FAQ content.
- `public/robots.txt`, `public/sitemap.xml`, favicon and web manifest.
- Crawlable FAQ content and accessible labels for illustrative product previews.

## Before going live (important)

1. Confirm that `https://www.nexoradigital.in/` is the final domain. If not, replace it in `index.html`, `public/robots.txt` and `public/sitemap.xml` with the exact production URL (including whether you use `www`).
2. Verify the business email and replace the placeholder phone number in `src/main.jsx`. Add real social profile URLs and a real Open Graph preview image once available.
3. Deploy the site over HTTPS, then add the domain in Google Search Console and Bing Webmaster Tools. Verify ownership, submit `/sitemap.xml`, and request indexing.
4. Connect Google Analytics or another privacy-appropriate analytics tool if you want traffic and conversion measurement.
5. The ₹499/- offer is marked as a starting price; publish the actual scope, inclusions and terms clearly so the offer is not misleading.
6. A static React single-page site can be indexed, but SEO for competitive terms is usually stronger with dedicated, useful pages for Website Development, Shipwell, Qxerox and Restaurant Solutions. Consider prerendering or static-site generation if you expand the site.
