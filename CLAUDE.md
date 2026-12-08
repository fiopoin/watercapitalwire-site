# watercapitalwire.com: Water Capital Wire

Static site on GitHub Pages (repo fiopoin/watercapitalwire-site, branch main, custom domain watercapitalwire.com via GoDaddy DNS). Same process as fiopoin.com, carbonenergynexus.com and uticamidstream.com.

## Who it is for
Managers and above, investors and operators who need a high level, sourced read on the business of water across every industry: utilities, industry and manufacturing, energy and produced water, agriculture, mining, semiconductors and data centers. Plain, direct, human prose; no hype.

## Build
- One JSON file per edition in `content/YYYY-MM-DD.json` (America/Chicago date); the newest becomes the homepage. Copy the latest file and replace every field that changed.
- `python3 tools/build.py` writes index.html, archive/, method.html, privacy.html, feed.xml, sitemap.xml, robots.txt, llms.txt and the social graphics (social/<date>.png, -story.png, -afternoon, -evening, captions, social/today.json). Never hand edit generated files; never block crawlers.
- Needs jinja2 and Pillow. Fonts: web fonts in assets/fonts (Archivo, Newsreader, OFL), TTF copies for graphics in tools/fonts. `tools/render_brand.py` re-renders brand PNGs (Playwright) only when brand SVGs change. `tools/make_qr.py` makes QR codes once social handles exist in site.json "follow".
- The CSP blocks inline scripts. Page behavior (countdown, calculator, Water Pulse, poll, feedback) lives in assets/app.js.

## Content schema
date, date_long, edition,
lead{kicker, stages[] subset of source|treat|use|reuse|discharge the story touches, headline (under 110 chars), dek, body[3], pipe{source,treat,use,reuse,discharge}, use[4]{who,text}, sources[]{name,url}},
briefs[4 to 6]{id, sector (Capital, Utilities, Industrial, Energy, Agriculture, Mining, Technology, Desalination, Reuse, Regulation, Security...), region, headline, text, why, sources[]}. Brief id "money" must exist; "world" should be a non-US story.
spotlight{company, leader, supplier, innovation, investor}:
  company/innovation/investor{week_of, name, headline, figs[2]{v,l}, body, sources[]};
  leader{week_of, name, role, figs[2], body, sources[]};
  supplier{week_of, name, kicker (what they sell), headline, figs[2], body[3], split[]{l,v} optional, why, sources[]}.
capital{intro, intro_source{name,url}, deals[6 to 8]{date, deal, who, value, source}, firm{name, type, base, headline, figs[2]{v,l}, body, sources[]} (one firm in focus)},
watchlist[]{ticker, name, seg, note} (feeds the rolling ticker under the masthead; keep notes under about 60 chars),
place{week_of, name, location, art (file in assets/art), headline, body[2], facts[3]{v,l}, visit, why, sources[]},
atlas{stress{title, intro, regions_label, regions[]{name,pct,note}, facts[3]{v,l}, hotspots, sources[]},
      demand{title, intro, pop[]{y,v}, facts[3]{v,l}, sources[]},
      infra{title, items[4]{v,l,s{name,url}}, note},
      sectors[4]{name, fig, l, line, s},
      security[3]{headline, text, s}},
events[]{when, year, name, where, url, pws? (true for Produced Water Society events), start? (ISO date, only on the first event for the countdown)},
social{kicker "Morning: the wire", headline, points[3], watch, caption},
social_slots{afternoon{kicker "Afternoon: the capital", ...}, evening{kicker "Evening: the world", ...}}.

## Daily rules
- Coverage: water across all industries, investment and capital (M&A, PE, VC, project finance, utility rate cases), innovation (academia and companies), applications (municipal, industrial, energy, agriculture, mining, chips, data centers, produced water), challenges (scarcity, PFAS and contaminants, aging pipes, workforce, floods and drought), water equities and funds, regulation (EPA, state agencies, EU, Gulf and Asian water authorities), desalination and reuse, water security and transboundary water. Global, with a US decision maker in mind.
- Prefer the most consequential and most read stories among equally solid ones. Every fact needs a dated, linked, reliable source. Never invent or estimate a number; leave out anything you cannot confirm. Paraphrase; at most one short quote per source.
- Spotlight cadence: company changes on Mondays, leader and supplier on Wednesdays, innovation on Thursdays, investor on Fridays (or the first edition after). Keep each unchanged until its day. Supplier is one chemicals or technology provider profiled in depth, never a list of names. Profiles come from public, sourced facts; no photos of people.
- Firm in focus (capital.firm): one VC, PE or infrastructure investor profiled in depth, changes on Fridays with the investor spotlight; never a list.
- Water place of the week (place): a notable water site, landmark or water tourism destination anywhere in the world; changes on Mondays. Art is an original SVG illustration drawn by us in assets/art (never copied photos). Facts from the operator or government sources.
- Capital desk: newest deals first; keep 6 to 8; drop items older than about six months when newer ones exist.
- Watchlist: keep the core names; update the "on our radar" note when news moves a name. Show prices only if a source gives a dated close (the template does not show prices yet).
- Atlas: evergreen reference data. Refresh a figure only when its source publishes new data (WRI Aqueduct, UN WWDR and WPP, EPA needs surveys, World Bank, IDRA, LBNL). Review monthly.
- Events: keep upcoming water events in date order, drop past ones, add new ones when announced (official site first). List every Produced Water Society event published on producedwatersociety.com/calendar (all regional editions) with pws: true. Put the ISO start date on the first event for the countdown.
- No em or en dashes as punctuation. Politically neutral. General information, not investment advice.
- Social: headline under 60 chars, points under 45, caption under 600 with 4 to 6 hashtags; caption first paragraph is the page description (under 300 chars). Morning post is the lead story for US decision makers; afternoon is the capital or company story; evening is the global story for the Middle East and Asia waking up.

