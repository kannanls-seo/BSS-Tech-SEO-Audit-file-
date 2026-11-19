# SEO / AEO / GEO Audit: BSS Technologies: Homepage 360° audit (UAE)

**Target:** https://bsstechnologies.com/  
**Date:** 2026-11-18  
**Environment:** production  
**Stack:** Next.js App Router + Payload CMS (Apache)  
**Input method:** live-url

## Overview

360° audit of the **homepage** for UAE rankings on *cathodic protection company*, *cathodic protection company UAE*, *cathodic protection services*, *corrosion protection systems* and *corrosion protection solutions*. Detected archetype: **Marketing / corporate B2B**. Technically the page is healthy: HTTP 200, self-canonical, indexable, fast server response (TTFB ~0.2 s), crawlable navigation, 0 images without alt. **No Critical findings.**

The homepage is built around *electrochemistry*, a word UAE buyers rarely search. None of the five target phrases appears in the title or H1, *corrosion protection* appears 0 times in the body, and Abu Dhabi and Dubai appear only in the footer. Search visibility for the live domain could not be confirmed even for its own brand name. The page has strong raw material (2000+ projects, 600+ team, 40+ countries, 8 major operator clients, 3 testimonials, 3 named projects), but it isn't framed around the queries you want.

**Keyword strategy decision:** the homepage and /cathodic-protection must not target the same primary phrase. Recommended split: homepage = *cathodic protection company (UAE)* + *corrosion protection systems / solutions*; /cathodic-protection = *cathodic protection services / solutions in UAE*.

**Not audited:** Core Web Vitals (no PageSpeed API key), Google Search Console and real Google.ae rankings (no access; competitor checks used a non-geolocated search API), Google Business Profile. Schema is covered by the separate deliverable already in progress.

## Summary

- Checks run: **82**  |  Passed: **50**  |  Warnings: **20**  |  Failures: **12**

| Metric | Now | Target | Note |
|---|---|---|---|
| Detected archetype | auto | Marketing / corporate B2B (A) | Homepage = brand + money page. No course / event / job / e-commerce checks applied |
| Target phrases in title / H1 | 0 of 5 | 3 of 5 | Title and H1 say 'Electrochemistry' only |
| 'corrosion protection' in body | 0 | 3–4 | Meta description is the only place it appears |
| UAE / Abu Dhabi / Dubai in body | 1 / 0 / 0 | 6+ | Only in the 'Global presence' country list |
| FAQ answers in HTML | 0 of 10 | 10 of 10 | Answers mount only on click |

### Findings by severity

| Severity | Count |
|---|---|
| Critical | 0 |
| High | 4 |
| Medium | 8 |
| Low | 2 |
| Info | 1 |

### Priority list

| # | Severity | ID | Fix |
|---|---|---|---|
| 1 | HIGH | HP-001 | Live domain not visible even for its brand → indexed and recognised as the official site |
| 2 | HIGH | HP-002 | Title and H1 target 'electrochemistry' → title, H1 and hero target the company + corrosion protection phrases in the UAE |
| 3 | HIGH | HP-003 | Homepage and /cathodic-protection chasing the same phrase → one primary phrase per page |
| 4 | HIGH | HP-004 | 10 FAQ answers mount only on click → answers in the HTML, visually collapsed |
| 5 | MEDIUM | HP-005 | UAE presence and credentials missing from the body → UAE, offices, year and certifications stated plainly |
| 6 | MEDIUM | HP-006 | No 'corrosion protection' section → a section that defines BSS's corrosion protection systems |
| 7 | MEDIUM | HP-007 | Wrong project text, unlinked projects, 4× duplicated testimonials → accurate, linked proof |
| 8 | MEDIUM | HP-008 | 17 × 'Know More' → descriptive anchors to every service and product page |
| 9 | MEDIUM | HP-009 | Client logos and video load only in the browser → client names and video in the server HTML |
| 10 | MEDIUM | HP-010 | /home-page still live as a second homepage → 301 to / |
| 11 | MEDIUM | HP-011 | No articles or project pages → content hub that supports the homepage and service pages |
| 12 | MEDIUM | HP-012 | Thin, inconsistent footprint outside the site → verified Business Profile, consistent directory listings, mentions |
| 13 | LOW | HP-013 | Headings used for styling → headings that describe sections |
| 14 | LOW | HP-014 | Small loose ends → linked services, meaningful alt text, own social handle |
| 15 | INFO | HP-015 | Old schema still live → upgraded schema from the delivered package |

