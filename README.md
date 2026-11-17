# BSS Technologies: structured data (JSON-LD) for /cathodic-protection and /corrosion-monitoring

## Files

| File | What it is | Where it goes |
|---|---|---|
| `sitewide-organization-website.html` | Company details (`Organization` + `WebSite`) | **Every page**, from the shared layout. Replaces the existing Organization/WebSite script. |
| `cathodic-protection.html` | Page details: `WebPage`, `BreadcrumbList`, `Service` (7 sub-services), `FAQPage` (14 Q&As) | **Only** https://bsstechnologies.com/cathodic-protection |
| `cathodic-protection.json` | Same as above, raw JSON without the `<script>` tags | For generating it from the CMS instead of pasting |
| `corrosion-monitoring.html` | Page details: `WebPage`, `BreadcrumbList`, `Service` (5 solutions + 3 related products), `FAQPage` (10 Q&As) | **Only** https://bsstechnologies.com/corrosion-monitoring |
| `corrosion-monitoring.json` | Same as above, raw JSON without the `<script>` tags | For generating it from the CMS instead of pasting |

## Implementation (Next.js)

1. Put the site-wide block in the root layout so it renders on every page. Remove the current Organization/WebSite script so there's only one.
2. On each page (`/cathodic-protection`, `/corrosion-monitoring`), render that page's block and **remove the existing `BreadcrumbList` script** (each file contains a replacement).
3. Render JSON-LD on the server, in the initial HTML:
   ```tsx
   <script
     type="application/ld+json"
     dangerouslySetInnerHTML={{ __html: JSON.stringify(data) }}
   />
   ```
4. Both blocks link to each other through `@id` values (`https://bsstechnologies.com/#organization`, `#website`). Keep those URLs exactly as they are.

## Required page fix: FAQ answers

This applies to both pages. On `/corrosion-monitoring`, the same applies to the four inactive "Our Comprehensive Corrosion Monitoring Solutions" tabs: only the first tab's (RCA) content is in the HTML.

The FAQ accordion (Radix) leaves the answer areas empty in the HTML until a user opens them. The `FAQPage` schema must match content that's on the page. Render the answers in the HTML while they're collapsed (for example with Radix `forceMount` plus CSS hiding). If the FAQ text on the page changes, update the schema to match word for word.

## Validate after deploy

- Google Rich Results Test: https://search.google.com/test/rich-results
- Schema.org validator: https://validator.schema.org/
- Check there is exactly **one** `Organization` and **one** `BreadcrumbList` on the page.
