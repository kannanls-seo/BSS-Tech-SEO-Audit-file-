# SEO / AEO / GEO Audit: BSS Technologies: Cathodic Protection page (UAE)

**Target:** https://bsstechnologies.com/cathodic-protection  
**Date:** 2026-11-16  
**Environment:** production  
**Stack:** Next.js App Router + Payload CMS (Apache)  
**Input method:** live-url

## Overview

Audit of **/cathodic-protection** for UAE rankings on *cathodic protection*, *cathodic protection services*, *cathodic protection company* and *cathodic protection solutions*. Detected archetype: **Marketing / corporate B2B** (service money page). The technical foundation is sound: HTTP 200, self-canonical, indexable, same HTML for Googlebot and AI crawlers, fast server response (TTFB ~0.25 s). **No Critical findings.** The most urgent issue is off-page: **two staging copies of the site (bsstech.algosium.com and bsstech-revamp-cms.vercel.app) are publicly indexable**, and one of them appeared in search results for the UAE target queries where the live site did not. The on-page gaps are relevance and proof: the page never mentions the UAE in its title, H1 or body; its strongest content (14 FAQ answers, ~1,100 words) is not in the HTML until a visitor clicks; and the client logos, project experience and certifications that make BSS credible as a *company* are either client-side only or missing from this page.

**Not audited:** Core Web Vitals (no PageSpeed API key provided, so not measured), Search Console / ranking data (no access), Google Business Profile (needs owner confirmation). Schema is excluded because the new schema is being deployed today.

## Summary

- Checks run: **76**  |  Passed: **53**  |  Warnings: **15**  |  Failures: **8**

| Metric | Now | Target | Note |
|---|---|---|---|
| Indexable duplicate hosts | 2 | 0 | bsstech.algosium.com + bsstech-revamp-cms.vercel.app |
| Detected archetype | auto | Marketing / corporate B2B (A) | Service money page. No course / event / job / e-commerce checks applied |
| Target keywords | - | 4 + UAE | cathodic protection, ... services, ... company, ... solutions (UAE) |
| UAE mentions in page body | 0 | 8+ | Only the footer says Abu Dhabi / Dubai |
| Indexable content hidden until click | ~1,100 words | 0 | 14 FAQ answers not in HTML |

### Findings by severity

| Severity | Count |
|---|---|
| Critical | 0 |
| High | 4 |
| Medium | 6 |
| Low | 3 |
| Info | 1 |

### Priority list

| # | Severity | ID | Fix |
|---|---|---|---|
| 1 | HIGH | SEO-000 | Two indexable copies of the site compete with the live domain → staging blocked, duplicates redirected |
| 2 | HIGH | SEO-001 | No UAE relevance on the page → explicit UAE service coverage |
| 3 | HIGH | SEO-003 | 14 FAQ answers (~1,100 words) mount only on click → answers present in HTML, visually collapsed |
| 4 | HIGH | SEO-004 | Claims without proof → named projects, numbers and certifications on the page |
| 5 | MEDIUM | GEO-001 | Thin entity footprint → Business Profile, directories and richer sameAs |
| 6 | MEDIUM | SEO-002 | Generic title / H1 → title, H1 and description aligned to the four target phrases + UAE |
| 7 | MEDIUM | SEO-005 | Client logos render only in the browser → client names in server HTML |
| 8 | MEDIUM | SEO-006 | Broken sentence + empty heading → clean copy in the 'Types of Cathodic Protection' section |
| 9 | MEDIUM | SEO-007 | 'Know More' ×7 and 'CONTACT US' → descriptive anchors and a specific CTA |
| 10 | MEDIUM | SEO-008 | Single hub page with no supporting content → hub + UAE-focused supporting articles |
| 11 | LOW | SEO-009 | Generic / empty alt on informative images → descriptive alt text |
| 12 | LOW | SEO-010 | Breadcrumb in schema only → visible breadcrumb |
| 13 | LOW | SEO-011 | Two-hop HTTP redirect, no HSTS → single 301 + HSTS |
| 14 | INFO | GEO-002 | No llms.txt → optional company summary file |