---

## Findings

### 1. [HIGH] Live domain not visible even for its brand → indexed and recognised as the official site

**ID:** `HP-001`  |  **Pillars:** SEO | AEO | GEO  |  **Group:** Traditional SEO / Technical  |  **Confidence:** 60  
**Page(s):** https://bsstechnologies.com/  
**Location:** Google index / Search Console  
**Evidence:** Non-geolocated search API (not Google): bsstechnologies.com did not appear for 'BSS Technologies cathodic protection', for 'bsstechnologies.com', or for 'cathodic protection company UAE'; removed staging URLs (bsstech-revamp-cms.vercel.app/sacp, /zinc, /about-us-new) still returned and now 404.

*Before any keyword work pays off, Google has to index bsstechnologies.com and connect it to the BSS Technologies brand.*

**Finding**

In the search API used for this audit, the live domain did not appear even for brand and domain searches, while the old staging copies (now returning 404) still did. That API is not Google, so this must be confirmed in Search Console, but it suggests the new site has not yet replaced the staging copies in search indexes.

The staging hosts now return **404**. That removes them over time, but a 404 throws away whatever ranking signals those URLs had. A **301 redirect** to the matching live URL would pass them to bsstechnologies.com and speed up the switch.

**Current**

```bash
GET https://bsstech-revamp-cms.vercel.app/sacp → 404 (still indexed)
site: search for bsstechnologies.com → not returned (non-Google API)
```

**Fix**

1) Verify bsstechnologies.com as a **Domain property** in Google Search Console and Bing Webmaster Tools. 2) Submit `/sitemap.xml`. 3) URL Inspection → *Request indexing* for `/`, `/cathodic-protection` and `/corrosion-monitoring`. 4) If you can still control the staging hosts, replace the 404s with 301 redirects to the same path on the live domain. If not, use Search Console's Removals tool on the staging URLs (only possible if you verify those hosts). 5) Check `site:bsstechnologies.com` in Google UAE weekly until the main pages show.

```json
// Vercel project for bsstech-revamp-cms (vercel.json)
{
  "redirects": [
    { "source": "/:path*", "destination": "https://bsstechnologies.com/:path*", "permanent": true }
  ]
}
```

**Verify:** Google.ae: site:bsstechnologies.com returns the homepage and service pages; searching 'BSS Technologies' shows bsstechnologies.com first. Search Console > Pages: homepage 'Indexed'.

---

### 2. [HIGH] Title and H1 target 'electrochemistry' → title, H1 and hero target the company + corrosion protection phrases in the UAE

**ID:** `HP-002`  |  **Pillars:** SEO | AEO | GEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 95  
**Page(s):** https://bsstechnologies.com/  
**Location:** <title>, meta description, hero <h1> and supporting text  
**Evidence:** Live <head> + DOM: title 'BSS Technologies - Specialized in Electrochemistry'; h1 'Complete Solution Provider for Electrochemistry'; body counts: 'cathodic protection company' 1, 'cathodic protection services' 0, 'corrosion protection' 0, 'electrochemistry' 7; meta description has a typo ('hypoochlorination').

*The three strongest relevance signals on the page (title, H1, intro text) don't contain any of the five target phrases.*

**Finding**

The title and H1 position BSS around **electrochemistry**. That's accurate for the brand, but almost nobody searches it when they need cathodic protection. *Corrosion protection* appears 0 times on the page, and *cathodic protection company* appears once, inside a sentence that says BSS is moving *away* from being one (“evolving from a specialized cathodic protection company into…”).

The meta description has a typo (*hypoochlorination*) and no location.

**Current**

