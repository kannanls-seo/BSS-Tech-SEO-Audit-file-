# BSS Technologies: SEO Re-audit (Homepage, Cathodic Protection, Redirects)

**Date:** 2026-11-20  
**Pages:** https://bsstechnologies.com/ · https://bsstechnologies.com/cathodic-protection · old-site redirects  
**Compared against:** audits of 2026-11-16 (/cathodic-protection) and 2026-11-18 (homepage)  
**Method:** live server HTML (what Google and AI crawlers receive), rendered DOM where needed, curl redirect tests. Not checked: Google rankings, Search Console, Core Web Vitals.

## Scorecard

| Area | Fixed | Partly | Open |
|---|---|---|---|
| /cathodic-protection (14 findings + meta description) | 10 | 1 | 4 |
| Homepage (15 findings) | 2 | 3 | 9 (+1 to check in Search Console) |
| Old-site 301 redirects (52 URLs) | 19 correct | 3 wrong | 30 still 404 |

---

## 1. Old-site redirects (most important for rankings)

22 of 52 old URLs now redirect. **19 are correct. 3 need fixing, and 30 still return 404.**

### Fix now

| Old URL | Now | Problem | Should go to |
|---|---|---|---|
| `/marine-cathodic-protection.php` | 301 → itself | **Redirect loop** (endless; browsers and Google give up) | `/marine-and-offshore-cp` |
| `/tr-for-cathodic-protection.php` | → `/cathodic-protection` | Wrong page (TR product page) | `/transformer-rectifiers-cp-power-supplies` |
| `/tr-for-chlorination.php` | → `/transformer-rectifiers-cp-power-supplies` | Wrong page (chlorination TR) | `/hypoklor-electrochlorination-system` |

### Still 404: add these

| Old URL | → New URL |
|---|---|
| `/atmos.php` | `/atmos` |
| `/contact.php`, `/Home/Contact` | `/contact-us` |
| `/careers.php`, `/Home/Careers` | `/careers` |
| `/bsstechnologies.php`, `/AboutUs/BSSTechnologies` | `/about-us` |
| `/quality-policy.php`, `/AboutUs/QualityPolicy` | `/about-us` |
| `/sait-group.php`, `/AboutUs/SaitGroup`, `/Associate/Associate` | `/about-us` |
| `/news.php`, `/newsletter.php`, `/photo-gallery.php` | `/resources` |
| `/NewsEvents/News`, `/NewsEvents/NewsLetter`, `/NewsEvents/PhotoGallery` | `/resources` |
| `/Service/Service` | `/cathodic-protection` |
| `/Products/Products` | `/` |

**Decision needed (partner brands):** `/barthauer.php`, `/dekotec.php`, `/elmed.php`, `/igp.php`, `/jpac.php`, `/loresco.php`, `/mps.php`, `/oms.php`, `/safetrack.php`. Redirect them to a partners page if one exists or is created; otherwise leave them as 404. Don't send them to the homepage.

`/Error/_Error` can stay 404.

### Correct (no action)

ac-mitigation, aluminum-anodes, anti-fouling-system, concrete-cathodic-protection, corrosion-rate-monitoring-probe (→ corrosion monitoring devices), cp-softwares, engineering-design, graphite-anodes, grounding-products, high-silicon-iron-anode, magnesium-anodes, mixed-metal-oxide-anodes, mmo-titanium-mesh-ribbon-anodes, platinized-anodes, reference-electrodes, site-survey, test-station-captain, testing-and-commissioning, zinc-anodes.

### Other technical

| Check | Status |
|---|---|
| http → https in one hop | ✅ Fixed (was two hops) |
| HSTS header | ✅ Fixed (`max-age=31536000`) |
| `/home-page` (second homepage) | ❌ Still 200, self-canonical: 301 to `/` |
| `/home` | ❌ Still 200 (canonical to `/`): 301 to `/` |
| Staging hosts | ⚠ Still 404 (not redirected). OK to leave; 301 optional |
| `/llms.txt` | ℹ Still 404 (optional) |

---

## 2. /cathodic-protection

| # | Previous finding | Status | Note |
|---|---|---|---|
| 1 | Staging copies indexable | ✅ Fixed | Hosts return 404 |
| 2 | No UAE relevance | ✅ Fixed | UAE ×9, Abu Dhabi, Dubai, since 1998 in body |
| 3 | FAQ answers hidden | ✅ Fixed | All 14 answers in server HTML |
| 4 | No proof (projects, numbers, certifications) | ⚠ Partly | Certifications in text and FAQ; still no named UAE projects or stats on the page (ADNOC/DEWA lines were dropped from the "Why Choose" section) |
| 5 | Thin presence outside the site | ❌ Open | Off-page: Business Profile, directory listings |
| 6 | Title / H1 | ✅ Fixed | Title "Cathodic Protection Solutions & Services in UAE \| BSS Tech"; H1 "Cathodic Protection Solutions and Services in UAE" |
| 6b | Meta description | ❌ Open | Still the old text, no UAE |
| 7 | Client logos client-side only | ✅ Fixed | 8 logos in server HTML |
| 8 | Broken sentence + empty heading | ✅ Fixed | |
| 9 | "Know More" ×7 + generic CTA | ✅ Fixed | Descriptive anchors; "Request a Cathodic Protection Quote" |
| 10 | No supporting content | ❌ Open | No articles yet |
| 11 | Diagram alt text | ❌ Open | Pipeline CP diagram still `alt=""` |
| 12 | No visible breadcrumb | ✅ Fixed | |
| 13 | Redirect chain / HSTS | ✅ Fixed | |
| 14 | Schema | ✅ Deployed | New Organization + page schema; no `localhost` |

