# DEV INDUSTRY — Tech Industry & Software Business

Part of **MURTAZA MEDIA NETWORK**. A premium editorial magazine covering the global
technology industry: technology companies, software startups, mobile applications,
operating systems, cloud computing, developer careers, technology investments,
product launches, enterprise software and digital transformation.

- Preview (once published): https://murtaza-omr.github.io/dev-industry-news/
- Repository: https://github.com/Murtaza-omr/dev-industry-news
- Sister publications: [DEV PULSE](https://murtaza-omr.github.io/dev-pulse-news/) ·
  [CYBER FRONT](https://murtaza-omr.github.io/cyber-front-news/) ·
  [AI INSIDER](https://murtaza-omr.github.io/ai-insider-news/) ·
  [TECH RADAR](https://murtaza-omr.github.io/tech-radar-news/) ·
  [Mortada Platform](https://murtaza-omr.github.io/)

## Honest architecture

Single static site: `index.html` with inline CSS/JS, plus `assets/` (two submitted
certificate images), `sitemap.xml` and `robots.txt`. No build step, no server, no
database. Arabic RTL by default with an English LTR toggle.

Everything personal is browser-only `localStorage`: bookmarks, reading history,
newsletter signup, and the local editorial CMS (add/edit/approve/schedule articles,
job and company entries). CMS items are visible only in the browser that created
them; approved/scheduled-due items appear in the news/jobs/products grids labelled
as local editorial. There is no server DB and no account system.

## Real data sources (nothing invented)

- **News** — Hacker News via Algolia:
  `https://hn.algolia.com/api/v1/search?query=<query>&tags=story&hitsPerPage=30`
  with ten industry/startup queries (one per category). Every card shows source,
  date, points/comments and the original link. If the feed fails, an honest
  "unavailable + retry" panel is shown instead of fake headlines.
- **Product/startup discovery** — GitHub API:
  `https://api.github.com/search/repositories?q=<query>+pushed:><recent>&sort=stars&per_page=12`.
  Cards show owner, stars, forks, language and last push from the API response.
- **Developer jobs** — Remotive public API:
  `https://remotive.com/api/remote-jobs?category=software-dev&limit=20`
  (title, company, location, type, date, salary when present, apply link, source
  attribution). If Remotive is unavailable, the board falls back to the Arbeitnow
  public job-board API (`https://www.arbeitnow.com/api/job-board-api`), filtered to
  software roles and labelled with its source. If both fail, an honest unavailable
  panel with retry is shown — listings are never invented.
- **Global industry people** — computed from the same real data (Hacker News story
  authors, GitHub product owners, hiring companies). No invented biographies.
- **Sabouna AI assistant** — red ball with eyes that follow the pointer. Local
  answers for site questions; general questions POST to
  `https://sabouna-ai-production.up.railway.app/api/assistant/chat`
  with `{message, project:"DEV INDUSTRY", lang, history}`. No key is asked from
  the visitor; failures show an honest unavailable message.

## Mortada profile & disclosure

The site includes a bilingual owner profile (2026-12-19, byline "Murtaza Media
Network Editorial Desk") with this disclosure: *"DEV INDUSTRY is part of Murtaza
Media Network, owned by Mortada. This profile is owner coverage published by his
own network, not independent third-party press."* He is one profile among the
worldwide industry people covered from real data.

Under "شهادات مقدمة من مرتضى / Certificates as submitted by Mortada" the profile
shows the two submitted documents closest to this publication's beat, as a gallery
with lightbox:

1. `assets/cert-01.jpg` — University of Cambridge, Bachelor of Science in Database
   Programming — September 3rd, 2026
2. `assets/cert-02.jpg` — Global Certification for iPhone Plus Applications & SSL
   Suppliers — date shown as [DATE]

Note shown with the gallery: *"هذه الوثائق مقدمة من مرتضى نفسه ولم تتحقق الشبكة
منها بشكل مستقل. / These documents were submitted by Mortada himself; the network
has not independently verified them."* His other submitted documents appear in the
sister publications, linked from the profile. No verified-degree claims are made
in text, headlines or schema.

## Usage

Open `index.html` in a browser (or serve the folder with any static server).
Live sections need internet access to the public APIs above.

## Contact & credit

- Instagram: [@hd34](https://www.instagram.com/hd34)
- Phone: +17633422732 · +447576061496
- GitHub: [Murtaza-omr](https://github.com/Murtaza-omr)

Credit: **المبرمج مرتضى / Programmer Mortada**

## Upgrade (2026-12-19): profile, newsroom, press kit, evidence, SEO

Extended only — graphite/emerald design, Hacker News/GitHub/jobs feeds (Remotive
with Arbeitnow fallback), local CMS and the Sabouna assistant are preserved.
Bilingual Arabic RTL / English LTR throughout, including `?lang=ar` / `?lang=en`.

- **`#profile` — MURTAZA**: Iraqi, Software Developer, Cybersecurity Technologies
  Student, Python & C++, interests in cybersecurity/AI/web/mobile/software
  engineering, presented as an "Iraqi Technology Developer". Bio, Sabouna-ball/
  monogram author card (no photo), projects (Mortada Platform
  https://murtaza-omr.github.io/, GitHub, Sabouna AI, Camera Radar), the
  submitted-certificate gallery (submitted / not independently verified; 10
  documents submitted network-wide, status pending — never claimed verified),
  achievements listed only where a live link can check them, and contact:
  +17633422732 / +447576061496, Instagram @hd34, X @Mutraza_ai, YouTube
  @MortadaDailyProjects, Telegram @mr_8200. Ownership disclosure is shown.
- **Feature article** (`#mortada-profile`, permalink
  `#article/mortada-red-ball-product-line`): disclosure, 2026-12-19 date,
  Editorial Desk byline, and a references list of live links.
- **`#newsroom` CMS**: article/author management on top of the existing `#cms`
  editor; approval states draft → in review → approved → scheduled/published →
  archived; publishing calendar; archives; per-article references and author;
  Arabic/English article templates; `#article/<slug>` permalinks with
  created/updated/published timestamps; media contact form stored in
  `localStorage` only and labelled browser-only; unified dashboard linking the
  sister publications and the platform.
- **Media relations (all browser-only `localStorage`)**: press-release drafts
  with workflow status, external-coverage tracking (empty until a real link is
  added), and a journalist directory that starts empty with an add form —
  names/outlets are never invented.
- **`#press-kit`**: bio, projects, submitted documents, articles, socials and
  contact; network coverage vs external coverage (external honestly empty);
  PDF download at `assets/murtaza-press-kit.pdf` (file added by the network
  coordinator; the link is in place).
- **`#evidence`**: Instagram @hd34, TikTok @useryejchx4fhr, Facebook blank
  (not provided), X @Mutraza_ai, network/project links, external coverage
  empty, documents and archive links, and a no-guarantee note (listing does not
  guarantee indexing, external verification or program acceptance).
- **SEO**: canonical https://murtaza-omr.github.io/dev-industry-news/,
  Open Graph/Twitter cards, JSON-LD `@graph` with Article + Person +
  Organization + WebSite, `hreflang` alternates for `?lang=ar` / `?lang=en` /
  `x-default`, and `sitemap.xml` entries for `#profile`, `#press-kit`,
  `#newsroom` and `#evidence` (plus the existing sections).

### Search Console placeholder

Google Search Console verification is **not yet configured** — placeholder note
only. When the owner verifies the property, add the provided
`<meta name="google-site-verification" content="...">` tag to `<head>` (or the
HTML verification file at the site root) and submit
`https://murtaza-omr.github.io/dev-industry-news/sitemap.xml`. No verification
token is present in this repository, and none should be invented.