```html
<title>BSS Technologies - Specialized in Electrochemistry</title>
<meta name="description" content="Electrochemistry and Asset Integrity specialist delivering corrosion protection, hypoochlorination, digital solutions and more across the globe."/>
<h1>Complete Solution Provider for Electrochemistry</h1>
<p>Bringing together electrochemistry, digital technologies and specialist engineering solutions to support the complete asset lifecycle.</p>
```

**Fix**

Lead with what buyers search, keep electrochemistry as the differentiator. Keep the small eyebrow line *BIN SARI SPECIALIZED TECHNOLOGIES*.

```html
<title>Cathodic Protection Company in UAE | BSS Technologies</title>
<meta name="description" content="UAE cathodic protection company since 1998. Corrosion protection systems for pipelines, tanks, marine and concrete structures: CP design, manufacturing, installation and monitoring. Abu Dhabi & Dubai."/>

<h1>Cathodic Protection &amp; Corrosion Protection Systems in the UAE</h1>
<p>Since 1998, BSS Technologies has engineered, manufactured and installed corrosion protection solutions for oil &amp; gas, utilities, marine and infrastructure assets, combining cathodic protection, corrosion monitoring and electrochemistry from our bases in Abu Dhabi and Dubai.</p>
```

**Verify:** View source: title contains 'Cathodic Protection Company in UAE'; H1 contains 'Corrosion Protection Systems'; 'hypoochlorination' no longer present.

---

### 3. [HIGH] Homepage and /cathodic-protection chasing the same phrase → one primary phrase per page

**ID:** `HP-003`  |  **Pillars:** SEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 90  
**Page(s):** https://bsstechnologies.com/, https://bsstechnologies.com/cathodic-protection  
**Location:** Keyword mapping (titles, H1s, internal anchor text)  
**Evidence:** Planned /cathodic-protection title 'Cathodic Protection Services & Solutions in UAE | BSS Technologies' vs requested homepage targets including 'cathodic protection services' and 'cathodic protection company UAE'.

*If two pages target the same query, Google usually picks one and the other gets nothing. Sometimes it alternates between them, and neither ranks well.*

**Finding**

The requested homepage targets include *cathodic protection services*, which is also the main phrase of the new /cathodic-protection title and H1. Two strong pages on the same query compete with each other (keyword cannibalisation).

**Current**

```bash
/                     → cathodic protection services (requested)
/cathodic-protection  → Cathodic Protection Services & Solutions in UAE
```

**Fix**

Give each page its own primary phrase and make the homepage pass relevance to the service page. Use the homepage's link to /cathodic-protection with the anchor text *cathodic protection services*. That tells Google which page owns that phrase.
- **Homepage:** cathodic protection company (UAE) · corrosion protection systems · corrosion protection solutions
- **/cathodic-protection:** cathodic protection services · cathodic protection solutions (UAE)
- **/corrosion-monitoring:** corrosion monitoring services / systems

```html
<!-- Homepage service card / text link -->
<a href="/cathodic-protection">Cathodic protection services</a>
```

**Verify:** After 6–8 weeks, Search Console > Performance > Queries: 'cathodic protection services' impressions go mostly to /cathodic-protection, and 'cathodic protection company uae' to /.

---

### 4. [HIGH] 10 FAQ answers mount only on click → answers in the HTML, visually collapsed

**ID:** `HP-004`  |  **Pillars:** SEO | AEO | GEO  |  **Group:** Traditional SEO / Technical  |  **Confidence:** 90  
**Page(s):** https://bsstechnologies.com/  
**Location:** Frequently Asked Questions (Radix Accordion)  
**Evidence:** Raw HTML: 10 FAQ answer regions are <div data-state="closed" hidden> with no content; answers only in the Next.js flight payload.

*Same accordion issue as /cathodic-protection and /corrosion-monitoring; one component fix covers all three pages.*

**Finding**

The FAQ questions (*What is cathodic protection used for?*, *Galvanic vs ICCP*, *What services does BSS Technologies provide?* and others) are exactly the questions behind the target keywords, and they're the most likely text for AI answers to quote. Google doesn't click to open them, and most AI crawlers don't run JavaScript, so the answers are invisible to both.