---

## Findings

### 1. [HIGH] Two indexable copies of the site compete with the live domain → staging blocked, duplicates redirected

**ID:** `SEO-000`  |  **Pillars:** SEO | AEO | GEO  |  **Group:** Traditional SEO / Technical  |  **Confidence:** 90  
**Page(s):** https://bsstech.algosium.com/cathodic-protection, https://bsstech-revamp-cms.vercel.app/cathodic-protection, https://bsstechnologies.com/cathodic-protection  
**Location:** Hosting: bsstech.algosium.com (agency staging) and bsstech-revamp-cms.vercel.app (Vercel deployment)  
**Evidence:** curl: https://bsstech.algosium.com/cathodic-protection → 200, no noindex, self-canonical; https://bsstech-revamp-cms.vercel.app/cathodic-protection → 200, no noindex, canonical → bsstech.algosium.com. Both robots.txt allow crawling. A non-Google (US) search API returned bsstech-revamp-cms.vercel.app pages for 'cathodic protection company UAE' and 'cathodic protection solutions UAE'; bsstechnologies.com did not appear.

*The same pages are reachable on three hostnames, and two of them point their canonical away from bsstechnologies.com.*

**Finding**

**bsstech.algosium.com** serves a full copy of the site with HTTP 200, no `noindex`, and a **self-referencing canonical**, so it claims to be the original. **bsstech-revamp-cms.vercel.app** also serves the pages with 200 and canonicalises to the algosium copy, not to bsstechnologies.com. Both have a crawlable robots.txt.

When identical pages exist on several hosts, Google picks one to show, and it may not pick the live domain, especially for a page that went live recently while the copies existed earlier. A non-Google search API already returned the Vercel copy for *cathodic protection company UAE* and *cathodic protection solutions UAE*, with bsstechnologies.com absent. That needs confirming in Google, but it's the biggest single risk to ranking this page.

**Current**

```html
GET https://bsstech.algosium.com/cathodic-protection → 200
<link rel="canonical" href="https://bsstech.algosium.com/cathodic-protection"/>

GET https://bsstech-revamp-cms.vercel.app/cathodic-protection → 200
<link rel="canonical" href="https://bsstech.algosium.com/cathodic-protection"/>
```

**Fix**

If the copies are no longer needed, **301-redirect every path** on both hosts to the same path on `https://bsstechnologies.com`. If staging must stay, put it behind a password (Vercel Deployment Protection or HTTP auth) or send `X-Robots-Tag: noindex` on every response. Don't block it in robots.txt alone, because then Google can't see the noindex. Then, in Search Console, verify the live domain, submit its sitemap, and check *URL Inspection* for /cathodic-protection: the Google-selected canonical must be bsstechnologies.com.

```js
// next.config.js on the staging deployments (or a Vercel redirect rule)
async redirects() {
  return [{
    source: '/:path*',
    destination: 'https://bsstechnologies.com/:path*',
    permanent: true,
  }];
}

// OR, if staging must stay reachable for the team:
async headers() {
  return [{ source: '/:path*', headers: [{ key: 'X-Robots-Tag', value: 'noindex, nofollow' }] }];
}
```

**Verify:** curl -sI https://bsstech.algosium.com/cathodic-protection → 301 to https://bsstechnologies.com/cathodic-protection (or 401, or X-Robots-Tag: noindex). Search Console URL Inspection on the live URL: 'Google-selected canonical' is the live URL.

---

### 2. [HIGH] No UAE relevance on the page → explicit UAE service coverage

**ID:** `SEO-001`  |  **Pillars:** SEO | AEO | GEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 95  
**Page(s):** https://bsstechnologies.com/cathodic-protection  
**Location:** <title>, <h1>, meta description, hero, body sections  
**Evidence:** Raw HTML word scan of <main> (footer excluded): 'uae' 0, 'abu dhabi' 0, 'dubai' 0, 'gcc' 0, 'middle east' 0