## Brand
Navy masthead #0b1a2b, water blue #2E9BE6 (ink #1F6FD1), reclaimed purple #7A3CC2, green #8CC63F (ink #4F8F1F), orange accent #E9A23B. Logo (chosen by Raj, Nov 20, 2026): lowercase "wcw" in the style of the fiopoin ring logo; the first w blue, the second w green, the c a split ring (white or navy on top, blue below) with a blue drop inside and an orange dot at the opening. Profile picture is the ring alone. Files in brand/, social kit in brand/social/. Headline type Newsreader, everything else Archivo.

## Schedule (America/Chicago)
- Daily edition: 04:17.
- Social (three posts a day, planned Nov 20, 2026; handles to be created by Raj): morning "the wire" 08:02, afternoon "the capital" 15:12, evening "the world" 20:07.
- All four brands keep at least 60 minutes apart. Daily order: 05:37 CEN midday, 06:42 FIOPO morning, 08:02 WCW morning, 09:27 Utica, 11:42 FIOPO midday, 12:47 Utica, 13:47 CEN evening, 15:12 WCW afternoon, 16:37 Utica, 17:42 FIOPO evening, 20:07 WCW evening, 22:32 CEN morning.

## Publish and verify
Commit as user "fiopoin" (noreply@fiopoin.com) and push to main. Verify the live site (desktop and phone) after every update before reporting done.

## Search engines
- After every published edition is verified live, notify search engines with IndexNow: WebFetch https://api.indexnow.org/indexnow?url=https://watercapitalwire.com/&key=e019ee25d0dd7e28c5bb93051c3967f6 and then the same with url=https://watercapitalwire.com/archive/<date>.html. The key file `e019ee25d0dd7e28c5bb93051c3967f6.txt` at the site root must stay in place. A 200 or 202 reply means accepted; a failure here never blocks publishing.
- Google Search Console and Bing Webmaster Tools verification codes go in site.json (google_site_verification, bing_site_verification); the template prints them.
- The homepage title leads with the brand name; archive pages lead with the headline. Footers link the sister sites (FIOPO Intelligence, Carbon Energy Nexus, Utica Midstream).

- Never name the owner or FIOPO LLC anywhere on the site.

## Story permalinks and news sitemap (Raj, Nov 29, 2026)
- build.py calls tools/permalinks.py, which writes one page per story at news/<date>/<slug>.html (the lead and every brief; on fiopoin the four stories), with NewsArticle and BreadcrumbList schema, a news desk byline, sources, links to the rest of the edition and contextual links to the sister publications. Headlines on the edition pages link to these pages. Never hand edit news/; never rename a published slug (slugs come from the date and headline, so do not edit a headline after the edition is published).
- The build also writes news-sitemap.xml (Google News format, last two days) and adds every story URL to sitemap.xml; robots.txt lists both sitemaps.
- IndexNow after each verified publish: besides the homepage and archive URL, WebFetch https://api.indexnow.org/indexnow?url=<story URL>&key=e019ee25d0dd7e28c5bb93051c3967f6 for each of today's news/<date>/*.html pages on https://watercapitalwire.com/.

## Social formats and reach (Raj, Dec 7, 2026: "they look copy paste each day; try new ways and be creative")
Ported from uticamidstream-site on Dec 8, 2026. What the numbers said on Dec 7 across the brand pages: LinkedIn averaged about 40 impressions a post and zero comments ever. Posts led by a named company or a deal drew 3 to 4 times the impressions of the rest. Every card used the same skeleton (kicker, headline, three bullets, watch), so the feed looked like one post repeated.
- Formats (tools/formats.py, shared engine copied from uticamidstream-site): the card's shape changes with the story. Set "format" on social and on each social_slots entry (afternoon is this site's middle slot), and fill that format's data from facts already sourced in the edition:
  - "number": one figure fills the card. Uses stat{value,label}; label is one plain sentence saying what the number is.
  - "versus": two values head to head. "versus": {"title", "a": {"label","value","n"}, "b": {"label","value","n"}, "note"}; value is the text shown, n the plain number for the tank level; note is one or two sentences of context.
  - "timeline": three or four dated steps. "timeline": [{"when","what"}], when short ("Dec 9", "Q1 2027", "2029"), what under 60 characters.
  - "question": a real question to the reader with two answers, built to get comments. "question": {"ask" (under 80 characters), "a", "b" (each under 45 characters, both fair, neither a strawman), "fact" (one sourced line)}. Never on deaths, injuries or attacks; politically neutral; no investment calls. Use it at least three times a week.
  - "quote": one short attributed line. "quote": {"text" (under 120 characters, exact words from the cited source), "who", "role"}. At most one per day.
  - "classic": the older layouts. Use it only when nothing else fits.