**Current**

```html
<div data-state="closed" hidden="" role="region" …></div>  <!-- ×10, empty -->
```

**Fix**

Add `forceMount` to the shared accordion component and hide closed panels with CSS. While editing, rewrite 2–3 answers to use the target phrases naturally (e.g. *What services does BSS Technologies provide?* → mention cathodic protection services and corrosion protection systems in the UAE).

```tsx
<Accordion.Content forceMount className="data-[state=closed]:hidden">
  {answer}
</Accordion.Content>
```

**Verify:** curl -s https://bsstechnologies.com/ | grep -c 'cathodic protection is used' → ≥1 inside the HTML body (not only in self.__next_f.push).

---

### 5. [MEDIUM] UAE presence and credentials missing from the body → UAE, offices, year and certifications stated plainly

**ID:** `HP-005`  |  **Pillars:** SEO | AEO | GEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 95  
**Page(s):** https://bsstechnologies.com/  
**Location:** 'Evolving with Experience' section and stats row  
**Evidence:** Body counts: 'abu dhabi' 0, 'dubai' 0, 'uae' 1 (in the 'OUR GLOBAL PRESENCE' list); 'since 1998' 0; 'iso' 0; 'nace'/'ampp' 0.

*For 'company in UAE' searches, Google and AI engines look for the facts that prove a company is local and qualified.*

**Finding**

The body never says where BSS is based (Abu Dhabi and Dubai appear only in the footer), never says *since 1998* (it shows *28+ Years* three times instead), and never mentions ISO certifications, AMPP/NACE-certified engineers or the UAE manufacturing facility. Those facts exist elsewhere on the site, but not on the homepage.

**Current**

```html
<h2>Evolving with Experience, Leading with Innovation</h2>
<p>At BSS Technologies, our reputation is our greatest asset, built on 28 years of trust…</p>
```

**Fix**

Rewrite this section as the homepage's *about the company* block, with the facts written into the text. Show *Since 1998* once instead of repeating *28+ Years*, so the page doesn't go out of date each year.

```html
<h2>A UAE Cathodic Protection Company Since 1998</h2>
<p>Founded in Abu Dhabi in 1998, BSS Technologies (Bin Sari Specialized Technologies) is a cathodic protection company with offices in Abu Dhabi and Dubai and its own UAE manufacturing facility for anodes, transformer rectifiers and junction boxes. Our AMPP/NACE-certified engineers deliver corrosion protection systems to ISO 9001, ISO 14001 and ISO 45001 certified standards.</p>
<p>Today we combine cathodic protection with corrosion monitoring, electrochlorination and anti-fouling to protect critical assets across the UAE and 40+ countries.</p>
```

**Verify:** View source: body contains 'Abu Dhabi', 'Dubai', '1998' and 'ISO 9001' outside the footer.

---

### 6. [MEDIUM] No 'corrosion protection' section → a section that defines BSS's corrosion protection systems

**ID:** `HP-006`  |  **Pillars:** SEO | AEO | GEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 80  
**Page(s):** https://bsstechnologies.com/  
**Location:** 'Advanced Electrochemistry and Asset Integrity Solutions' section  
**Evidence:** SERP check (non-geolocated): 'corrosion protection systems/solutions UAE' results dominated by coating, lining and inhibitor firms (Polycon, Denso, Cortec, Belzona, IGS). Homepage body: 'corrosion protection' 0, 'corrosion control' 4.

*The page uses 'corrosion control', but people search 'corrosion protection', and those searches are mostly answered by coating companies.*

**Finding**

To rank for *corrosion protection systems* and *solutions*, the page has to use those words and show it covers the topic. The current section heading (*Advanced Electrochemistry and Asset Integrity Solutions*) and the service carousel use different terms. No UAE competitor groups CP, corrosion monitoring, AC mitigation, anti-fouling and electrochlorination in one place, so a clear section is an easy differentiator.

**Current**