*The target queries are UAE-specific, but nothing in the indexable body ties this page to the UAE.*

**Finding**

The words **UAE, Abu Dhabi, Dubai, GCC** and **Middle East** appear **0 times** in the page body. The only location signal is the site-wide footer address, which Google treats as boilerplate. The title, H1 and meta description are location-neutral.

For queries like *cathodic protection company in UAE*, Google and AI engines look for explicit evidence that the provider operates there: offices, emirates served, local projects, local client names. Competitors who state this plainly will outrank a page that implies it.

**Current**

```html
<title>Cathodic Protection Solutions | BSS Technologies</title>
<h1>Cathodic Protection</h1>
<!-- body: 0 mentions of UAE / Abu Dhabi / Dubai -->
```

**Fix**

Add a visible section **“Cathodic protection services across the UAE”** (about 150–200 words): Abu Dhabi head office and Dubai office, the emirates served, in-house manufacturing in the UAE, and 3–5 named UAE projects (e.g. ADNOC Ruwais 4th NGL Train, DEWA H Station, which already appear as testimonials on the homepage). Mention the UAE naturally in the hero copy and in the “Why choose” answer as well.

```html
<section id="cp-uae">
  <h2>Cathodic Protection Services Across the UAE</h2>
  <p>BSS Technologies (Bin Sari Specialized Technologies) has delivered cathodic protection in the UAE since 1998, from its head office in Abu Dhabi and its office in Dubai. Our engineers design, supply, install and maintain CP systems for oil and gas, utilities, marine and civil infrastructure across Abu Dhabi, Dubai, Sharjah and the Northern Emirates.</p>
  <ul>
    <li><strong>ADNOC Gas Processing</strong> – CP system for the Ruwais 4th NGL Train</li>
    <li><strong>DEWA</strong> – TR and CP system for fuel oil tanks, H Station Phase 2</li>
    <!-- add 2–3 more UAE projects with year and scope -->
  </ul>
</section>
```

**Verify:** curl -s https://bsstechnologies.com/cathodic-protection | grep -oi 'uae\|abu dhabi\|dubai' | wc -l  → 8 or more

---

### 3. [HIGH] 14 FAQ answers (~1,100 words) mount only on click → answers present in HTML, visually collapsed

**ID:** `SEO-003`  |  **Pillars:** SEO | AEO | GEO  |  **Group:** Traditional SEO / Technical  |  **Confidence:** 90  
**Page(s):** https://bsstechnologies.com/cathodic-protection  
**Location:** FAQ section, Radix Accordion (AccordionContent)  
**Evidence:** Raw HTML: FAQ answer regions are <div data-state="closed" hidden> with no content; answer text exists only in the Next.js flight payload (self.__next_f.push). Rendered DOM: 14 accordion triggers, answers mount on click.

*The page's most detailed, keyword-rich content is invisible to crawlers.*

**Finding**

The FAQ answers cover standards (SP0169, ISO 15589, DNV RP B401), SACP vs ICCP, CIPS/DCVG, retrofitting, team certifications and operator specs (ADNOC, Saudi Aramco, KPC…). That is **more text than the rest of the page combined**, and it's exactly what answers the long-tail and AI queries around *cathodic protection services*.

Radix unmounts closed accordion panels, so the HTML contains empty `hidden` regions. Google does not click to expand content, and most AI crawlers don't execute JavaScript, so this content is effectively absent. The new `FAQPage` schema also needs this text to be on the page.

**Current**

```html
<div data-state="closed" id="radix-…" hidden="" role="region" …></div>
<!-- answer text exists only inside self.__next_f.push([...]) -->
```

**Fix**

Render every answer in the server HTML and only hide it visually when collapsed. With Radix, add `forceMount` to `AccordionContent` and hide closed panels with CSS. Apply the same fix to the Corrosion Monitoring page and any other page using this component.