- The three slots of a day must use three different formats, and a slot should not repeat yesterday's format. If "format" is missing, the builder rotates among the formats whose data exists. Editions before 2026-12-08 keep their classic cards (date gate FORMATS_FROM in build.py).
- Lead the social slots with companies, deals, prices and decisions people can act on. Use conflict news as the reason something moved, not as the hook.
- Captions, first line: the first 125 characters carry the number or the stake and who it hits; attribution goes in the second sentence.
- When the slot's format is "question", the caption ends with the same question and "A or B?" so the comment prompt matches the card.
- Check the card with Read after every build: nothing clipped, numbers right, the format looks like itself.

## Card design system (Raj approved Dec 7, 2026)
Water Capital Wire uses "The Waterline" (tools/cards/wcw.py, shared helpers in tools/cards/common.py, both copied from uticamidstream-site): water fills every card under the navy masthead; dawn sky and blue water in the morning, daylight and green water in the afternoon, night sky and purple water with orange accents in the evening. The big number is half submerged, versus is two tanks filled to their true levels, the timeline climbs a river gauge staff, the question is two drops A and B. Never borrow another site's system. build.py tries the brand card first (number, versus, timeline, question) and falls back to tools/formats.py, then the classic layouts, only when the text does not fit. Keep question asks under 80 characters and answers under 45 so the brand card fits. Run build.py from any directory; it changes to the repo root, which the card module's font paths need.

## IndexNow and visit counting (Raj, Dec 7, 2026)
- IndexNow now runs from GitHub Actions (.github/workflows/indexnow.yml): after every push to main it waits for the Pages deploy, then POSTs every new or changed .html page to api.indexnow.org with this site's key (site.json indexnow_key). WebFetch calls to api.indexnow.org fail from the agent (client error), so they never reached the engines; do not rely on them. Check the run under the repo's Actions tab if needed. A manual run (workflow_dispatch) submits the whole sitemap.
- Google ignores IndexNow. Google learns pages from sitemap.xml, news-sitemap.xml and links, and indexing requests in Search Console (about 10 a day per account), which the daily traffic report task makes.
- Visits are counted with GoatCounter (site.json goatcounter = "watercapitalwire", dashboard https://watercapitalwire.goatcounter.com). No cookies, no personal data; build.py adds the script to every page, widens the CSP for gc.zgo.at and the counter host only, and switches privacy.html to the GoatCounter wording. Never add other third party scripts.

## Deep story pages (Raj, Dec 7, 2026)
Google leaves short pages that summarize other outlets unindexed. So the story pages carry original analysis that exists nowhere else, printed only on news/<date>/<slug>.html, never on the front page.
- Which stories: the lead and the briefs with ids "money" and "world". Add it to the story object in the content JSON as "deep": {"sections": [{"title", "paras": []}], "sources": [{"name", "url"}]}. Other stories may have one when there is material.
- Length and shape: 300 to 500 words across three or four sections with these titles in this order, skipping one only when there is nothing solid to say: "How we got here" (the decisions, prices or events that led here, with dates), "The numbers in context" (today's figure against last year, the prior period, peers or the market size, each comparison sourced), "Who is exposed" (named companies, regions, buyers, ratepayers or investors and how), "What comes next" (dated catalysts: votes, filings, earnings, start ups, deadlines).
- It is analysis written by the desk, not a longer paraphrase of the main article: bring in at least two sources beyond the story's own (filings, agency data, company releases, earlier reporting) and list them in deep.sources. Every number and claim is sourced and dated; never invent, estimate or round up a figure; if a comparison cannot be sourced, leave it out. Paraphrase; at most one short quote per source. No em or en dashes. Plain, declarative, human prose; no filler, no "in conclusion", no hype. Politically neutral; general information, not investment advice.
- Check one story page with Read or Playwright after the build: the sections print under the story, the sources list merges both sets, nothing is cut off.


## Search engines and AI crawlers (Raj, Dec 8, 2026)
- robots.txt (built by build.py) names and welcomes Google (and Google-Extended for Gemini), Bing (which also feeds DuckDuckGo, Yahoo and Copilot), DuckDuckGo, Apple, Yandex, Seznam, Naver, Petal, OpenAI (GPTBot, OAI-SearchBot, ChatGPT-User), Anthropic (ClaudeBot, Claude-SearchBot, Claude-User), Perplexity, Meta, Amazon, Mistral, You.com, Common Crawl, Cohere and ByteDance, plus a catch-all for any other crawler (xAI names no crawler for Grok, so the catch-all covers it). Never block or remove any of them. llms.txt is the guide for AI assistants.
- fiopoin-site runs .github/workflows/crawler-access.yml every morning (13:17 UTC): it fetches all five sites as each of these crawlers and fails if any is blocked or gets an error. The daily indexing monitor reads its result.