```html
<h2>Advanced Electrochemistry and Asset Integrity Solutions</h2>
<p>We deliver integrated electrochemistry and asset integrity solutions covering corrosion control, monitoring, water treatment…</p>
```

**Fix**

Rename the section and list the systems, each linking to its page with descriptive anchor text. Add one sentence explaining how electrochemical protection differs from coatings, to capture the mixed-intent searches.

```html
<h2>Corrosion Protection Systems &amp; Solutions</h2>
<p>Coatings form a barrier against corrosion; our electrochemical corrosion protection systems actively stop it, even where coatings are damaged. We design and supply:</p>
<ul>
  <li><a href="/cathodic-protection">Cathodic protection services</a> (SACP and ICCP) for pipelines, tanks and marine structures</li>
  <li><a href="/concrete-cathodic-protection-system">Concrete cathodic protection</a> for reinforced concrete</li>
  <li><a href="/corrosion-monitoring">Corrosion monitoring systems</a></li>
  <li><a href="/ac-mitigation">AC interference mitigation</a></li>
  <li><a href="/anti-fouling-system-mgps">Anti-fouling (MGPS)</a> and <a href="/hypoklor-electrochlorination-system">HypoKlor® electrochlorination</a></li>
</ul>
```

**Verify:** View source: H2 contains 'Corrosion Protection Systems'; 'corrosion protection' appears 3–4 times in body text.

---

### 7. [MEDIUM] Wrong project text, unlinked projects, 4× duplicated testimonials → accurate, linked proof

**ID:** `HP-007`  |  **Pillars:** SEO | GEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 95  
**Page(s):** https://bsstechnologies.com/  
**Location:** 'Featured Projects of Excellence' and 'Our Client Testimonials'  
**Evidence:** Rendered DOM: project card 'Well Casing & Wellhead CP System for ADNOC Onshore' shows the COOEC Qatar testimonial ('We would like to express our gratitude…'); project cards don't link to project pages; testimonials show role only (e.g. 'PROJECT ENGINEER - ADNOC GAS PROCESSING'); each testimonial is repeated 4× in the HTML (carousel clones).

*Projects and testimonials are the homepage's strongest proof, but one is wrong and none can be explored.*

**Finding**

The ADNOC Onshore project card shows a COOEC thank-you quote about a Qatar project. Buyers and AI engines read that as BSS describing the wrong project. The three project cards also have no project pages to link to, so the detail that wins 'company' searches (scope, location, year, CP type) isn't anywhere on the site.

The testimonial carousel puts each quote in the HTML four times, which inflates the page with repeated text, and quotes are attributed by role only.

**Current**

```html
<h5>Well Casing &amp; Wellhead CP System for ADNOC Onshore</h5>
<p>We would like to express our gratitude for your company's strong support and cooperation… Qatar ISND5-2 project…</p>
```

**Fix**

1) Replace the ADNOC card text with the real project summary. 2) Create a short page per featured project (client, location, year, structure, CP system, scope) under `/projects/` and link the cards to them. 3) Render each testimonial once in the HTML and let the carousel clone it in the browser. 4) Add the client company name to each attribution, with permission.

```html
<article>
  <h3><a href="/projects/adnoc-onshore-well-casing-cp">Well Casing &amp; Wellhead CP System for ADNOC Onshore</a></h3>
  <p>Design, supply and installation of well casing and wellhead cathodic protection for ADNOC Onshore, Abu Dhabi. <!-- add scope / year --></p>
</article>
```

**Verify:** Project card text matches the project; curl -s https://bsstechnologies.com/ | grep -c 'RUWAIS 4th NGL' → 1.

---

### 8. [MEDIUM] 17 × 'Know More' → descriptive anchors to every service and product page

**ID:** `HP-008`  |  **Pillars:** SEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 95  
**Page(s):** https://bsstechnologies.com/  
**Location:** Service carousel and 'Our Comprehensive Product Range'  
**Evidence:** Raw HTML: 17 body links use the anchor 'Know More' (cathodic-protection, corrosion-monitoring, hypoklor, anti-fouling, ac-mitigation, training and 11 product pages).