```tsx
<Accordion.Content
  forceMount
  className="overflow-hidden data-[state=closed]:hidden data-[state=open]:animate-accordion-down"
>
  {answer}
</Accordion.Content>
```

**Verify:** curl -s https://bsstechnologies.com/cathodic-protection | grep -c 'Close Interval Potential Survey'  → 1 or more inside a <div>, not only inside self.__next_f.push

---

### 4. [HIGH] Claims without proof → named projects, numbers and certifications on the page

**ID:** `SEO-004`  |  **Pillars:** SEO | AEO | GEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 85  
**Page(s):** https://bsstechnologies.com/cathodic-protection  
**Location:** Body sections between 'Our Advanced Cathodic Protection Solutions' and the FAQ  
**Evidence:** Visible text scan: 'project' 2 (generic), 'case stud' 0, 'iso 9001' 0 (only inside hidden FAQ), 'manufactur' 0, no stats, no testimonials, no named projects in visible HTML

*A 'company' query is a trust decision; the page asserts expertise but shows little evidence of it.*

**Finding**

The visible page has no project examples, no numbers, and no certifications. The homepage already has strong proof that this page doesn't reuse: **2000+ projects, 600+ team, 7M+ safe work-hours, 40+ countries, 28 years**, plus ADNOC, COOEC and DEWA testimonials and featured CP projects (Dangote Refinery, Al Jubail Desalination). ISO 9001/14001/45001 and CP1–CP4 certifications only appear inside the hidden FAQ.

Google's quality guidelines put trust first on commercial pages, and AI engines recommend companies they can describe with concrete facts. Today an LLM summarising this page can only say BSS 'offers CP services'.

**Current**

```html
<!-- No stats row, no project/case-study block, no certification badges, no testimonials on /cathodic-protection -->
```

**Fix**

Add three server-rendered blocks: (1) a stats row reused from the homepage; (2) **3–4 CP project cards** with client, location, year, structure type and scope, linking to project pages if they exist; (3) a certifications strip (ISO 9001/14001/45001, AMPP/NACE CP1–CP4, IECEx for rectifiers) as text, not only images. Mention in-house manufacturing of anodes, transformer rectifiers and junction boxes, with links to those product pages.

```html
<section id="cp-proof">
  <h2>Cathodic Protection Projects Delivered by BSS Technologies</h2>
  <ul class="stats">
    <li><strong>2000+</strong> projects delivered</li>
    <li><strong>28 years</strong> in cathodic protection (since 1998)</li>
    <li><strong>40+</strong> countries served</li>
  </ul>
  <article>
    <h3>Ruwais 4th NGL Train – ADNOC Gas Processing, Abu Dhabi</h3>
    <p><!-- structure type, CP system (ICCP/SACP), scope, year --></p>
  </article>
  <!-- 2–3 more project cards -->
  <h3>Certifications</h3>
  <p>ISO 9001, ISO 14001 and ISO 45001 certified. Engineers hold AMPP/NACE CP1–CP4 certifications.</p>
</section>
```

**Verify:** View source: the stats, at least 3 named projects and the certification text appear in the server HTML.

---

### 5. [MEDIUM] Thin entity footprint → Business Profile, directories and richer sameAs

**ID:** `GEO-001`  |  **Pillars:** SEO | GEO  |  **Group:** LLM Visibility / Other LLM Models  |  **Confidence:** 60  
**Page(s):** https://bsstechnologies.com/, https://bsstechnologies.com/cathodic-protection  
**Location:** Off-page / Organization schema sameAs  
**Evidence:** Organization.sameAs on the live site lists only LinkedIn; Google Business Profile and UAE directory presence not verified (needs owner input)

*For 'company in UAE' queries, Google and LLMs lean on third-party sources that confirm the business exists and what it does.*

**Finding**

The site's `sameAs` lists only LinkedIn. I couldn't confirm a verified Google Business Profile for the Abu Dhabi and Dubai offices. Local and AI answers for *cathodic protection company UAE* draw on Business Profiles, industry directories and press, not only the company's own site.