**Keyword coverage now:** cathodic protection services ×4 · company ×4 · solutions ×5 · UAE ×9 ✅

**Remaining for this page**
1. **Meta description** (copy-paste):
   `UAE cathodic protection company since 1998. NACE/AMPP-certified CP design, surveys, installation and maintenance for pipelines, tanks, marine and concrete structures. Offices in Abu Dhabi and Dubai.`
2. **One proof line** in "Why Choose", at the end of paragraph 2: `…including ADNOC's Ruwais 4th NGL Train and DEWA's H Station fuel oil tanks.`
3. **Diagram alt:** `Diagram of impressed current cathodic protection on a buried pipeline: transformer rectifier, anode ground bed and test station`
4. **Low:** FAQ schema lists the 14 questions in a different order from the page. Same content, so it's valid; put them in page order when convenient.
5. **Low:** `twitter:creator` is still `@algosium` (agency handle).

---

## 3. Homepage

| # | Previous finding | Status | Note |
|---|---|---|---|
| 1 | Live site not visible in search | ⏳ Check | Needs Search Console; redirects now help |
| 2 | Title / H1 / hero / meta target "electrochemistry" | ❌ Open | Unchanged; meta still has typo "hypoochlorination" |
| 3 | Keyword split with /cathodic-protection | ⚠ Partly | CP page now owns "services/solutions"; homepage not yet targeting "company" + "corrosion protection" |
| 4 | FAQ answers hidden | ✅ Fixed | All 10 answers in server HTML |
| 5 | No UAE / 1998 / certifications in body | ❌ Open | Abu Dhabi 0, "since 1998" 0, ISO 0; Dubai only in an FAQ answer |
| 6 | No "corrosion protection" section | ❌ Open | "corrosion protection" 0 in body |
| 7 | Wrong project text / duplicated testimonials | ⚠ Partly | COOEC text fixed ✅; testimonials still in HTML 4× each; projects not linked |
| 8 | "Know More" anchors | ❌ Open | Service and product cards still "Know More" |
| 9 | Client logos / video client-side | ⚠ Partly | Logos now in server HTML ✅; video still not in HTML |
| 10 | /home-page duplicate | ❌ Open | See section 1 |
| 11 | No articles / project pages | ❌ Open | |
| 12 | Thin presence outside the site | ❌ Open | |
| 13 | Headings used for styling | ❌ Open (Low) | |
| 14 | Loose ends (Solar card, alt text, twitter:creator) | ❌ Open (Low) | |
| 15 | Schema | ✅ Deployed | New Organization + WebSite, WebPage, FAQPage; no `localhost`; old one-item breadcrumb removed |

**The homepage's on-page keyword work hasn't started yet.** Highest-value changes, in order:

1. **Title:** `Cathodic Protection Company in UAE | BSS Technologies`
2. **Meta description:** `UAE cathodic protection company since 1998. Corrosion protection systems for pipelines, tanks, marine and concrete structures: CP design, manufacturing, installation and monitoring. Abu Dhabi & Dubai.`
3. **H1:** `Cathodic Protection & Corrosion Protection Systems in the UAE` (keep "BIN SARI SPECIALIZED TECHNOLOGIES" as the eyebrow line)
4. **Hero text:** `Since 1998, BSS Technologies has engineered, manufactured and installed corrosion protection solutions for oil & gas, utilities, marine and infrastructure assets, combining cathodic protection, corrosion monitoring and electrochemistry from our bases in Abu Dhabi and Dubai.`
5. **Rename "Evolving with Experience…"** → `A UAE Cathodic Protection Company Since 1998`, with offices, ISO and AMPP/NACE in the text.
6. **Rename "Advanced Electrochemistry and Asset Integrity Solutions"** → `Corrosion Protection Systems & Solutions`, listing CP, concrete CP, monitoring, AC mitigation, MGPS and HypoKlor with links. Link to `/cathodic-protection` with the anchor **"Cathodic protection services"**.
7. **Replace "Know More"** on homepage cards with descriptive labels (e.g. "Explore Cathodic Protection Services", "View Sacrificial Anodes").

Full copy for each is in *BSS Tech Home page seo Audit.md*.

---

## Priority order

1. **Fix the 3 wrong redirects** (marine loop first) and **add the 20 missing redirects** above.
2. **301 `/home` and `/home-page`** to `/`.
3. **Homepage title, meta, H1, hero** (items 1–4 in section 3).
4. **Homepage sections** (items 5–7).
5. **CP page meta description, proof line, diagram alt.**
6. **Search Console:** submit the sitemap and request indexing for `/` and `/cathodic-protection`. Use *Pages → Not found (404)* to find any more old URLs.
7. Off-page and content: Business Profile, directory listings, first articles and project pages.