*The homepage is the site's strongest page; its links should say what each target page is about.*

**Finding**

Every service and product link on the homepage says *Know More*. That wastes the homepage's most useful internal-linking signal, especially for /cathodic-protection, which should receive the anchor *cathodic protection services* (see HP-003).

**Current**

```html
<a href="/cathodic-protection">Know More</a>
<a href="/sacrificial-anodes-sacp">Know More</a>
<!-- …×17 -->
```

**Fix**

Use short descriptive labels, or make the card title the link.

```html
<a href="/cathodic-protection">Explore Cathodic Protection Services</a>
<a href="/corrosion-monitoring">Explore Corrosion Monitoring</a>
<a href="/sacrificial-anodes-sacp">View Sacrificial Anodes</a>
<a href="/transformer-rectifiers-cp-power-supplies">View Transformer Rectifiers</a>
```

**Verify:** No 'Know More' anchors remain on the homepage.

---

### 9. [MEDIUM] Client logos and video load only in the browser → client names and video in the server HTML

**ID:** `HP-009`  |  **Pillars:** SEO | GEO  |  **Group:** LLM Visibility / Other LLM Models  |  **Confidence:** 85  
**Page(s):** https://bsstechnologies.com/  
**Location:** 'Our Trusted Clients' carousel; 'Corporate Video' section  
**Evidence:** Raw HTML: 'Our Trusted Clients' logo wall not in server HTML (only 4 'ADNOC Icon' testimonial images); rendered DOM shows ADNOC, KPC, KOC, Dangote, TotalEnergies, PDO, Saudi Aramco, ENOC logos. Corporate video: no <iframe>/<video> in HTML or rendered DOM before interaction.

*AI crawlers mostly read the server HTML, so they don't see BSS's clients or video.*

**Finding**

The client logo wall is added by JavaScript, so AI crawlers see an empty section. The corporate video isn't embedded until the visitor interacts, so Google can't connect the `VideoObject` schema to a visible player.

**Current**

```html
<h2>Our Trusted Clients</h2><div><!-- empty in server HTML --></div>
<h2>Corporate Video</h2><!-- no iframe until click -->
```

**Fix**

Render the logos server-side with one line naming the clients. For the video, render a thumbnail with a link to the YouTube URL in the HTML (a lightweight “facade”) and load the player on click.

```html
<p>Trusted by ADNOC, ENOC, Saudi Aramco, KPC, KOC, PDO, TotalEnergies and Dangote.</p>

<a href="https://www.youtube.com/watch?v=Fz_u7wlrxxc" class="video-facade">
  <img src="https://i.ytimg.com/vi/Fz_u7wlrxxc/maxresdefault.jpg" alt="BSS Technologies corporate video" width="1280" height="720">
</a>
```

**Verify:** curl -s https://bsstechnologies.com/ | grep -c 'Saudi Aramco' → ≥1 in body HTML; Rich Results Test detects the video.

---

### 10. [MEDIUM] /home-page still live as a second homepage → 301 to /

**ID:** `HP-010`  |  **Pillars:** SEO  |  **Group:** Traditional SEO / Technical  |  **Confidence:** 95  
**Page(s):** https://bsstechnologies.com/home-page, https://bsstechnologies.com/home  
**Location:** CMS page /home-page; route /home  
**Evidence:** https://bsstechnologies.com/home-page → 200, <title>Home page</title>, self-canonical; /home → 200, canonical to /. /home-page is no longer in the sitemap.

*Removed from the sitemap, but still served and still claiming to be its own page.*

**Finding**

`/home-page` returns 200 with the title *Home page* and a self-referencing canonical, so Google can still treat it as a separate, thin homepage. `/home` is handled by its canonical but would be cleaner as a redirect.

**Current**

```html
GET /home-page → 200  <link rel="canonical" href="https://bsstechnologies.com/home-page"/>
```

**Fix**

Unpublish /home-page in the CMS and 301 both URLs to the homepage. Change the logo/nav 'Home' link to `/` instead of `/home`.