Directory listings are also inconsistent. Yellow Pages UAE lists *B S S Technologies, Technopark, Jebel Ali*, while the site gives Abu Dhabi (P.O. Box 33464) and Dubai (P.O. Box 52455) with no street addresses. Mismatched names and addresses weaken the entity match.

**Current**

```json
"sameAs": ["https://ae.linkedin.com/company/bin-sari-specialized-technologies"]
```

**Fix**

Claim or verify a Google Business Profile for each office (category such as “Corrosion protection service” / “Engineering consultant”), with the same name, address and phone as the site. List the company in relevant UAE and industry directories (AMPP member listings, UAE business directories, oil and gas supplier registers). Create a Wikidata item if the company qualifies. Add every verified profile URL to `sameAs`.

```json
"sameAs": [
  "https://ae.linkedin.com/company/bin-sari-specialized-technologies",
  "<Google Business Profile URL – Abu Dhabi>",
  "<Wikidata URL if created>",
  "<official YouTube channel if created>"
]
```

**Verify:** Search 'BSS Technologies Abu Dhabi' on Google Maps: a verified profile appears with the site URL and matching phone number.

---

### 6. [MEDIUM] Generic title / H1 → title, H1 and description aligned to the four target phrases + UAE

**ID:** `SEO-002`  |  **Pillars:** SEO | AEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 95  
**Page(s):** https://bsstechnologies.com/cathodic-protection  
**Location:** <head> title + meta description; hero <h1>  
**Evidence:** Live <head> and DOM: title 'Cathodic Protection Solutions | BSS Technologies'; h1 'Cathodic Protection'; phrase counts: 'services' 0, 'company' 1 (in a broken sentence)

*The title only targets one of the four phrases and the H1 is a bare topic label.*

**Finding**

The exact phrase *cathodic protection services* appears **0 times** on the page, and *cathodic protection company* appears once, inside a broken sentence (see SEO-006). The H1 `Cathodic Protection` describes a topic, not an offer, so it competes with Wikipedia-style informational pages rather than with service providers.

Google uses the title, H1 and main content to judge which query a page fits. One page can serve all four phrases because they share the same intent, but the wording needs to be on the page.

**Current**

```html
<title>Cathodic Protection Solutions | BSS Technologies</title>
<meta name="description" content="Protect your critical assets with BSS Technologies Cathodic Protection solutions. We offer certified engineering, design, and turnkey installation."/>
<h1>Cathodic Protection</h1>
```

**Fix**

Use the title for the head term + UAE, the H1 for the offer, and work *services* and *company* into the hero and section headings. Don't repeat the same phrase everywhere; keep it natural.

```html
<title>Cathodic Protection Services in UAE | BSS Technologies</title>
<meta name="description" content="UAE cathodic protection company since 1998. NACE/AMPP-certified CP design, surveys, installation and maintenance for pipelines, tanks, marine and concrete structures. Offices in Abu Dhabi and Dubai."/>

<h1>Cathodic Protection Services &amp; Solutions in the UAE</h1>
<!-- Section headings, e.g.: -->
<h2>Our Cathodic Protection Solutions</h2>
<h2>Why BSS Technologies Is a Leading Cathodic Protection Company in the UAE</h2>
```

**Verify:** View source: title, h1 and description contain 'UAE'; the exact phrases 'cathodic protection services' and 'cathodic protection company' each appear at least once in visible text.

---

### 7. [MEDIUM] Client logos render only in the browser → client names in server HTML

**ID:** `SEO-005`  |  **Pillars:** SEO | GEO  |  **Group:** LLM Visibility / Other LLM Models  |  **Confidence:** 95  
**Page(s):** https://bsstechnologies.com/cathodic-protection  
**Location:** 'Trusted Clients' carousel  
**Evidence:** Raw HTML: 'Trusted Clients' <h2> followed by an empty container; ADNOC.webp etc. referenced only in the flight payload. Rendered DOM (browser): 8 logos with alt text (Adnoc Group, Enoc, Saudi Aramco, KPC, PDO, TotalEnergies, Bapco Energies, Dangote Group)