```js
// next.config.js
async redirects() {
  return [
    { source: '/home', destination: '/', permanent: true },
    { source: '/home-page', destination: '/', permanent: true },
  ];
}
```

**Verify:** curl -sI https://bsstechnologies.com/home-page → 301 Location: https://bsstechnologies.com/

---

### 11. [MEDIUM] No articles or project pages → content hub that supports the homepage and service pages

**ID:** `HP-011`  |  **Pillars:** SEO | AEO | GEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 90  
**Page(s):** https://bsstechnologies.com/resources  
**Location:** /resources, site architecture  
**Evidence:** /resources: only 'Media & Resources' and 'Insights Newsletter' headings, no articles; no /projects or /blog URLs in the sitemap.

*Competitive head terms are won by sites that cover the topic in depth, not by one page.*

**Finding**

The site has no articles, guides or project pages. Without them, there's nothing to earn links, nothing for AI engines to cite on specific questions, and no internal links pointing back to the homepage and /cathodic-protection with keyword anchors.

**Current**

```bash
/resources → no articles; no /projects/*
```

**Fix**

First 90 days: 3 project pages (the featured ADNOC, Dangote and Al Jubail projects) and 4–6 articles, e.g. *Cathodic protection vs coatings: which corrosion protection system do you need?*, *ICCP vs sacrificial anodes*, *Corrosion protection for storage tanks in the UAE*, *How long does a cathodic protection system last?*. Each links to the homepage or the relevant service page with a descriptive anchor.

```html
<p>Looking for a partner? BSS Technologies is a <a href="/">cathodic protection company in the UAE</a> offering complete <a href="/cathodic-protection">cathodic protection services</a>.</p>
```

**Verify:** Sitemap lists /projects/* and article URLs; Search Console > Links shows new internal links to / and /cathodic-protection.

---

### 12. [MEDIUM] Thin, inconsistent footprint outside the site → verified Business Profile, consistent directory listings, mentions

**ID:** `HP-012`  |  **Pillars:** SEO | GEO  |  **Group:** LLM Visibility / Other LLM Models  |  **Confidence:** 60  
**Page(s):** https://bsstechnologies.com/  
**Location:** Off-page  
**Evidence:** Organization.sameAs = LinkedIn only; Yellow Pages UAE lists 'B S S Technologies, Technopark, Jebel Ali' (address differs from site); Google Business Profile not verified (needs owner input).

*For 'company in UAE' searches, outside sources that confirm who you are carry real weight.*

**Finding**

The homepage is where Google connects the brand to its outside profiles. Today there's one (LinkedIn), and directory data contradicts the site's addresses. This is the main off-page lever for *cathodic protection company UAE*.

**Current**

```json
"sameAs": ["https://ae.linkedin.com/company/bin-sari-specialized-technologies"]
```

**Fix**

1) Google Business Profile for Abu Dhabi and Dubai with identical name, phone and website; category such as *Corrosion protection service*. 2) Fix the Yellow Pages UAE, ShipServ and other directory listings so the name, address and phone number match the site. 3) Get listed or mentioned on AMPP UAE / ICorr, supplier registers, and UAE trade press (e.g. a project announcement). 4) Add each verified profile to `sameAs`.

```json
"sameAs": [
  "https://ae.linkedin.com/company/bin-sari-specialized-technologies",
  "<Google Business Profile URL>",
  "<official YouTube channel>",
  "<Wikidata item, if created>"
]
```

**Verify:** Google Maps: 'BSS Technologies Abu Dhabi' shows a verified profile linking to bsstechnologies.com.

---

### 13. [LOW] Headings used for styling → headings that describe sections

**ID:** `HP-013`  |  **Pillars:** SEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 95  
**Page(s):** https://bsstechnologies.com/  
**Location:** Stats row, service carousel, footer  
**Evidence:** Headings: service cards, products, projects and footer use <h5>; stats use <h3> ('2000+', '600+'); 'OUR GLOBAL PRESENCE' is <h6>.

*Google says heading order doesn't affect ranking, but heading text still tells it what each section is about.*

**Finding**

Numbers like *2000+* are marked as `<h3>` headings, while real section labels are `<h5>`/`<h6>`. Low priority, but cheap to fix during the redesign.

**Current**

```html
<h3>2000+</h3> Projects Delivered
<h5>Integrated Cathodic Protection Solutions</h5>
```

**Fix**

Use `<p>`/`<strong>` for stat numbers and `<h3>` for service card titles under their `<h2>`.

```html
<p class="stat"><strong>2000+</strong> projects delivered</p>
<h3>Integrated Cathodic Protection Solutions</h3>
```

**Verify:** Heading outline (e.g. HeadingsMap extension) shows one H1, section H2s, card H3s.

---

### 14. [LOW] Small loose ends → linked services, meaningful alt text, own social handle

**ID:** `HP-014`  |  **Pillars:** SEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 90  
**Page(s):** https://bsstechnologies.com/  
**Location:** Service carousel, images, <head>  
**Evidence:** Service carousel lists 'Solar Power System' with no link and no page in the sitemap; image alts 'banner image', 'Banner Image', 'CTA image', 'background image', 'Company Logo'; twitter:creator '@algosium'.

*Polish items.*

**Finding**

*Solar Power System* is listed as a solution but has no page. Several images have placeholder alt text. `twitter:creator` names the agency's handle, not BSS.

**Current**

```html
<h5>Solar Power System</h5>  <!-- no link -->
<img alt="banner image">
<meta name="twitter:creator" content="@algosium"/>
```

**Fix**

Create a short solar (CP solar power supply) page or remove the card; describe informative images and set decorative ones to `alt=""`; remove or replace `twitter:creator`.

```html
<img alt="BSS Technologies engineers commissioning a cathodic protection transformer rectifier">
<img alt="" role="presentation"> <!-- decorative background -->
```

**Verify:** No placeholder alt text in Lighthouse; every service card links to a live page.

---

### 15. [INFO] Old schema still live → upgraded schema from the delivered package

**ID:** `HP-015`  |  **Pillars:** SEO | GEO  |  **Group:** Traditional SEO / Technical  |  **Confidence:** 95  
**Page(s):** https://bsstechnologies.com/  
**Location:** <script type="application/ld+json">  
**Evidence:** Live homepage still serves the old Organization/WebSite, a one-item BreadcrumbList, and an ItemList whose ADNOC item carries the COOEC text.

*Already in progress; listed so it isn't forgotten at launch.*

**Finding**

Deploy the new site-wide Organization/WebSite and the homepage WebPage + VideoObject from the schema package; remove the one-item BreadcrumbList; fix or remove the projects ItemList. Check that production schema uses `https://bsstechnologies.com`, not `localhost`.

**Current**

```json
{"@type":"BreadcrumbList","itemListElement":[{"position":1,"name":"Home"}]}
```

**Fix**

See the schema package README.

```html
<!-- sitewide-organization-website.html + homepage WebPage/VideoObject -->
```

**Verify:** Rich Results Test on https://bsstechnologies.com/: one Organization, VideoObject detected, no errors.

---

## Notes

Page one in Google UAE for a head term such as *cathodic protection company UAE* depends on three things together: (1) Google indexing the live domain and treating it as the brand's official site, (2) clear on-page relevance, and (3) authority from outside the site (Business Profile, directories, industry mentions, links). The on-page fixes below cover (2) fully and help (1); (3) needs ongoing off-page work. Google says its AI features need no special optimisation; AEO/GEO items here are good practice, not guarantees. Competitor findings: UAE CP competitors (CTS Group, Leasecon, ACTUAE) are beatable. Only CTS has a homepage FAQ; none shows certifications and named projects together. *Corrosion protection systems/solutions* searches in the UAE are dominated by coating, lining and inhibitor companies, so treat them as secondary phrases framed around electrochemical (CP-based) corrosion protection.

*Generated from findings.json with the seo-aeo-geo-audit skill. The HTML report was not generated: Python is not installed on this machine, and scripts/generate_report.py needs Python 3.8+.*