*Eight major operator logos are the page's strongest trust signal, but the server HTML shows an empty section.*

**Finding**

The server HTML contains the `Trusted Clients` heading and nothing else. The logos (with good alt text) are only added by JavaScript. Google renders JavaScript and will usually see them, but AI crawlers such as GPTBot, ClaudeBot and PerplexityBot mostly do not, so for them BSS has no named clients.

**Current**

```html
<h2>Trusted Clients</h2><div class="…"><!-- empty in server HTML; carousel hydrates client-side --></div>
```

**Fix**

Render the logo list on the server (the carousel can still animate after hydration), and add one line of text naming the clients. Confirm you have permission to display each logo.

```html
<section aria-labelledby="clients">
  <h2 id="clients">Trusted by Leading Energy Operators</h2>
  <p>Our cathodic protection systems protect assets for ADNOC, ENOC, Saudi Aramco, KPC, PDO, TotalEnergies, Bapco Energies and Dangote.</p>
  <ul class="logos">
    <li><img src="/api/media/file/ADNOC.webp" alt="ADNOC Group logo" width="160" height="80"></li>
    <!-- … -->
  </ul>
</section>
```

**Verify:** curl -s https://bsstechnologies.com/cathodic-protection | grep -c '<img[^>]*ADNOC'  → 1 or more

---

### 8. [MEDIUM] Broken sentence + empty heading → clean copy in the 'Types of Cathodic Protection' section

**ID:** `SEO-006`  |  **Pillars:** SEO | AEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 98  
**Page(s):** https://bsstechnologies.com/cathodic-protection  
**Location:** 'Types of Cathodic Protection' intro paragraph; empty <h4> in 'What is Cathodic Protection?'  
**Evidence:** Raw HTML text: 'Being one of the Best Cathodic Protection Company, there are two primary ways we implement this technology based on' (sentence ends there); empty <h4> after 'What is Cathodic Protection?'

*A visible copy error sits in the only sentence that uses the phrase 'cathodic protection company'.*

**Finding**

The intro under **Types of Cathodic Protection** stops mid-sentence (*“…based on”*) and has a grammar error (*“one of the Best … Company”*). There is also an empty `<h4>`. Visible errors on a money page undermine trust with buyers and with quality raters, and self-praise like “Best Cathodic Protection Company” adds nothing without evidence.

**Current**

```html
<p>Being one of the Best Cathodic Protection Company, there are two primary ways we implement this technology based on</p>
<h4></h4>
```

**Fix**

Rewrite the sentence and remove the empty heading.

```html
<p>As a cathodic protection company with 28 years of project experience, we select between two primary CP methods based on the structure, its environment, coating condition and required design life.</p>
```

**Verify:** Search the page for 'based on' at the end of a paragraph and for <h4></h4>: both gone.

---

### 9. [MEDIUM] 'Know More' ×7 and 'CONTACT US' → descriptive anchors and a specific CTA

**ID:** `SEO-007`  |  **Pillars:** SEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 95  
**Page(s):** https://bsstechnologies.com/cathodic-protection  
**Location:** 'Our Advanced Cathodic Protection Solutions' cards; hero CTA  
**Evidence:** Raw HTML: 7 sub-service links all use anchor text 'Know More'; primary CTA text 'CONTACT US'

*Internal anchor text tells Google what the linked page is about; seven identical anchors waste that signal.*

**Finding**

All seven solution cards link out with *Know More*, so the sub-pages (CP engineering & design, surveys, inspection, installation, concrete CP, marine CP, CP software) get no descriptive anchor from their parent hub. The hero CTA is a generic *CONTACT US*.

**Current**

```html
<a href="/cp-engineering-and-design">Know More</a>
<a href="/cp-surveys-and-monitoring">Know More</a>
<!-- …×7 -->
<a href="/contact-us">CONTACT US</a>
```

**Fix**

Make each card title the link, or change the anchor to describe the target. Make the CTA describe the next step.

```html
<a href="/cp-engineering-and-design">CP engineering &amp; design services</a>
<a href="/cp-surveys-and-monitoring">CP surveys (CIPS, DCVG) &amp; monitoring</a>
<!-- … -->
<a href="/contact-us">Request a cathodic protection quote</a>
```

**Verify:** No 'Know More' anchors remain on the page; each sub-service link text names the service.

---

### 10. [MEDIUM] Single hub page with no supporting content → hub + UAE-focused supporting articles

**ID:** `SEO-008`  |  **Pillars:** SEO | AEO | GEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 70  
**Page(s):** https://bsstechnologies.com/cathodic-protection  
**Location:** Site architecture / internal linking  
**Evidence:** Visible word count ~650 (main, excl. footer and hidden FAQ); no internal links into the page from articles or resources; /resources has no CP guides linking here

*Head terms are won by a site that covers the topic, not by one page.*

**Finding**

UAE competitor service pages are thin as well: CTS Group about 130 words, Leasecon about 280, Index Emirates about 800 and Colossal Consultants about 950 (with a 5-question FAQ). None of them names projects or lists standards in detail, so depth and proof are a winnable gap. The visible page is about **650 words** of mostly short cards. Google has no word-count target, but buyers researching CP in the UAE ask questions this page doesn't answer: cost drivers, design life, which standard applies to a given structure, UAE soil and seawater conditions, how long a project takes. Nothing on the site answers these and links back to this hub.

**Current**

```html
<!-- No articles in /resources link to /cathodic-protection with descriptive anchors -->
```

**Fix**

Publish 4–6 supporting articles, each linking to this page with descriptive anchor text, for example: *ICCP vs sacrificial anodes: which suits your UAE pipeline*; *Cathodic protection for storage tanks in the UAE*; *How CIPS and DCVG surveys work*; *Cathodic protection cost factors*; *CP design standards explained (ISO 15589, SP0169)*. Add 2–3 short sections to the hub itself: industries and structures protected, our CP process (survey → design → manufacture → install → commission → monitor), and a project timeline overview.

```html
<!-- In each supporting article -->
<p>Need a CP system designed and installed? See our <a href="/cathodic-protection">cathodic protection services in the UAE</a>.</p>
```

**Verify:** Search Console > Links > Internal links: /cathodic-protection gains links from new /resources articles.

---

### 11. [LOW] Generic / empty alt on informative images → descriptive alt text

**ID:** `SEO-009`  |  **Pillars:** SEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 95  
**Page(s):** https://bsstechnologies.com/cathodic-protection  
**Location:** <img> elements in 'What is Cathodic Protection?' and solution cards  
**Evidence:** Raw HTML <img> alt values: 'Design', 'Survey Icon Red', 'background image', 'CTA image'; Pipeline_CP_Diagram.webp has alt=""

*The CP diagram is real content but has empty alt text.*

**Finding**

The pipeline CP diagram explains the topic but has `alt=""`. Several icons have file-name style alt text (*Survey Icon Red*, *Design*), which reads badly to screen readers. Decorative icons should be `alt=""`; informative images should be described.

**Current**

```html
<img src="…Pipeline_CP_Diagram.webp…" alt="">
<img src="…Design-Red.webp…" alt="Design">
```

**Fix**

Describe the diagram; mark pure icons as decorative.

```html
<img src="…Pipeline_CP_Diagram.webp…" alt="Diagram of impressed current cathodic protection on a buried pipeline: transformer rectifier, anode ground bed and test station">
<img src="…Design-Red.webp…" alt="">
```

**Verify:** Run Lighthouse > Accessibility: no 'image elements do not have [alt]' and the diagram alt is descriptive.

---

### 12. [LOW] Breadcrumb in schema only → visible breadcrumb

**ID:** `SEO-010`  |  **Pillars:** SEO  |  **Group:** Traditional SEO / On-Page  |  **Confidence:** 95  
**Page(s):** https://bsstechnologies.com/cathodic-protection  
**Location:** Below the hero  
**Evidence:** DOM: no visible breadcrumb nav; BreadcrumbList schema present

*A visible breadcrumb helps users and matches the schema.*

**Finding**

The page marks up a breadcrumb but doesn't show one. A visible trail (*Home › Solutions › Cathodic Protection*) aids navigation and keeps markup aligned with visible content.

**Current**

```html
<!-- BreadcrumbList in JSON-LD; no visible breadcrumb -->
```

**Fix**

Add a small breadcrumb under the hero.

```html
<nav aria-label="Breadcrumb">
  <ol>
    <li><a href="/">Home</a></li>
    <li aria-current="page">Cathodic Protection</li>
  </ol>
</nav>
```

**Verify:** Breadcrumb visible on the page; Rich Results Test shows a valid BreadcrumbList.

---

### 13. [LOW] Two-hop HTTP redirect, no HSTS → single 301 + HSTS

**ID:** `SEO-011`  |  **Pillars:** SEO  |  **Group:** Traditional SEO / Technical  |  **Confidence:** 98  
**Page(s):** Site-wide  
**Location:** Apache virtual host config  
**Evidence:** curl http://bsstechnologies.com/cathodic-protection → 301 https://www.bsstechnologies.com/cathodic-protection → 301 https://bsstechnologies.com/cathodic-protection; no Strict-Transport-Security header

*Minor server hygiene.*

**Finding**

`http://` redirects to `https://www.`, which redirects again to the non-www host. It works, but each hop is wasted for crawlers and users. No HSTS header is sent.

**Current**

```bash
http://bsstechnologies.com/x → 301 → https://www.bsstechnologies.com/x → 301 → https://bsstechnologies.com/x
```

**Fix**

Redirect every http and www variant straight to `https://bsstechnologies.com` and add HSTS.

```bash
RewriteEngine On
RewriteCond %{HTTPS} off [OR]
RewriteCond %{HTTP_HOST} ^www\. [NC]
RewriteRule ^ https://bsstechnologies.com%{REQUEST_URI} [L,R=301]
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
```

**Verify:** curl -sI http://bsstechnologies.com/cathodic-protection → one 301 straight to https://bsstechnologies.com/…; HTTPS response includes Strict-Transport-Security.

---

### 14. [INFO] No llms.txt → optional company summary file

**ID:** `GEO-002`  |  **Pillars:** GEO  |  **Group:** LLM Visibility / Other LLM Models  |  **Confidence:** 98  
**Page(s):** Site-wide  
**Location:** /llms.txt  
**Evidence:** curl https://bsstechnologies.com/llms.txt → 404

*Optional. Google says it neither helps nor hurts Search.*

**Finding**

There is no `/llms.txt`. Google does not use it; some other AI tools may read it. Low effort, low expected impact.

**Current**

```bash
GET /llms.txt → 404
```

**Fix**

If you want one, keep it short and factual.

```bash
# BSS Technologies
> Bin Sari Specialized Technologies: UAE-based cathodic protection and electrochemistry company since 1998 (Abu Dhabi, Dubai).

## Services
- [Cathodic protection services](https://bsstechnologies.com/cathodic-protection)
- [Corrosion monitoring](https://bsstechnologies.com/corrosion-monitoring)
```

**Verify:** curl -s https://bsstechnologies.com/llms.txt → 200

---

## Notes

Rankings are earned by the page *and* the site. On-page fixes here are necessary but not sufficient for a head term like *cathodic protection company UAE*: supporting articles, UAE project pages, and third-party mentions (directories, AMPP UAE, industry press) carry a large share of the weight. Google states its AI features need no special optimisation; the AEO/GEO items below are good practice, not guarantees.

*Generated from findings.json with the seo-aeo-geo-audit skill. The HTML report was not generated: Python is not installed on this machine, and scripts/generate_report.py needs Python 3.8+.*
