# trlibrary.com search & AI visibility digest
Generated 2026-12-15T13:28:49+00:00 from https://seo.labs.trlibrary.com. Full data: see 'Raw data' at the end.

## How to use this
This briefing is for doing the work, not only describing it. An assistant pointed here has four jobs, in this order:

1. **Work queue** (next section): audit fixes, internal links and structured data, ranked, each with the pages, who can fix it (the TRPL team in Drupal, or FiveJars), the Drupal steps and how to check it worked. Propose the exact change for the top TRPL tasks; once approved, carry it out (or package it for FiveJars).
2. **Drafted recommendations**: titles, descriptions and content for pages with search upside.
3. **Opportunities**: pages to strengthen, merge or rewrite.
4. **AI visibility and visitor experience**: what AI assistants say about the Library and where /visit pages fall short.

House rules for any change:

- Nothing on trlibrary.com changes without the communications team's approval. Once approved, make the change (if you have Drupal access) or hand it over ready to paste; never stop at a recommendation when a work-queue task can be carried out.
- After any change, log it in config/changes.yml (date, page, kind, what) so the next run holds the page and reports before/after numbers.
- Pages listed under 'Recently changed' were just edited: don't recommend changing them again until their hold ends; judge them by the before/after numbers.
- Never invent historical facts, dates, names, prices or hours. Use only what the page already says, or flag it for verification.
- Never quote or paraphrase Theodore Roosevelt. Say 'consider a verified TR quote about X' instead.
- Voice: friendly, plain, concrete (a knowledgeable park ranger, not a professor). Keep 'we/our/us' to a minimum.
- No specific years in visitor copy; write seasons as months.
- A Library visit takes about 3 1/2 hours. Never present a shorter visit as typical.
- Nonpartisan: no current political figures or debates.
- Page titles: the site appends ' | Theodore Roosevelt Presidential Library' automatically; suggest only the page-specific part, 60 characters or fewer.
- Meta descriptions: 120-155 characters with a reason to click.
- Recommend selectively: lead with one to three moves (start from 'This week's moves'), then a short 'what else we checked' list, each with a one-line reason it can wait.
- Size gains honestly: name how the gain happens (a new ranking, a higher position, or more clicks at the same position); a page that already ranks already gets some clicks; upside figures rank options and are never forecasts.
- Website changes are made in Drupal Layout Builder by the TRPL team; bugs and features go to the developers (FiveJars).

## Work queue: what to fix next, who fixes it, and how
50 tasks (2 search, 23 audit, 6 internal links, 17 structured data, 2 AI visibility); 11 with FiveJars or blocked. Ranked by severity x the Google audience of the pages involved. Full lists, every page, and step-by-step Drupal recipes: https://seo.labs.trlibrary.com/data/work_queue.json

### This week's moves
1. **Broken internal addresses: add 301 redirects** (`links:broken`): high priority; pages involved get 522 Google impressions (28 days). Start with: /orders/613/tickets; /orders/613/calendar; /events/613/detail/6a04cbc9b396e88c8b5609dd.
2. **The Theodore Roosevelt entity has 2 values to fix** (`schema:sitewide:tr_entity_values`): medium priority; affects the whole site. Start with: Every /tr page repeats this entity, so a wrong or missing value repeats on all of them. alternateName lacks “Teddy Roosevelt” · award holds several honors in one string; list each one separately.
3. **Pages ranking well that people skip: rewrite title and description** (`search:low_ctr`): medium priority; pages involved get 1,619,136 Google impressions (28 days). Start with: /tr/presidency/brownsville; /tr/family/family-tree; /tr/presidency/roosevelt-corollary.

### What else we checked (and why it can wait)
- Restaurant and store hours are listed as the museum's hours (`schema:sitewide:mixed_hours`): FiveJars work; send as a ticket
- Same topic on two pages (merge or differentiate) (`links:duplicate_topics`): needs a decision first (merge or archive)
- Add internal links where pages already mention each other (`links:add`): same area as a move this week (internal links); next in line
- Strengthen pages ranking just off the top for searches people make (`search:striking_distance`): same area as a move this week (search); next in line
- Pages nothing links to (`links:orphans`): same area as a move this week (internal links); next in line
- No H1 heading (`audit:h1_missing`): smaller reach (60,590 Google impressions vs 522 for this week's moves)
- Get onto pages AI cites that leave the Library out (`ai:ask_to_be_added`): smaller reach (0 Google impressions vs 522 for this week's moves)
- Same title as another page (`audit:title_duplicate`): smaller reach (13,400 Google impressions vs 522 for this week's moves)

**How to work it**
1. Pick tasks from the top of the queue (or a page job, to do everything on one page at once). Pages marked held changed recently and are being measured: leave their titles, descriptions and copy alone (adding markup or links to them is fine).
2. Write the exact change: new title/description, the sentence with the link, the markup fields, the redirect. Use only facts already on the page.
3. Get approval from the communications team before changing the live site. Merges, archiving and anything sitewide always need approval.
4. If you have Drupal admin access, make TRPL-owned changes yourself using the recipe. Content changes to a page can be saved as a draft first.
5. For FiveJars-owned tasks, write a Basecamp to-do: what's wrong, example URLs, the ready-to-paste JSON-LD or setting, how to check.
6. Check the live page afterwards (view source for meta tags and JSON-LD; follow redirects with curl).
7. Log each change in config/changes.yml (date, page, kind, what) so the next run holds the page and reports before/after numbers.

| # | Task | Area | Who | Pages/items | Status | Id |
|---|---|---|---|---|---|---|
| 1 | Broken internal addresses: add 301 redirects | internal links | TRPL | 8 | to do | links:broken |
| 2 | Restaurant and store hours are listed as the museum's hours | structured data | FiveJars | 1 | to do | schema:sitewide:mixed_hours |
| 3 | The Theodore Roosevelt entity has 2 values to fix | structured data | TRPL | 1 | to do | schema:sitewide:tr_entity_values |
| 4 | Pages ranking well that people skip: rewrite title and description | search | TRPL | 20 | to do | search:low_ctr |
| 5 | Same topic on two pages (merge or differentiate) | internal links | TRPL | 20 | needs approval | links:duplicate_topics |
| 6 | Add internal links where pages already mention each other | internal links | TRPL | 574 | to do | links:add |
| 7 | Strengthen pages ranking just off the top for searches people make | search | TRPL | 30 | to do | search:striking_distance |
| 8 | Pages nothing links to | internal links | TRPL | 42 | to do | links:orphans |
| 9 | No H1 heading | audit | TRPL | 29 | to do | audit:h1_missing |
| 10 | Get onto pages AI cites that leave the Library out | ai visibility | TRPL | 5 | to do | ai:ask_to_be_added |
| 11 | Same title as another page | audit | TRPL | 32 | to do | audit:title_duplicate |
| 12 | TR history section pages: add Article / CollectionPage markup (template, all pages at once) | structured data | FiveJars | 1 | to do | schema:tr_hubs |
| 13 | Searches AI assistants run where trlibrary.com isn't on page one | ai visibility | TRPL | 2 | to do | ai:searches_we_miss |
| 14 | Turn on IndexNow so Bing and Copilot see changes within hours | audit | FiveJars | 1 | to do | setup:indexnow |
| 15 | Missing Open Graph tags | audit | TRPL | 10 | to do | audit:og_missing |
| 16 | Same title as another page (Video pages: fix once in the video template) | audit | FiveJars | 32 | to do | audit:title_duplicate:template |
| 17 | The live llms.txt has drifted from the site: 25 pages to add | structured data | TRPL | 1 | to do | schema:sitewide:llms_drift |
| 18 | 251 articles use the site logo as their Article image | structured data | FiveJars | 1 | to do | schema:sitewide:article_image |
| 19 | No meta description (Video pages: fix once in the video template) | audit | FiveJars | 17 | to do | audit:meta_missing:template |
| 20 | Missing Open Graph tags (Video pages: fix once in the video template) | audit | FiveJars | 17 | to do | audit:og_missing:template |
| 21 | Links that go through a redirect | internal links | TRPL | 73 | to do | links:via_redirect |
| 22 | Sitemap lists a /node/ URL instead of a readable path | audit | TRPL | 35 | to do | audit:unaliased_url |
| 23 | Related pages that don't link to each other | internal links | TRPL | 27 | to do | links:related |
| 24 | No meta description | audit | TRPL | 9 | to do | audit:meta_missing |
| 25 | Heading levels skip (e.g. H2 straight to H4) | audit | TRPL | 152 | to do | audit:heading_skip |
| 26 | Title over 60 characters, not counting the site-name suffix | audit | TRPL | 93 | to do | audit:title_too_long |
| 27 | More than 4 clicks from the homepage | audit | TRPL | 140 | to do | audit:deep_page |
| 28 | Same meta description as another page | audit | TRPL | 45 | to do | audit:meta_duplicate |
| 29 | Under 150 words of body text | audit | TRPL | 237 | to do | audit:thin_content |
| 30 | Title under 15 characters, not counting the site-name suffix | audit | TRPL | 139 | to do | audit:title_too_short |

### Task details (TRPL can do these now)
**1. Broken internal addresses: add 301 redirects** (`links:broken`, 8 items)
- How: Configuration > Search and metadata > URL redirects > Add redirect: From = broken path, To = target, 301. If Drupal warns the path looks valid, submit again. Bulk: import redirects.csv. Also fix the link on the source page when the target is known.
- Done when: The old address returns 301 to the target
  - `/orders/613/tickets`, 313 impr., -> https://access.trlibrary.com/orders/613/tickets (high)
  - `/orders/613/calendar`, 41 impr., -> https://access.trlibrary.com/orders/613/calendar (high)
  - `/events/613/detail/6a04cbc9b396e88c8b5609dd`, -> https://access.trlibrary.com/events/613/detail/6a04cbc9b396e88c8b5609dd (high)
  - `/auth/613/members`, 39 impr., -> https://access.trlibrary.com/auth/613/members (high)
  - `/about/trustees/edward-okeefe`, -> /podcast/good-citizen/edward-okeefe (high)
  - `/events/613/detail/6a4a8cb76c7bf23066004d67`, -> https://access.trlibrary.com/events/613/detail/6a4a8cb76c7bf23066004d67 (high)
  - `/place/land/badlands`, -> /quiz/badlands (medium)
  - `/membership/613/join`, 129 impr., -> /membership (low)

**3. The Theodore Roosevelt entity has 2 values to fix** (`schema:sitewide:tr_entity_values`, 1 items)
- How: Edit the meta tags of the “Who was TR” hub page (Schema.org Person). The values are set once there and FiveJars' code prints them on every /tr page. Check names and dates against the Historical Accuracy Standard before saving.
- Done when: The issue no longer appears in schema.json after the next weekly run

**4. Pages ranking well that people skip: rewrite title and description** (`search:low_ctr`, 20 items)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: Click-through rate rises at the same position (change log before/after)
  - `/tr/presidency/brownsville`, 329,258 impr.
  - `/tr/family/family-tree`, 148,174 impr.
  - `/tr/presidency/roosevelt-corollary`, 111,173 impr.
  - `/tr/family/fdr-connection`, 85,433 impr.
  - `/tr/tr-mount-rushmore`, 243,892 impr.
  - `/tr/presidency/square-deal`, 90,096 impr.
  - `/tr/presidency/bully-pulpit`, 67,528 impr.
  - `/tr/presidency/trust-busting`, 65,054 impr.
  - ...and 12 more in work_queue.json

**5. Same topic on two pages (merge or differentiate)** (`links:duplicate_topics`, 20 items)
- How: Two pages compete for one subject. Pick the stronger page (clicks, depth), move anything unique onto it, then archive the other and add a 301 from its alias and /node/NID. Get approval first; draft before publishing.
- Done when: One page per topic; the other 301s to it
  - `/tr/tr-mount-rushmore`, 253,006 impr., mount rushmore: /tr/tr-mount-rushmore vs /tr/legacy/mount-rushmore
  - `/tr/rise-to-power/san-juan-hill`, 41,421 impr., rough riders: /tr/rise-to-power/san-juan-hill vs /tr/rise-to-power/rough-riders
  - `/tr/rise-to-power/sagamore-hill`, 31,501 impr., sagamore hill: /tr/rise-to-power/sagamore-hill vs /tr/homes-and-places/sagamore-hill
  - `/tr/people/booker-t-washington`, 31,422 impr., booker t washington: /tr/people/booker-t-washington vs /tr/presidency/booker-t-washington
  - `/tr/people/alice-longworth`, 23,500 impr., alice roosevelt longworth: /tr/people/alice-longworth vs /tr/people/alice-longworth/complex-legacy
  - `/tr/quotes/misquotes`, 19,090 impr., common misquotes: /tr/quotes/misquotes vs /tr/myths/misquotes
  - `/tr/new-york-politics/alice-lee`, 13,632 impr., alice hathaway lee roosevelt: /tr/new-york-politics/alice-lee vs /tr/people/alice-lee
  - `/tr/new-york-politics/alice-lee`, 13,632 impr., alice lee: /tr/new-york-politics/alice-lee vs /tr/people/alice-lee
  - ...and 12 more in work_queue.json

**6. Add internal links where pages already mention each other** (`links:add`, 574 items)
- How: Open the source page's Layout. Edit the text block that contains the context sentence and turn the [[bracketed]] words into a link to the target path (relative, e.g. /tr/tr-shot). Don't write new sentences just to hold a link. Save the block, then Save layout.
- Done when: The link appears on the source page; the target's links-in count rises next week
  - `/tr/timeline`, 49,857 impr., [[Roosevelt family]] -> /tr/family; [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Quentin Roosevelt]] -> /tr/people/quentin
  - `/visit/exhibits/main`, 6,362 impr., [[Roosevelt family]] -> /tr/family; [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Booker T. Washington]] -> /tr/people/booker-t-washington
  - `/tr`, 11,026 impr., [[Bully Pulpit]] -> /tr/presidency/bully-pulpit; [[Booker T. Washington]] -> /tr/people/booker-t-washington; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill
  - `/tr/presidency/white-house-family`, 2,358 impr., [[Quentin Roosevelt]] -> /tr/people/quentin; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Edith Roosevelt]] -> /tr/rise-to-power/edith-roosevelt
  - `/tr/thanksgiving`, 1,863 impr., [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Pine Knot]] -> /tr/homes-and-places/pine-knot
  - `/podcast/good-citizen/edward-okeefe`, 382 impr., [[rough riders]] -> /tr/rise-to-power/san-juan-hill; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[executive power]] -> /tr/presidency/executive-power
  - `/tr/birthday`, 3,535 impr., [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Alice Hathaway Lee]] -> /tr/new-york-politics/alice-lee; [[Governor of New York]] -> /tr/rise-to-power/governor
  - `/tr/family/family-tree`, 148,174 impr., [[Quentin Roosevelt]] -> /tr/people/quentin; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Kermit Roosevelt]] -> /tr/people/kermit
  - ...and 260 more in work_queue.json

**7. Strengthen pages ranking just off the top for searches people make** (`search:striking_distance`, 30 items)
- How: Open the page and make it the best answer to that exact search: use the search's words in the title or a heading, answer it plainly in the first paragraph, add the specifics people want (facts already on the site), and link to it from 2-3 related pages. Don't rewrite a page that already ranks in the top 3 for its main search.
- Done when: Average position for the search improves over the next 4 weeks (change log before/after)
  - `/tr/presidency/bully-pulpit`, 32,915 impr., "bully pulpit" #4.1, move up from #4 to about #3, upside ~3578 clicks/28d
  - `/tr/post-presidency/river-of-doubt`, 35,670 impr., "roosevelt river" #8.7, move up from #9 to about #5, upside ~2140 clicks/28d
  - `/tr/people/quentin`, 28,754 impr., "quentin roosevelt" #9.7, move up from #10 to about #5, upside ~1717 clicks/28d
  - `/tr/tr-mount-rushmore`, 49,439 impr., "mount rushmore" #11.5, move up from #12 to about #8, upside ~1473 clicks/28d
  - `/tr/tr-mount-rushmore`, 11,092 impr., "mount rushmore presidents" #4.6, move up from #5 to about #3, upside ~1190 clicks/28d
  - `/tr/speeches/man-in-the-arena`, 12,915 impr., "the man in the arena" #4.5, move up from #4 to about #3, upside ~1099 clicks/28d
  - `/tr/speeches/man-in-the-arena`, 11,163 impr., "man in the arena" #5.2, move up from #5 to about #3, upside ~1021 clicks/28d
  - `/tr/people/jacob-riis`, 17,413 impr., "jacob riis" #8.1, move up from #8 to about #5, upside ~914 clicks/28d
  - ...and 22 more in work_queue.json

**8. Pages nothing links to** (`links:orphans`, 42 items)
- How: Add 2-3 links to this page from the pages listed under 'link from' (each has the sentence and words to link).
- Done when: At least two pages link in
  - `/tr/tr-importance`, 44,485 impr.
  - `/tr/pre-presidency-political-accomplishments`, 35,242 impr.
  - `/tr/10-myths-teddy-bear`, 20,361 impr.
  - `/tr/fake-quotes`, 12,366 impr.
  - `/programs`, 8,291 impr.
  - `/research/books-by-roosevelt`, 6,689 impr.
  - `/join-us`, 6,306 impr.
  - `/tr/tr-save-the-bison`, 4,758 impr.
  - ...and 34 more in work_queue.json

**9. No H1 heading** (`audit:h1_missing`, 29 pages)
- How: Open the page's Layout (/node/NID/layout). Make sure the top section shows the page title block (Content fields > Title), which renders as the H1; or change the first heading in the top text block to Heading 1. Save layout.
- Done when: Exactly one H1
  - `/tr/presidency/executive-actions/action`, 41,965 impr., no H1
  - `/tr/presidency/executive-actions/story`, 15,778 impr., no H1
  - `/research/family-tree`, 1,255 impr., no H1
  - `/visit/maps/campus`, 394 impr., no H1
  - `/grand-opening/photos/july4`, 363 impr., no H1
  - `/grand-opening/photos/july3`, 139 impr., no H1
  - `/membership/neighbor`, 122 impr., no H1
  - `/grand-opening/photos/july2`, 91 impr., no H1
  - ...and 21 more in work_queue.json

**10. Get onto pages AI cites that leave the Library out** (`ai:ask_to_be_added`, 5 items)
- How: Read the page. If it's a list of things to do or a travel guide that names nearby attractions, find the author or the update/contact link and ask to be added, with a two-sentence blurb (what the Library is, why it's worth the stop, about 3 1/2 hours) and a photo. Draft the note for approval; nothing goes out without it.
- Done when: The page names the Library (next weekly run re-reads it)
  - `https://medorand.org`, other, cited in 1 answers; names North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park
  - `https://medorachamber.org`, other, cited in 1 answers; names North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park
  - `https://wanderlog.com`, other, cited in 1 answers; names North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park
  - `https://fargomom.com`, other, cited in 1 answers; names North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park
  - `https://perceptionillusion.com`, other, cited in 1 answers; names North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park

**11. Same title as another page** (`audit:title_duplicate`, 32 pages)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: No other page has the same title
  - `/visit/exhibits/kennerly`, 11,466 impr., title "In the Room: David Hume Kennerly Photo Exhibition" (49 chars), same as /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf
  - `/project/native-plant-project`, 574 impr., title "Native Plant Project" (20 chars), same as /video/view/1SqdaUrbU7U
  - `/events/teddycon`, 401 impr., title "Theodore Roosevelt Convention (#TeddyCon)" (41 chars), same as /event/24
  - `/visit/accessibility`, 221 impr., title "Accessibility" (13 chars), same as /visit/faq/accessibility
  - `/alexander-hamilton-speaks`, 152 impr., title "Alexander Hamilton Speaks" (25 chars), same as /hamilton-speaks-the-study
  - `/node/246`, 145 impr., title "Book Talk: Candice Millard's The River of Doubt" (47 chars), same as /video/view/dRIXs_adw7U
  - `/press/clips`, 101 impr., title "In the News" (11 chars), same as /video/in-the-news
  - `/visit/faq/accessibility`, 84 impr., title "Accessibility" (13 chars), same as /visit/accessibility
  - ...and 24 more in work_queue.json

**13. Searches AI assistants run where trlibrary.com isn't on page one** (`ai:searches_we_miss`, 2 items)
- How: These are the searches the assistants ran before answering a question where they left the Library out. Find the trlibrary.com page that should answer each one (or note that none does). Strengthen that page for the search: say it in the title or a heading and answer it in the first paragraph, with facts already on the site. If no page fits, propose one.
- Done when: trlibrary.com ranks top 10 for the search (Search Console) and the next AI run cites it
  - `indoor things to do in Medora ND`, run by Gemini; we rank nowhere
  - `rainy day activities Medora North Dakota`, run by Gemini; we rank nowhere

**15. Missing Open Graph tags** (`audit:og_missing`, 10 pages)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: og:title and og:description are present
  - `/visit/teddy-trail`, 914 impr.
  - `/rsvp/midwinter`, 69 impr.
  - `/quiz/who-was-tr`, 57 impr.
  - `/project/how-the-library-works`, 26 impr.
  - `/birthdaycard`, 19 impr.
  - `/quiz/the-boardwalk`, 14 impr.
  - `/quiz/native-plant-project`, 9 impr.
  - `/quiz/badlands-wildlife-family`, 6 impr.
  - ...and 2 more in work_queue.json

**17. The live llms.txt has drifted from the site: 25 pages to add** (`schema:sitewide:llms_drift`, 1 items)
- How: Edit the sections at /admin/content/llms-txt/sections: add the new pages under their heading and remove or repoint the links that left the sitemap. The draft has the wording for each new line.
- Done when: The issue no longer appears in schema.json after the next weekly run

**21. Links that go through a redirect** (`links:via_redirect`, 73 items)
- How: Edit the link on each source page so it points straight at the final address.
- Done when: Links point at the final address
  - `/holidays`, -> /holiday-2026
  - `/grand-opening/talks`, -> /
  - `/calendar/daily-activity/david-hume-kennerly-exhibition`, -> /calendar/daily-activity/room-sixty-years-front-lines-history
  - `/support-trpl`, -> /support
  - `/press`, -> /about/press
  - `/latest-news`, -> /about/press
  - `/donate`, -> /support
  - `/project/native-plants`, -> /project/native-plant-project
  - ...and 65 more in work_queue.json

### Page jobs: everything to fix on one page, busiest pages first
| Page | Impr. | Fixes | Links to add | Markup |  |
|---|---|---|---|---|---|
| /tr/tr-mount-rushmore | 243892 | – | [[executive power]] -> /tr/presidency/executive-power | – |  |
| /tr/family/family-tree | 148174 | – | [[Quentin Roosevelt]] -> /tr/people/quentin; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Kermit Roosevelt]] -> /tr/people/kermit | – |  |
| /tr/family/fdr-connection | 85433 | – | [[Assistant Secretary of the Navy]] -> /tr/rise-to-power/assistant-navy-secretary | – |  |
| /tr/family | 71474 | – | [[World War I]] -> /tr/people/ethel/world-war-i | – |  |
| /tr/presidency/bully-pulpit | 67528 | – | [[Doris Kearns Goodwin]] -> /about/trustees/doris-kearns-goodwin | – |  |
| /tr/timeline | 49857 | heading_skip | [[Roosevelt family]] -> /tr/family; [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Quentin Roosevelt]] -> /tr/people/quentin | – |  |
| / | 47437 | title_too_long, heading_skip | [[Elkhorn Ranch]] -> /tr/badlands/elkhorn-ranch | – |  |
| /tr/presidency-timeline | 46377 | heading_skip | [[Nobel Peace Prize]] -> /tr/presidency/nobel-peace-prize | – |  |
| /tr/tr-importance | 44395 | – | [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill; [[Leonard Wood]] -> /tr/people/leonard-wood; [[national forests]] -> /tr/presidency/conservation/national-forests | – |  |
| /tr/presidency/executive-actions/action | 41965 | h1_missing, thin_content | – | – |  |
| /bullet-speech | 37585 | deep_page, h1_multiple | – | – |  |
| /podcast/good-citizen/senator-chris-murphy | 35091 | deep_page, heading_skip, meta_duplicate | – | – |  |
| /tr/pre-presidency-political-accomplishments | 35076 | – | [[Naval War of 1812]] -> /tr/new-york-politics/naval-war-of-1812 | – |  |
| /tr/complex-legacy/imperialism | 31173 | title_too_long | [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill | – |  |
| /tr/people/quentin | 30232 | – | [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[World War I]] -> /tr/people/ethel/world-war-i | – |  |

### Waiting on FiveJars or blocked (already ticketed; check whether they've landed, don't re-ask)
- Sitewide markup doesn't link to the Library's Wikipedia entry (`schema:sitewide:sameas`): blocked, the per-page sameAs field is capped at 255 characters; FiveJars asked to raise it. Wikidata is in place; Wikipedia and Bluesky go back in once it's raised
- No admission information in the markup (`schema:sitewide:admission`)
- Good Citizen episodes: add PodcastEpisode markup (template, all pages at once) (`schema:podcast_episode`)
- Trip itineraries: add TouristTrip markup (template, all pages at once) (`schema:itineraries`)
- Good Citizen podcast page: add PodcastSeries markup (template, all pages at once) (`schema:podcast_series`)
- Video playlists: add ItemList / VideoObject markup (template, all pages at once) (`schema:video_playlists`)
- 274 pages have dates without a colon in the time zone (`schema:sitewide:date_format`)
- 93 articles are labelled og:type “website” (`schema:sitewide:og_type`)
- Pages with Q&A: add FAQPage markup (template, all pages at once) (`schema:faq`)
- Press releases: add Article / NewsArticle markup (template, all pages at once) (`schema:press`)
- Trustee profiles: add Person / ProfilePage markup (template, all pages at once) (`schema:trustees`)


## Data freshness
| Source | State | Updated | Details |
|---|---|---|---|
| audit | ok | 2026-12-14T12:41:21+00:00 | Crawled 1162 pages, health 95/100 |
| ranks | ok | 2026-12-14T12:48:45+00:00 | 45 keywords checked |
| opportunities | ok | 2026-12-15T13:28:38+00:00 | 130 striking-distance queries, 57 low-CTR pages |
| gsc | ok | 2026-12-15T13:28:38+00:00 | 25000 queries, 3206 pages (2026-11-15 to 2026-12-12); 270 changed pages tracked |
| ai_visibility | error | 2026-12-14T12:51:48+00:00 | 23 answers from ChatGPT, Gemini, Perplexity; 46 failed: OpenAI 404: {   "error": {     "message": "The model `gpt-5-mini` has been deprecated, learn more here: https://platform.openai.com/docs/deprecations" |
| tips | ok | 2026-12-14T13:10:42+00:00 | Gemini wrote tips for 8 pages |
| digest | ok | 2026-12-14T13:29:27+00:00 | llms.txt, digest.md and digest.json rebuilt |
| checkout | ok | 2026-12-15T13:28:49+00:00 | Checkout completion n/a; steps not tracked: view_item, add_to_cart, begin_checkout, add_payment_info |
| curate | ok | 2026-12-14T12:41:21+00:00 | 25 discovered keywords and 8 discovered questions tracked; 0 changes today |
| ux | ok | 2026-12-14T13:05:32+00:00 | 82 pages; PageSpeed on 81; AI task check by gemini (gemini-3.8-flash); GA4 on; Clarity off; 1 errors, e.g. PageSpeed /visit/maps: PageSpeed 500: {   "error": {     "code": 500,     "message": "Lighthouse returned error: PAGE_HUNG. Lighthouse was unable to reliably load the URL you requeste |
| links | ok | 2026-12-14T13:06:47+00:00 | 1198 pages crawled; 8 broken internal links (redirects proposed); 686 suggested links; 42 orphan pages; 27 related pairs without links |
| schema | ok | 2026-12-14T13:07:49+00:00 | 774/911 content pages have their own markup; 9 sitewide issues |
| indexnow | skipped | 2026-12-15T13:28:49+00:00 | No IndexNow key yet: see the work queue task 'Turn on IndexNow'. |

## Google Search (Search Console)
2026-11-15 to 2026-12-12 vs the prior 28 days: **37,474 clicks** (prior 40,899), 3,223,955 impressions (prior 2,856,530), CTR 1.2% (prior 1.4%), average position 5.8 (prior 5.7). Branded clicks 7186, non-branded 10334, search term hidden by Google 19954.

### Top non-branded searches (people who didn't search our name)
| Search | Clicks | Impr. | Pos. |
|---|---|---|---|
| brownsville affair | 4 | 326327 | 2 |
| roosevelt family | 11 | 135068 | 3.5 |
| mount rushmore | 11 | 49481 | 11.5 |
| roosevelt river | 1 | 36215 | 8.8 |
| bully pulpit | 44 | 32915 | 4.1 |
| quentin roosevelt | 10 | 32493 | 9.8 |
| sagamore hill | 1 | 27399 | 8.3 |
| square deal | 110 | 26556 | 3.9 |
| theodore roosevelt | 79 | 26085 | 6.1 |
| chris murphy | 17 | 23498 | 11.7 |
| roosevelt corollary | 46 | 22538 | 3.7 |
| mt rushmore | 5 | 22182 | 12.2 |
| susannah cahalan | 1 | 19088 | 11.2 |
| jacob riis | 130 | 17428 | 8.1 |
| bill kristol | 4 | 16076 | 12.2 |
| karl rove | 15 | 14877 | 6.2 |
| the man in the arena | 323 | 13024 | 4.5 |
| kermit roosevelt | 33 | 12847 | 5.3 |
| man in the arena | 210 | 11450 | 5.3 |
| mount rushmore presidents | 30 | 11104 | 4.6 |
| booker t washington | 5 | 9009 | 11.6 |
| teddy roosevelt | 43 | 8682 | 9.4 |
| alice roosevelt | 29 | 7863 | 6.7 |
| archibald roosevelt | 3 | 7838 | 7.7 |
| rough riders | 8 | 7805 | 9.3 |

### Top pages
| Page | Clicks | Prior | Impr. | Pos. |
|---|---|---|---|---|
| / | 4552 | 6633 | 44983 | 5.7 |
| /tickets?utm_source=gbp&utm_medium=organic | 3591 | 1556 | 28732 | 3.8 |
| /tr/speeches/man-in-the-arena | 2070 | 1243 | 59951 | 4.7 |
| /tr/family/fdr-connection | 1728 | 1882 | 85433 | 3.4 |
| /tr/presidency/square-deal | 1256 | 1195 | 90096 | 3.7 |
| /tickets | 1213 | 2000 | 34345 | 3.4 |
| /tr/presidency/trust-busting | 1020 | 1175 | 65054 | 3.6 |
| /bullet-speech | 598 | 586 | 37584 | 3.9 |
| /visit | 582 | 1004 | 36425 | 3.8 |
| /tr/presidency/ten-facts | 582 | 505 | 13708 | 4.2 |
| /tr/tr-importance | 566 | 346 | 44395 | 5.1 |
| /tr/people/jacob-riis | 521 | 566 | 56694 | 5.9 |
| /tr/quotes | 514 | 596 | 18260 | 4.4 |
| /tr/tr-mount-rushmore | 501 | 463 | 243892 | 7.7 |
| /tr/presidency/food-and-drug | 454 | 427 | 39976 | 4.6 |
| /tr/family/family-tree | 426 | 406 | 148174 | 4.3 |
| /tr/presidency/panama-canal | 411 | 431 | 62521 | 4.9 |
| /tr/complex-legacy/imperialism | 327 | 315 | 31172 | 5.9 |
| /tr/presidency-timeline | 316 | 316 | 46377 | 4.9 |
| /tr/rise-to-power/san-juan-hill | 298 | 398 | 26598 | 4.3 |
| /tr/presidency/roosevelt-corollary | 291 | 391 | 111173 | 4.3 |
| /tr/pre-presidency-political-accomplishments | 285 | 383 | 35076 | 6.3 |
| /tr/presidency/conservation/national-parks | 271 | 217 | 16719 | 5.4 |
| /tr/presidency/bully-pulpit | 262 | 234 | 67528 | 4 |
| /visit/hours | 254 | 368 | 20759 | 2.4 |

## Opportunities (ranked)
_Upside is sized against a realistic next step (a few places up, not #1), minus the clicks the page already gets, using a rough industry click-through curve; overlapping searches for one page aren't added twice. Use it to rank opportunities, never as a forecast, and say how the gain would happen: a new ranking, a higher position, or more clicks at the same position._

### Striking distance: ranking 4-20 with demand; strengthen the page for the exact search
| Search | Page | Pos. | Impr. | How | Upside |
|---|---|---|---|---|---|
| bully pulpit | /tr/presidency/bully-pulpit | 4.1 | 32915 | move up from #4 to about #3 | 3578 |
| roosevelt river | /tr/post-presidency/river-of-doubt | 8.7 | 35670 | move up from #9 to about #5 | 2140 |
| quentin roosevelt | /tr/people/quentin | 9.7 | 28754 | move up from #10 to about #5 | 1717 |
| mount rushmore | /tr/tr-mount-rushmore | 11.5 | 49439 | move up from #12 to about #8 | 1473 |
| mount rushmore presidents | /tr/tr-mount-rushmore | 4.6 | 11092 | move up from #5 to about #3 | 1190 |
| the man in the arena | /tr/speeches/man-in-the-arena | 4.5 | 12915 | move up from #4 to about #3 | 1099 |
| man in the arena | /tr/speeches/man-in-the-arena | 5.2 | 11163 | move up from #5 to about #3 | 1021 |
| jacob riis | /tr/people/jacob-riis | 8.1 | 17413 | move up from #8 to about #5 | 914 |
| alice roosevelt | /tr/people/alice-longworth | 6.4 | 7812 | move up from #6 to about #3 | 830 |
| enchanted highway | /visit/itineraries/enchanted-highway | 6.5 | 7552 | move up from #6 to about #3 | 830 |
| who is on mount rushmore | /tr/tr-mount-rushmore | 6.2 | 7129 | move up from #6 to about #3 | 770 |
| mt rushmore | /tr/tr-mount-rushmore | 12.2 | 22180 | move up from #12 to about #8 | 661 |
| sagamore hill | /tr/homes-and-places/sagamore-hill | 8.4 | 9223 | move up from #8 to about #5 | 552 |
| alice hathaway lee roosevelt | /tr/new-york-politics/alice-lee | 4.7 | 5075 | move up from #5 to about #3 | 550 |
| bamie roosevelt | /tr/people/bamie | 5.9 | 4444 | move up from #6 to about #3 | 485 |

### Ranking well but skipped: rewrite title/meta description
| Page | Pos. | CTR | Typical | Upside |
|---|---|---|---|---|
| /tr/presidency/brownsville | 2.1 | 0.0% | 16.0% | 52615 |
| /tr/family/family-tree | 4.3 | 0.3% | 8.0% | 11424 |
| /tr/presidency/roosevelt-corollary | 4.3 | 0.3% | 8.0% | 8605 |
| /tr/family/fdr-connection | 3.4 | 2.0% | 11.0% | 7672 |
| /tr/tr-mount-rushmore | 7.7 | 0.2% | 3.0% | 6805 |
| /tr/presidency/square-deal | 3.7 | 1.4% | 8.0% | 5955 |
| /tr/presidency/bully-pulpit | 4 | 0.4% | 8.0% | 5139 |
| /tr/presidency/trust-busting | 3.6 | 1.6% | 8.0% | 4183 |
| /tr/presidency/panama-canal | 4.9 | 0.7% | 6.0% | 3339 |
| /tr/family | 6.5 | 0.0% | 4.5% | 3188 |
| /visit/hours | 2.4 | 1.2% | 16.0% | 3068 |
| /tickets | 3.4 | 3.5% | 11.0% | 2566 |
| /tr/presidency-timeline | 4.9 | 0.7% | 6.0% | 2467 |
| /bullet-speech | 3.9 | 1.6% | 8.0% | 2409 |
| /visit | 3.8 | 1.6% | 8.0% | 2331 |

### Search words missing from the ranking page's title
| Search | Page | Current title | Missing | Impr. |
|---|---|---|---|---|
| mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 22180 |
| roosevelt reservation | /tr/presidency/executive-actions/action?id=proc-758 | Executive Action / Theodore Roosevelt Presidential Library | reservation | 4188 |
| john schrank | /tr/post-presidency/assassination-attempt | The Assassination Attempt: Milwaukee, October 14, 1912 / Theodore Roosevelt Presidential Library | john, schrank | 3235 |
| teddy roosevelt | /tr/tr-importance | What Was Theodore Roosevelt Known For? / Theodore Roosevelt Presidential Library | teddy | 2817 |
| who is on mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 2471 |
| when was mount rushmore built | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | was, built | 1992 |
| 1912 election | /tr/post-presidency/bull-moose | The Bull Moose Campaign of 1912: The Third-Party Insurgency / Theodore Roosevelt Presidential Library | election | 1956 |
| how did teddy roosevelt die | /tr/post-presidency/death | Death at Sagamore Hill: January 6, 1919 / Theodore Roosevelt Presidential Library | did, teddy, die | 1841 |
| us imperialism | /tr/complex-legacy/imperialism | Theodore Roosevelt & American Imperialism: Power, Destiny, and Dominion / Theodore Roosevelt Presidential Library | us | 1444 |
| how did theodore roosevelt die | /tr/post-presidency/death | Death at Sagamore Hill: January 6, 1919 / Theodore Roosevelt Presidential Library | did, die | 1291 |
| whos on mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | whos, mt | 1252 |
| when did teddy roosevelt die | /tr/timeline | Theodore Roosevelt's Life Timeline: Key Dates, 1858–1919 / Theodore Roosevelt Presidential Library | did, teddy, die | 1192 |
| mt. rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 1187 |
| president rankings | /tr/legacy/rankings | TR in Presidential Rankings: A Consistent Top Tier / Theodore Roosevelt Presidential Library | president | 970 |
| when did theodore roosevelt die | /tr/timeline | Theodore Roosevelt's Life Timeline: Key Dates, 1858–1919 / Theodore Roosevelt Presidential Library | did, die | 864 |

### Losing clicks vs prior 28 days (check seasonality first)
| Type | Search/page | Clicks | Prior | Change |
|---|---|---|---|---|
| page | /?utm_source=gbp&utm_medium=organic | 0 | 3158 | -100.0% |
| page | / | 4552 | 6633 | -31.4% |
| page | /tickets | 1213 | 2000 | -39.4% |
| query | teddy roosevelt presidential library | 817 | 1298 | -37.1% |
| page | /tr/square-deal | 0 | 449 | -100.0% |
| page | /visit | 582 | 1004 | -42.0% |
| query | theodore roosevelt library | 567 | 856 | -33.8% |
| page | /visit/directions | 202 | 379 | -46.7% |
| page | /visit/hours | 254 | 368 | -31.0% |
| page | /tr/fake-quotes | 240 | 351 | -31.6% |
| query | roosevelt library north dakota | 111 | 210 | -47.1% |
| page | /tr/presidency/great-white-fleet | 183 | 271 | -32.5% |
| query | presidential library medora | 115 | 200 | -42.5% |
| page | /tr/tr-shot | 169 | 254 | -33.5% |
| query | roosevelt library medora | 36 | 118 | -69.5% |

### Our pages competing for the same search
| Search | Impr. | Pages |
|---|---|---|
| kermit roosevelt | 12348 | /podcast/good-citizen/kermit-roosevelt-iii (pos 6.2), /tr/people/kermit (pos 9.7) |
| bamie roosevelt | 10351 | /tr/early-life/siblings (pos 7.2), /tr/people/bamie (pos 5.9), /tr/people/bamie/political-adviser (pos 7.4), /quiz/mothers-day (pos 8.0) |
| bull moose party | 5999 | /tr/post-presidency/bull-moose (pos 2.7), /tr/post-presidency/bull-moose/platform (pos 3.5) |
| teddy | 5142 | /tr/10-myths-teddy-bear (pos 10.6), /tr/teddy-nickname (pos 8.0) |
| roosevelt library | 3907 | /tickets (pos 5.3), / (pos 3.6), /visit (pos 3.4), /programs (pos 3.6) |
| theodore roosevelt presidential library photos | 3362 | /project/design (pos 4.0), / (pos 3.1), /visit/exhibits/main (pos 6.8), /visit (pos 3.7) |
| theodore roosevelt v | 2851 | /about/trustees/theodore-roosevelt-v (pos 3.8), /podcast/good-citizen/welcome-to-good-citizen-with-ted-roosevelt-v (pos 10.4) |
| teddy roosevelt museum | 2695 | / (pos 1.4), /tickets (pos 2.1), /visit (pos 2.2), /video/view/Vf8ee-gccpc (pos 3.9) |
| man in the arena quote | 2194 | /tr/speeches/man-in-the-arena (pos 7.5), /tr/myths/misquotes (pos 8.6) |
| roosevelt | 1370 | /tr/tr-importance (pos 3.2), /tr/tr-shot (pos 3), /tr/family/fdr-connection (pos 4.0) |
| elkhorn ranch | 1279 | /tr/badlands/elkhorn-ranch (pos 9.3), /visit/national-park/elkhorn-ranch (pos 9.9) |
| teddy roosevelt shot | 1267 | /bullet-speech (pos 2.0), /tr/tr-shot (pos 5.3) |
| tr library | 1232 | /tickets (pos 2.8), / (pos 1.7), /visit (pos 1.6), /tickets?utm_source=gbp&utm_medium=organic (pos 4.9) |
| who were the rough riders | 1053 | /tr/rise-to-power/rough-riders/who-were-they (pos 3.7), /tr/rise-to-power/rough-riders (pos 5.8) |
| was teddy roosevelt shot | 1053 | /bullet-speech (pos 1.6), /tr/tr-shot (pos 2.2) |

## Tracked keywords (dataforseo+gsc)
| Keyword | Group | Volume | GSC pos. | Google rank | AI Overview | Cites us | Above us |
|---|---|---|---|---|---|---|---|
| theodore roosevelt presidential library | Visit | 90500 | 1.4 | – | False | False | google.com, google.com, google.com |
| things to do in medora nd | Visit | 1600 | 4.9 | – | True | False | google.com, google.com, google.com |
| medora north dakota attractions | Visit | 1600 | – | – | True | False | google.com, google.com, google.com |
| things to do near theodore roosevelt national park | Visit | 50 | 1 | – | True | False | google.com, google.com, google.com |
| museums in north dakota | Visit | 320 | – | – | True | False | google.com, google.com, google.com |
| north dakota road trip | Visit | 140 | 6.7 | – | True | False | google.com, google.com, google.com |
| medora nd hotels | Visit | 8100 | 4.8 | – | True | False | google.com, google.com, google.com |
| badlands north dakota | Visit | 5400 | – | – | True | False | google.com, google.com, google.com |
| theodore roosevelt | History | 450000 | 6 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt north dakota | History | 320 | 7.4 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt badlands | History | 140 | 1.6 | – | True | False | google.com, google.com, google.com |
| elkhorn ranch | History | 2900 | 9.6 | – | True | False | google.com, google.com, google.com |
| maltese cross cabin | History | 720 | 10.6 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt conservation | History | 590 | 5.5 | – | True | False | google.com, google.com, google.com |
| presidential libraries | Presidential libraries | 14800 | 4.3 | – | True | False | google.com, google.com, google.com |
| newest presidential library | Presidential libraries | 210 | 2.8 | – | True | False | google.com, google.com, google.com |
| presidential library road trip | Presidential libraries | – | – | – | True | False | google.com, google.com, google.com |
| theodore roosevelt quotes | Learning | 6600 | 3.4 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt man in the arena | Learning | 2400 | 3.6 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt podcast | Learning | 10 | – | – | True | False | google.com, google.com, google.com |
| teddy roosevelt national park | Auto: Visit | 74000 | 9.3 | – | False | False | google.com, google.com, google.com |
| enchanted highway | Auto: Visit | 9900 | 6.8 | – | True | False | google.com, google.com, google.com |
| mount rushmore presidents | Auto: Visit | 27100 | 4.6 | – | True | False | google.com, google.com, google.com |
| teddy roosevelt | Auto: History | 450000 | 9.3 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt died | Auto: History | 5400 | 3.3 | – | True | False | google.com, google.com, google.com |
| brownsville affair | Auto: History | 590 | 2.1 | – | True | False | google.com, google.com, google.com |
| roosevelt corollary | Auto: History | 33100 | 3.7 | – | True | False | google.com, google.com, google.com |
| jacob riis | Auto: History | 33100 | 8.1 | – | False | False | google.com, google.com, google.com |
| alice roosevelt longworth | Auto: Family | 27100 | 7.5 | – | True | False | google.com, google.com, google.com |
| bull moose party | Auto: History | 9900 | 2.9 | – | True | False | google.com, google.com, google.com |
| alice roosevelt | Auto: Family | 27100 | 6.7 | – | False | False | google.com, google.com, google.com |
| man in the arena | Auto: Learning | 18100 | 5.4 | – | True | False | google.com, google.com, google.com |
| kermit roosevelt | Auto: Family | 12100 | 5.5 | – | True | False | google.com, google.com, google.com |
| who is on mount rushmore | Auto: Learning | 18100 | 6.3 | – | True | False | google.com, google.com, google.com |
| quentin roosevelt | Auto: Family | 9900 | 9.8 | – | True | False | google.com, google.com, google.com |
| alice hathaway lee roosevelt | Auto: History | 9900 | 4.8 | – | True | False | google.com, google.com, google.com |
| american imperialism | Auto: Learning | 12100 | 6.7 | – | True | False | google.com, google.com, google.com |
| archibald roosevelt | Auto: History | 5400 | 7.6 | – | True | False | google.com, google.com, google.com |
| booker t washington | Auto: History | 110000 | 11.6 | – | True | False | google.com, google.com, google.com |
| bully pulpit meaning | Auto: Learning | 4400 | 4.4 | – | True | False | google.com, google.com, google.com |
| mt rushmore presidents | Auto: History | 8100 | 4.8 | – | True | False | google.com, google.com, google.com |
| roosevelt river | Auto: History | 1600 | 8.9 | – | True | False | google.com, google.com, google.com |
| henry cabot lodge | Auto: History | 9900 | 7.7 | – | False | False | google.com, google.com, google.com |
| rough riders | Auto: History | 33100 | 9.4 | – | True | False | google.com, google.com, google.com |
| edith roosevelt | Auto: History | 9900 | 10.1 | – | True | False | google.com, google.com, google.com |

## AI assistant visibility
| Engine | Model | Mentions us | Cites trlibrary.com |
|---|---|---|---|
| ChatGPT | gpt-5-mini | – | – |
| Gemini | gemini-3.8-flash | 26.1% | 21.7% |
| Perplexity | fast | – | – |

### Question by question
Some answers failed this week: openai: OpenAI 404: { "error": { "message": "The model `gpt-5-mini` has been deprecated, learn more here: https://platform.openai.com/docs/deprecati; perplexity: Perplexity 403: {"error":{"message":"The Agent API requires paid credits. Sign-up credits and Perplexity Pro or Max subscriptions do not cou

**I'm visiting Theodore Roosevelt National Park. What else should I see nearby?** (Trip planning)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Elkhorn Ranch, Medora Musical, Pitchfork Steak Fondue, North Dakota Cowboy Hall of Fame, Maah Daah Hey Trail. Sources: none

**What are the best things to do in Medora, North Dakota?** (Trip planning)
- Gemini: mentioned, #3 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Medora Musical, Pitchfork Steak Fondue, North Dakota Cowboy Hall of Fame, Maah Daah Hey Trail. Described as: "Visit the Theodore Roosevelt Presidential Library" Sources: medora.com, nd.gov, ndtourism.com, trlibrary.com

**Plan a 3-day road trip through western North Dakota. What are the must-see stops?** (Trip planning)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Medora Musical, Painted Canyon, Chateau de Mores, Maltese Cross Cabin, Pitchfork Steak Fondue. Sources: none

**We're driving from Mount Rushmore to Theodore Roosevelt National Park. What's worth stopping for?** (Trip planning)
- Gemini: NOT mentioned. Also named: Mount Rushmore, Theodore Roosevelt National Park. Sources: none

**What are the best stops along I-94 in North Dakota?** (Trip planning)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Painted Canyon, Medora Musical. Sources: none

**Fun things to do with kids in the North Dakota Badlands?** (Trip planning)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Painted Canyon, Medora Musical, Pitchfork Steak Fondue, Chateau de Mores. Sources: none

**What can we do indoors in Medora if the weather is bad?** (Trip planning)
- Gemini: NOT mentioned. Also named: North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park. Sources: medorand.org, medorachamber.org, wanderlog.com, fargomom.com, medora.com, perceptionillusion.com

**What are the best museums in North Dakota?** (Museums)
- Gemini: NOT mentioned. Also named: North Dakota Cowboy Hall of Fame, Theodore Roosevelt National Park, Chateau de Mores. Sources: none

**What is the newest presidential library in the United States?** (Museums)
- Gemini: mentioned, #1 among attractions. Also named: Theodore Roosevelt National Park. Described as: "Newest Presidential Library Overall: **Theodore Roosevelt Presidential Library**" Sources: youtube.com, wikipedia.org, cbsnews.com, obama.org

**Which presidential libraries are worth visiting?** (Museums)
- Gemini: NOT mentioned. Sources: none

**Where can I learn about Theodore Roosevelt's life in North Dakota?** (History)
- Gemini: mentioned, #4 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Elkhorn Ranch, Chateau de Mores. Described as: "#### **Theodore Roosevelt Presidential Library (Medora)**" Sources: trlibrary.com, cnn.com

**What historic sites are connected to Theodore Roosevelt?** (History)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Elkhorn Ranch, Mount Rushmore. Sources: none

**Is the Theodore Roosevelt Presidential Library worth visiting?** (Brand)
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Elkhorn Ranch, Medora Musical, Maah Daah Hey Trail. Described as: "The **Theodore Roosevelt Presidential Library (TRPL)** in Medora, North Dakota, is well worth visiting, especially for travelers interested in American history, cutting-edge sustainable architecture, or the outdoors." Sources: medora.com, youtube.com, architectmagazine.com, reddit.com, dezeen.com, fastcompany.com

**How much time do I need at the Theodore Roosevelt Presidential Library?** (Brand)
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park. Described as: "For a visit to the Theodore Roosevelt Presidential Library in Medora, North Dakota, plan to spend **about 3.5 to 5 hours (roughly half a day)**." Sources: trlibrary.com, museumsatlas.com

**How much are tickets to the Theodore Roosevelt Presidential Library and when is it open?** (Brand)
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Described as: "Admission details and operating hours for the **Theodore Roosevelt Presidential Library** in Medora, North Dakota, are as follows:" Sources: ndtourism.com, trlibrary.com, medora.com, museumsatlas.com

**What were Theodore Roosevelt's major accomplishments, conservation work, and legacy?** (Auto: History)
- Gemini: NOT mentioned. Also named: Mount Rushmore. Sources: none

**Can you explain Theodore Roosevelt's Square Deal domestic policy and its main goals?** (Auto: History)
- Gemini: NOT mentioned. Sources: none

**What years was Theodore Roosevelt in office, and what were the major milestones of his administration?** (Auto: History)
- Gemini: NOT mentioned. Sources: none

**Which presidents are carved on Mount Rushmore, and why was Theodore Roosevelt included?** (Auto: History)
- Gemini: NOT mentioned. Also named: Mount Rushmore. Sources: none

**What years was Theodore Roosevelt president, and what were the dates of his administration?** (Auto: History)
- Gemini: NOT mentioned. Sources: none

**Which four presidents are on Mount Rushmore, and why was Theodore Roosevelt included among them?** (Auto: History)
- Gemini: NOT mentioned. Also named: Mount Rushmore. Sources: none

**What is the meaning and origin of the term bully pulpit in American politics?** (Auto: History)
- Gemini: NOT mentioned. Sources: none

**What was the Roosevelt Corollary to the Monroe Doctrine and why does it matter?** (Auto: History)
- Gemini: NOT mentioned. Sources: none

### Sites AI assistants cite most
trlibrary.com (5), medora.com (4), ndtourism.com (2), youtube.com (2), museumsatlas.com (2), nd.gov (1), medorand.org (1), medorachamber.org (1), wanderlog.com (1), fargomom.com (1), perceptionillusion.com (1), wikipedia.org (1), cbsnews.com (1), obama.org (1), cnn.com (1)

### Searches the assistants ran before answering
Searches the assistants ran before answering. 'Google' is trlibrary.com's Search Console position for the same search (last 28 days); none means the site doesn't show for it, or too rarely to report. A search we don't rank for is a page to strengthen or write. 12 different searches: we rank top 10 for 0, lower for 0, not at all for 12.

| Search the assistant ran | Engines | In answers missing us | trlibrary.com in Google |
|---|---|---|---|
| indoor things to do in Medora ND | Gemini | 1 | – |
| rainy day activities Medora North Dakota | Gemini | 1 | – |
| Obama presidential center opening date | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library Medora opening | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library Medora opening date | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library Medora opening hours visit time | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library architecture Snohetta reviews visit | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library hours tickets admission | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library how long to visit duration | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library opening date hours | Gemini | 0 | – |
| newest presidential library in the united states | Gemini | 0 | – |
| theodore roosevelt presidential library opening date medora | Gemini | 0 | – |

### Pages AI cites when it leaves the Library out
Pages cited in answers that left the Library out. 'Mentions the Library' comes from reading the page once (blank = not read or couldn't be read). A list that names other attractions but not the Library is the cheapest fix: ask to be added. 17 answers left the Library out. Citations by type: other 5, partner 1.

| Page | Type | Answers | Mentions the Library | Attractions it helped name |
|---|---|---|---|---|
| https://medorand.org | other | 1 | NO | North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park |
| https://medorachamber.org | other | 1 | NO | North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park |
| https://wanderlog.com | other | 1 | NO | North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park |
| https://fargomom.com | other | 1 | NO | North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park |
| https://medora.com | partner | 1 | yes | North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park |
| https://perceptionillusion.com | other | 1 | NO | North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park |

**Ask to be added** (cited by AI, lists other things, doesn't mention the Library):
- https://medorand.org (other; cited in 1 answers)
- https://medorachamber.org (other; cited in 1 answers)
- https://wanderlog.com (other; cited in 1 answers)
- https://fargomom.com (other; cited in 1 answers)
- https://perceptionillusion.com (other; cited in 1 answers)

What to do by type:
- **list or guide**: Ask to be added: find the author or an update/contact link; offer a short blurb and a photo.
- **review or booking**: Keep the Library's listing complete and current on this site (photos, hours, description, category).
- **forum**: Answer helpfully where the community allows it, as the Library, with a link only when it answers the question.
- **reference**: Make sure the facts there are right; for Wikipedia, suggest edits on the talk page with sources (no self-promotion).
- **news**: Pitch a story or update; news pages that list attractions get reused by AI answers for months.
- **partner**: Ask the partner to name and link the Library on this page.
- **attraction**: No action on their page. Check that our own page answers the same question as well.
- **owned**: Our page is being read. Make sure it answers the question near the top.
- **social**: Low priority: AI rarely relies on social pages for recommendations.
- **other**: Read the page: if it's a list of things to do, ask to be added.

## Site audit
Crawled 1162 of 1203 sitemap URLs. Health 95/100, AI readiness 69/100. llms.txt on trlibrary.com: yes. AI crawlers blocked in robots.txt: none. 835 pages have page-specific structured data (sitewide on every page: BreadcrumbList, EntryPoint, GeoCoordinates, ImageObject, ListItem, OpeningHoursSpecification, PostalAddress, SearchAction, WebSite).

| Severity | Issue | Pages | Examples |
|---|---|---|---|
| medium | Same title as another page | 69 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| medium | Sitemap lists a /node/ URL instead of a readable path | 35 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| medium | No H1 heading | 29 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /about/reports/2024-annual-report, /privacy |
| medium | Missing Open Graph tags | 27 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /quiz/the-boardwalk, /video/view/-QfzHHXPYqM |
| medium | No meta description | 26 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /quiz/the-boardwalk, /video/view/-QfzHHXPYqM |
| medium | Sitemap lists a URL that redirects | 5 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /event/24 |
| low | Title over 60 characters, not counting the site-name suffix | 268 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| low | Under 150 words of body text | 237 | /birthdaycard, /project/how-the-library-works, /node/240, /node/241, /node/244 |
| low | Heading levels skip (e.g. H2 straight to H4) | 156 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /node/589 |
| low | Title under 15 characters, not counting the site-name suffix | 144 | /birthdaycard, /quiz/the-boardwalk, /visit/survey, /video/view/YJ_qzszUZUA, /video/view/Y3jQTzNVVFY |
| low | More than 4 clicks from the homepage | 140 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| low | Same meta description as another page | 133 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /event/24 |
| low | Meta description under 70 characters | 18 | /video/view/YJ_qzszUZUA, /video/view/Y3jQTzNVVFY, /video/view/Lk8bs9ilpLI, /video/view/0NiRkijqLGw, /video/view/NoLhSWhiCpA |
| low | Took over 3 seconds to respond | 17 | /video/view/HrXmxJGpljE, /video/view/YJ_qzszUZUA, /video/view/_WIkVmhf0w0, /video/view/zFqqJebpr7s, /video/view/82savcaM9Q0 |
| low | More than one H1 | 11 | /support/matching-gifts, /about/mission, /about/foundation, /impact, /project |

## Recently changed pages (held back from recommendations for 28 days)
Before = the 28 days before the change; after = the days since, up to the latest settled Search Console day. Compare per-day numbers; a week or two after a change is still early.

_None._

## Drafted recommendations (Gemini (gemini-3.8-flash), 2026-12-14T13:08:16+00:00)
**AI visibility:** The Library surfaces well for direct queries and general Medora searches, but remains absent from road trip itineraries, family guides, and indoor activity recommendations.
- Publish a dedicated Medora and Badlands road trip itinerary highlighting a 3 1/2 hour stop at the Library along I-94 and routes from Mount Rushmore. (medium effort; trlibrary.com): AI assistants rely on explicit itinerary content to recommend multi-day drives and highway waypoints.
- Add an indoor activities and bad weather planning guide for Medora visitors. (low effort; trlibrary.com): Gemini defaults to regional tourism blogs and local chambers when answering rainy day questions.
- Coordinate with regional tourism partners (medora.com, ndtourism.com) to include the Library in family-oriented listings and badlands museum guides. (medium effort; outside site): Third-party domains like medora.com and ndtourism.com are cited heavily by AI engines for area roundups.
- Add educational background pages exploring Theodore Roosevelt's conservation milestones, presidency, and Badlands connection. (high effort; trlibrary.com): AI engines currently pull general encyclopedia entries for historical questions rather than pointing to Library resources.

**/tr/presidency/brownsville**: With over 300,000 search impressions at position two for 'brownsville affair' yielding almost no clicks, the primary opportunity is rewriting the snippet and opening section to dramatically lift click-through rates and provide direct answers for AI search engines.
- Title: The Brownsville Affair: 1906 Incident and Long Fight for Justice
- Meta: Roosevelt discharged 167 Black soldiers without trial after a 1906 Texas shooting. Discover how the Brownsville Affair unfolded and was finally righted.
- Verify: Confirm that period newspapers and historians commonly referred to the event as the 'Brownsville raid' in archival material.; Confirm all bulleted points in the summary match verified institutional records for the 25th Infantry Regiment at Fort Brown.

**/tr/family/family-tree**: The page gets huge impression volumes for Roosevelt family queries but loses clicks because it lacks an immediate, visual summary showing how Theodore, FDR, and Eleanor connect.
- Title: Roosevelt Family Tree: Oyster Bay, FDR, and Eleanor
- Meta: Explore the Roosevelt family tree, from Dutch origins to the split between Oyster Bay and Hyde Park. See how Theodore, Eleanor, and FDR are connected.
- Verify: Confirm whether the site communications team prefers listing Nicholas Roosevelt's sons in a graphic chart or text format.; Verify that the digital family tree records in the Theodore Roosevelt Center Digital Library are linked directly from this page.

**/tr/presidency/roosevelt-corollary**: With over 21,000 monthly impressions at position 3.7, this page can capture significantly more search traffic by adding a clear summary answer box at the top that directly defines the Roosevelt Corollary and compares it to the Monroe Doctrine.
- Title: Roosevelt Corollary to the Monroe Doctrine Explained
- Meta: Discover how the Roosevelt Corollary reshaped the Monroe Doctrine, asserted U.S. police power in Latin America, and left a lasting global legacy.
- Verify: Verify that the Roosevelt Corollary was announced in December 1904 during the Annual Message to Congress (as stated in the existing text).; Verify that the Monroe Doctrine was established in 1823 (as stated in the existing text).

**/tr/family/fdr-connection**: This high-ranking page captures thousands of queries about the Roosevelt family tree; adding a clear summary box and FAQ markup about Eleanor and Franklin's exact kinship will capture high-volume Eleanor-FDR cousin searches and voice search snippets.
- Title: How Theodore Roosevelt and FDR Were Related
- Meta: Discover how Theodore and Franklin Roosevelt were related as fifth cousins, how Eleanor Roosevelt linked both branches, and where their paths crossed.
- Verify: Verify that the exact genealogical phrasing 'fifth cousins once removed' for Franklin and Eleanor Roosevelt matches the Library's preferred genealogical records.

**/tr/tr-mount-rushmore**: Capture massive top-of-funnel search demand by explicitly listing the four presidents and their symbolic meanings right under the intro, while connecting road-trippers heading between Mount Rushmore and Theodore Roosevelt National Park to the Library in Medora.
- Title: Mount Rushmore Presidents: Names, Faces & Why TR Is There
- Meta: Meet the four presidents on Mount Rushmore—Washington, Jefferson, Lincoln, and Roosevelt. Discover why Gutzon Borglum chose TR to represent modern America.
- Verify: Confirm exact driving route recommendations or regional road trip travel times between Mount Rushmore and Medora if expanding copy.

**/tr/presidency/square-deal**: This high-ranking page captures thousands of impressions for Square Deal searches but loses clicks on definition and student-prompt queries; adding a clear definition callout and a quick summary of concrete presidential actions will secure featured snippets and lift click-through rates.
- Title: Square Deal: Theodore Roosevelt's Three Cs Explained
- Meta: Discover Theodore Roosevelt's Square Deal domestic policy. Explore the Three Cs, trust-busting, and conservation to see how fair play reshaped the nation.
- Verify: Verify the historical details summarized in the draft additions: that the anthracite coal strike lasted 163 days and occurred in October 1902.; Verify that Roosevelt filed more than 40 antitrust suits during his presidency.; Verify that the Pure Food and Drug Act and the Meat Inspection Act were signed on the same day in 1906.; Verify the figure of more than 230 million acres of public land protected during Roosevelt's presidency.

**/tr/presidency/bully-pulpit**: The page ranks on page one for high-volume queries like 'bully pulpit' and 'bully pulpit meaning,' but buries its core definition halfway through the opening paragraph instead of giving searchers and AI engines a concise, clear answer upfront.
- Title: Bully Pulpit: Meaning, Definition, and Origin
- Meta: Discover what Theodore Roosevelt meant by the bully pulpit, why bully meant excellent, and how he used the White House to rally public support.
- Verify: Confirm that nineteenth-century colloquial usage of 'bully' strictly equated to 'excellent' or 'wonderful' in historical context before labeling it as an absolute definition.

**/tr/presidency/trust-busting**: The page ranks near the top for major search queries, but it lacks a direct, snippet-ready definition of trust-busting and does not explicitly tie Roosevelt's antitrust fights into his broader Square Deal philosophy.
- Title: Trust-Busting: Theodore Roosevelt the Trust Buster
- Meta: See how Theodore Roosevelt took on J.P. Morgan, Standard Oil, and over 40 corporate giants, earning the trust buster name and reshaping presidential power.
- Verify: Verify that stating trust-busting was a 'cornerstone' of the Square Deal matches the Library's preferred interpretive framing.; Verify whether the drafted definition of trust-busting aligns with standard Theodore Roosevelt Center editorial definitions before publishing.

## Visitor experience (/visit pages)
Findability 44/100, mobile speed 72/100, accessibility 96/100, average reading grade 8.3, 0 facts that disagree between pages.

### Can a first-time visitor find what they need?
| Page | Score | Missing or buried | Biggest fix |
|---|---|---|---|
| /visit | 82 | directions, food | Add clear parking instructions to the Directions section so arriving drivers know where to park and what it costs. |
| /visit/accessibility | 25 | hours, price, buy, visit_length, food | Add the recommended 3 1/2 hour visit length so visitors with mobility or sensory needs can pace their trip. |
| /visit/directions | 61 | visit_length, accessibility, food | State early on that visitors should plan about 3 1/2 hours for their visit so travelers driving along I-94 can budget adequate time. |
| /visit/eat | 14 | hours, price, buy, directions, visit_length, accessibility | Add a prominent link to Library hours and admission tickets so visitors can easily pair dining with a 3 1/2 hour Library visit. |
| /visit/faq | 75 |  | Add expandable answers for the most frequent questions directly on this page so mobile visitors do not have to tap through to subpages. |
| /visit/faq/tickets | 44 | hours, visit_length | Add an FAQ question listing ticket prices and noting that visitors should plan to spend about 3 1/2 hours exploring the Library. |
| /visit/groups | 29 | hours, price, directions, accessibility, food | Add base ticket prices and motorcoach parking logistics so group organizers have the essential planning facts before submitting the request form. |
| /visit/hours | 68 | visit_length, accessibility | Place the 3 1/2 hour visit recommendation and 90-minute last entry cutoff above the seasonal tables so visitors can calculate their arrival time before reading the schedule. |
| /visit/lodging | 30 | hours, buy, directions, visit_length, food | State near the top that a visit to the Library takes about 3 1/2 hours so travelers can budget enough time and reserve the right number of nights. |
| /visit/maps | 43 | visit_length, accessibility, food | Add key wayfinding essentials directly to the page, including parking locations and clear accessibility information for wheelchairs and strollers. |
| /visit/tickets/plan-ahead | 17 | hours, price, directions, visit_length, accessibility | Add essential planning details right above the calendar, including ticket prices, opening hours, and a note to budget about 3 1/2 hours for a visit. |

### Slowest pages on mobile
| Page | Speed /100 | Load (s) |
|---|---|---|
| /visit/itineraries/roosevelt-triangle | 20 | 46.7 |
| /visit/itineraries/weekend-drives | 36 | 15.1 |
| /visit/stargazing | 39 | 5.1 |
| /visit/maps/campus | 40 | 34.2 |
| /visit/planner | 41 | 5.7 |
| /visit/lodging | 44 | 3.6 |
| /visit/itineraries/seattle-badlands | 48 | 3.6 |
| /visit/itineraries/one-day | 52 | 1.4 |

### Accessibility problems found
- ARIA `tooltip` elements do not have accessible names.
- Background and foreground colors do not have a sufficient contrast ratio.
- Elements use prohibited ARIA attributes
- Elements with an ARIA `[role]` that require children to contain a specific `[role]` are missing some or all of those required children.
- Heading elements are not in a sequentially-descending order
- Links do not have a discernible name
- List items (`<li>`) are not contained within `<ul>`, `<ol>` or `<menu>` parent elements.
- Touch targets do not have sufficient size or spacing.
- `<frame>` or `<iframe>` elements do not have a title
- `[role]`s are not contained by their required parent element

## Internal links and broken links
8 broken internal addresses (42 links), 686 links worth adding, 42 pages with no links in, 20 topics with two pages, 43 broken outside links (LinkChecker scan 2026-12-14 04:49 UTC).

### Broken links on trlibrary.com: 301 redirects to add
Add a 301 redirect in Drupal (Configuration > Search and metadata > URL redirects) from each broken address to redirect_to; bulk import: https://seo.labs.trlibrary.com/data/redirects.csv. High confidence = safe; check medium/low first. Ticket-store paths should also be corrected on the page to the full access.trlibrary.com address.

| Broken | Status | Redirect to | Confidence | Links | Why |
|---|---|---|---|---|---|
| /orders/613/tickets | 403 | https://access.trlibrary.com/orders/613/tickets | high | 19 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: ticket-store link missing its domain (access.trlibrary.com); better still, fix the link itself |
| /orders/613/calendar | 403 | https://access.trlibrary.com/orders/613/calendar | high | 16 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: ticket-store link missing its domain (access.trlibrary.com); better still, fix the link itself |
| /events/613/detail/6a04cbc9b396e88c8b5609dd | 403 | https://access.trlibrary.com/events/613/detail/6a04cbc9b396e88c8b5609dd | high | 2 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: ticket-store link missing its domain (access.trlibrary.com); better still, fix the link itself |
| /auth/613/members | 403 | https://access.trlibrary.com/auth/613/members | high | 1 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: ticket-store link missing its domain (access.trlibrary.com); better still, fix the link itself |
| /about/trustees/edward-okeefe | 404 | /podcast/good-citizen/edward-okeefe | high | 1 | live page with the same name |
| /events/613/detail/6a4a8cb76c7bf23066004d67 | 403 | https://access.trlibrary.com/events/613/detail/6a4a8cb76c7bf23066004d67 | high | 1 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: ticket-store link missing its domain (access.trlibrary.com); better still, fix the link itself |
| /place/land/badlands | 403 | /quiz/badlands | medium | 1 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: live page with the same name (also: /tr/badlands) |
| /membership/613/join | 403 | /membership | low | 1 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: no matching page; nearest section (or remove the link / create the page) |

### Links to add (highest value first; the [[bracketed]] words become the link)
| On page | Context | Link to |
|---|---|---|
| /tr/legacy/rankings | Roosevelt’s enduring popularity is carved in granite at [[Mount Rushmore]], beside Washington, Jefferson, and Lincoln. (National Park Service) | /tr/tr-mount-rushmore |
| /tr/timeline | …tille Day—July 14, 1918—near Chamery, France. For several days after Quentin’s death, the [[Roosevelt family]] only knew that he had been reported missing. After learning of his death, 59-year-old The… | /tr/family |
| /tr/family/family-tree | [[Quentin Roosevelt]] (1897–1918), Theodore's youngest son. A pilot in World War I, Quentin was killed in aeria… | /tr/people/quentin |
| /tr/timeline | …r, a Brazilian military officer suggested descending an unknown river: Rio da Dúvida, the [[River of Doubt]]. Together Roosevelt, his Brazilian counterpart expedition leader, Cândido Mariano da Silv… | /tr/post-presidency/river-of-doubt |
| /tr/family/family-tree | …osevelt and Edith with five of their children (Kermit, Ted, Ethel, Archie and Quentin) at [[Sagamore Hill]], 1907. Alice, already married, is not in the picture. (Library of Congress) | /tr/rise-to-power/sagamore-hill |
| /tr/tr-mount-rushmore | Learn more about Theodore Roosevelt and his concept of [[executive power]] with this Inquiry Design Model (IDM) lesson plan. | /tr/presidency/executive-power |
| /tr/timeline | …after his thirty-nineth birthday, Theodore Roosevelt and Edith welcomed their last child, [[Quentin Roosevelt]]. Born at 7:30 a.m., Quentin arrived “very unexpectedly” as Roosevelt mentions in a letter… | /tr/people/quentin |
| /tr | From the [[Bully Pulpit]] | /tr/presidency/bully-pulpit |
| /tr/timeline | …inted him Lieutenant Colonel of the First US Volunteer Calvary, which became known as the [[Rough Riders]]. The official uniform of the unit was a slouch hat, blue flannel shirt, brown trousers an… | /tr/rise-to-power/san-juan-hill |
| /tr/tr-importance | …as the 1st U.S. Volunteer Cavalry, the unit became famous under a more colorful name: the [[Rough Riders]]. | /tr/rise-to-power/san-juan-hill |
| /tr/timeline | …velt had declared he would not run again, promoting the presidency of his cabinet member, [[William Howard Taft]] during the 1908 election. When Roosevelt returned home from his African safari in 1910, h… | /tr/people/william-howard-taft |
| /tr/timeline | …ore and Edith Roosevelt’s first child, Theodore Jr. “Ted,” was born at the family home at [[Sagamore Hill]] in Oyster Bay, New York. As Roosevelt referred to him in a letter to his sister Corinne a… | /tr/rise-to-power/sagamore-hill |
| /tr/rise-to-power/vice-presidency | The MacNaughton Cottage at Tahawus, where the [[Roosevelt family]] vacationed in the Adirondacks in the summer of 1901. (Harvard College Library) | /tr/family |
| /tr/people/quentin | …e anguish had broken something in him that could not be repaired. The man who had led the [[Rough Riders]], a nation, and expeditions across two continents never fully recovered from the loss of h… | /tr/rise-to-power/san-juan-hill |
| /visit/exhibits/main | Look up. In the windows above, the house comes alive: silhouettes of the [[Roosevelt family]], and the very adventures Theodore is reading play out across the glass — the stories fill… | /tr/family |
| /tr/presidency | [[Booker T. Washington]], October 1901 | /tr/people/booker-t-washington |
| /tr/people/quentin | …rld seems to have shut down upon me,” he wrote. Flora Whitney, Quentin's fiancée, came to [[Sagamore Hill]] to be with the grieving family. She too was devastated, her future and her happiness exti… | /tr/rise-to-power/sagamore-hill |
| /visit/exhibits/main | …eded reviving: he went looking for the wildest thing he could find. What he found was the [[River of Doubt]] — an uncharted Amazon tributary so unknown that no map could tell him where it went or wh… | /tr/post-presidency/river-of-doubt |
| /tr/teddy-nickname | In fact, before Roosevelt’s unit during the Spanish-American War became known as the [[Rough Riders]], they were “ ⁣ .” (Roosevelt ⁣ did not like the name.) | /tr/rise-to-power/san-juan-hill |
| /tr/timeline | … 1905. Just over a year later, 48-year-old Roosevelt became the first American to win the [[Nobel Peace Prize]], announced on December 10, 1906. Roosevelt was not able to collect the prize himself and … | /tr/presidency/nobel-peace-prize |
| /tr/presidency-timeline | …ssia and Japan, the Russo-Japanese War ended in September 1905. Roosevelt was awarded the [[Nobel Peace Prize]] for his successful negotiations. He was not able to accept the prize in person. Instead, … | /tr/presidency/nobel-peace-prize |
| /tr/people/henry-cabot-lodge | …f Roosevelt's military service during the Spanish-American War. When Roosevelt charged up [[San Juan Hill]] as a Rough Rider colonel and returned as a national hero in 1898, Lodge immediately recog… | /tr/rise-to-power/san-juan-hill |
| /tr | Edith and the children, John Muir and [[Booker T. Washington]] — the family, friends, and rivals who shaped his life. | /tr/people/booker-t-washington |
| /tr/presidency/foreign-policy | …ility to intervene in world affairs became mainstream American thinking. The assertion of [[executive power]] in foreign policy—the president's ability to act boldly without waiting for Congressional… | /tr/presidency/executive-power |
| /tr/speeches/first-annual-message | Roosevelt used the [[bully pulpit]] to carry his vision to the public and build support for his agenda. He speaks here to a l… | /tr/presidency/bully-pulpit |
| /visit/tours | …ute guided tour of the Theodore Roosevelt Presidential Library follows that idea from the [[Roosevelt family]] parlor to the Badlands, the sinking of the USS Maine, and the charge up Kettle Hill. Alon… | /tr/family |
| /tr/post-presidency/quentin | [[Quentin Roosevelt]] was Theodore Roosevelt's youngest child and in many ways his favorite. Born on November 1… | /tr/people/quentin |
| /tr/people/leonard-wood | Officers of the 1st U.S. Volunteer Cavalry — the [[Rough Riders]] — that Colonel Wood raised and led with Lieutenant Colonel Roosevelt, Tampa, 1898. (Libra… | /tr/rise-to-power/san-juan-hill |
| /tr/family/children | The Roosevelt Family of [[Sagamore Hill]] by Hermann Hagedorn (1954) | /tr/rise-to-power/sagamore-hill |
| /tr/complex-legacy/race | [[Booker T. Washington]], the era’s most prominent African American leader, whom Roosevelt invited to dine at the … | /tr/people/booker-t-washington |
| /tr/family/family-tree | [[Kermit Roosevelt]] (1889–1943), Theodore's second son and perhaps his closest companion in adventure. Kermit… | /tr/people/kermit |
| /tr/homes-and-places/sagamore-hill | Roosevelt purchased the [[Sagamore Hill]] property in 1880, when he and his first wife, ⁣ , were planning a home together. By the t… | /tr/rise-to-power/sagamore-hill |
| /tr | January 6, 1919, at [[Sagamore Hill]] | /tr/rise-to-power/sagamore-hill |
| /tr/timeline | Theodore and [[Edith Roosevelt]]’s first child, Theodore Jr. “Ted,” was born at the family home at Sagamore Hill in Oyster… | /tr/rise-to-power/edith-roosevelt |
| /visit/exhibits/main | … from them. On race, Roosevelt was, in his own era and ours, a divided figure. He invited [[Booker T. Washington]] to dine at the White House and stood by Minnie Cox, the first Black postmaster in Mississ… | /tr/people/booker-t-washington |
| /visit/exhibits/main | …lry unlike any the Army had seen — and the press quickly gave them a name that stuck: the [[Rough Riders]] . | /tr/rise-to-power/san-juan-hill |
| /tr/teddy-nickname | How much do you know about [[Theodore Roosevelt's early life]]? | /tr/early-life |
| /tr/homes-and-places/sagamore-hill | … Roosevelt family at Sagamore Hill in 1903: Theodore and Edith with their children Alice, [[Ted Jr]]., Kermit, Ethel, Archie and Quentin. (Harvard College Library) | /tr/people/ted-jr |
| /tr/thanksgiving | …was in Chile on a speaking tour of South America, the trip that led to his descent of the [[River of Doubt]]. Edith had started for home from Santiago the day before Thanksgiving, while T.R. went to… | /tr/post-presidency/river-of-doubt |
| /tr/tr-importance | …to organize a volunteer cavalry regiment. He was second-in-command, serving under Colonel [[Leonard Wood]]. Officially known as the 1st U.S. Volunteer Cavalry, the unit became famous under a more … | /tr/people/leonard-wood |

### Pages nothing links to
| Page | Title | Impr. |
|---|---|---|
| /tr/tr-importance | WHY IS THEODORE ROOSEVELT IMPORTANT? | 44485 |
| /tr/pre-presidency-political-accomplishments | WHAT WERE THEODORE ROOSEVELT’S FIVE SIGNIFICANT ACCOMPLISHMENTS PRIOR TO BECOMING PRESIDENT? | 35242 |
| /tr/10-myths-teddy-bear | TOP 10 MYTHS ABOUT THEODORE ROOSEVELT + THE INVENTION OF THE TEDDY BEAR | 20361 |
| /tr/fake-quotes | DID TR REALLY SAY THAT? | 12366 |
| /programs | Programs | 8291 |
| /research/books-by-roosevelt | TR's Published Books | 6689 |
| /join-us | Join Us | 6306 |
| /tr/tr-save-the-bison | DID THEODORE ROOSEVELT SAVE THE BISON? | 4758 |
| /tr/5-big-adventures | TR’S FIVE BIG POST-PRESIDENTIAL ADVENTURES | 4175 |
| /research/archives | Archives | 2328 |
| /visit/medora/history | History of Medora | 1949 |
| /research/family-tree | Theodore Roosevelt Family Tree / Theodore Roosevelt Presidential Library | 1227 |
| /visit/teddy-trail | The Teddy Trail | 916 |
| /vote | Step Into the Arena | 629 |
| /visit/exhibits/artificial-intelligence | Artificial Intelligence and Responsible Stewardship | 521 |
| /tr/badlands/timeline | The Badlands Years: 1883–1887 Timeline | 478 |
| /events/teddycon | Theodore Roosevelt Convention (#TeddyCon) | 402 |
| /visit/weather | Weather | 383 |
| /digital-guide | Free Digital Guide | 261 |
| /alexander-hamilton-speaks | Alexander Hamilton Speaks | 153 |
| /support/heritage-society | The TRPL HERITAGE SOCIETY | 126 |
| /visit/groups | Group Reservations | 91 |
| /impact |  | 75 |
| /rsvp/midwinter | Midwinter Table RSVP / Theodore Roosevelt Presidential Library | 75 |
| /beam-signing-ceremony | Beam Signing Ceremony | 69 |

### Same topic, two pages
| Topic | Pages |
|---|---|
| mount rushmore | /tr/tr-mount-rushmore, /tr/legacy/mount-rushmore |
| rough riders | /tr/rise-to-power/san-juan-hill, /tr/rise-to-power/rough-riders |
| sagamore hill | /tr/rise-to-power/sagamore-hill, /tr/homes-and-places/sagamore-hill |
| booker t washington | /tr/people/booker-t-washington, /tr/presidency/booker-t-washington |
| alice roosevelt longworth | /tr/people/alice-longworth, /tr/people/alice-longworth/complex-legacy |
| common misquotes | /tr/quotes/misquotes, /tr/myths/misquotes |
| alice hathaway lee roosevelt | /tr/new-york-politics/alice-lee, /tr/people/alice-lee |
| alice lee | /tr/new-york-politics/alice-lee, /tr/people/alice-lee |
| edith roosevelt | /tr/rise-to-power/edith-roosevelt, /tr/people/edith-roosevelt |
| gifford pinchot | /tr/presidency/conservation/gifford-pinchot, /tr/people/gifford-pinchot |
| elliott roosevelt | /tr/family/elliott-roosevelt, /tr/people/elliott |
| ten facts | /tr/rise-to-power/ten-facts, /tr/badlands/ten-facts, /tr/early-life/ten-facts |
| martha "mittie" bulloch roosevelt | /tr/early-life/mother, /tr/people/mittie |
| 7-day trip | /visit/itineraries/7-day-bismarck-rapid-city, /visit/itineraries/7-day-billings-bismarck |
| teaching theodore roosevelt | /tr/for-educators/middle-school, /tr/for-educators/high-school, /tr/for-educators/elementary |

### Broken links to other websites (fix on the page; /video/ ones come from YouTube descriptions)
| Link | Status | On pages | Video page |
|---|---|---|---|
| https://www.rizzolibookstore.com/product/room-60-years-front-lines-history | 456 | /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/gallery-david-hume-kennerly, /visit/exhibits/kennerly | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/foreign-policy | 404 | /tr/complex-legacy/imperialism, /tr/presidency/panama-canal | False |
| https://www.theodorerooseveltcenter.org/theodore-roosevelt-encyclopedia/roosevelt-sons-world-war-i | 404 | /tr/people/quentin, /tr/post-presidency/world-war-i | False |
| https://abcnews.go.com/US/wireStory/reconstructed-road-opens-grand-views-theodore-roosevelt-national-127851476 | 404 | /press/clips | False |
| https://abcnews.go.com/US/wireStory/theodore-roosevelt-library-opening-visitors-pack-bag-north-126510433 | 404 | /press/clips | False |
| https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Ftedxfargo.us7.list-manage.com%2Ftrack%2Fclick%3Fu%3D42126281e0ac794ca800574d6%26id%3Df7ebdfb4ff%26e%3D1462c24ed9&data=05%7C02%7C%7C35bcbf6698764ab622a208dcb6cfbeee%7Cc3f9fd833dac4d1ea4c3573c4fcf9600%7C0%7C0%7C638586250598216425%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=nXcwCuy9%2FDCyUR0Q0K6LYfUovy2c365RPeUeFVqxr8c%3D&reserved=0 | 404 | /node/30 | False |
| https://nationaltoday.com/us/nd/medora-nd/news/2026/04/01/theodore-roosevelt-presidential-library-nears-completion/ | 404 | /press/clips | False |
| https://www.am1100theflag.com/show-episodes/74671-the-steve-hallstrom-show-episode-174-trump-is-selling-bibles-but-should-he-be | 404 | /press/clips | False |
| https://www.argusleader.com/story/news/2025/07/09/theodore-roosevelt-presidential-library-expected-to-open-in-july-2026/84505352007/ | 402 | /press/clips | False |
| https://www.fargomoorhead.org/teddy-roosevelt-trail/ | 404 | /visit/teddy-trail | False |
| https://www.kvrr.com/2026/06/30/bill-makes-presidential-library-official-home-for-theodore-roosevelt-artifacts-authorizes-funding/ | 404 | /press/clips | False |
| https://www.nationalparkstraveler.org/2026/06/trump-and-burgum-visit-north-dakota-open-theodore-roosevelt-presidential-library | 503 | /press/clips | False |
| https://www.nd.gov/dpi/sites/www/files/documents/Academic%20Support/2023%20ELA%20Content%20Standards-final.pdf | 404 | /teach-tr | False |
| https://www.palmbeachdailynews.com/story/news/2026/04/06/palm-beach-civic-leader-to-lead-theodore-roosevelt-library-debut/89402604007/ | 402 | /press/clips | False |
| https://www.post-gazette.com/news/nation/2025/10/19/a-theodore-roosevelt-library-is-opening-soon-visitors-must-pack-a-bag-for-north-dakota/stories/202510190036 | 404 | /press/clips | False |
| https://www.thebaltimorepost.com/2024/12/01/fox-news-massive-theodore-roosevelt-presidential-library-to-open-in-north-dakota-badlands/ | 404 | /press/clips | False |
| https://www.thecivicseason.com/event/virtual-taste-of-history-drink-through-teddy-roosevelts-life-with-historical-cocktails-and-mocktails/ | 404 | /node/205 | False |
| https://www.thehenryford.org/collections-and-research/digital-collections/artifact/246899 | 404 | /research/archives | False |
| https://www.theodorerooseveltcenter.org/Blog/Item/Signature | 404 | /tr/teddy-nickname | False |
| https://www.theodorerooseveltcenter.org/Get-Involved/Events/2024%20Theodore%20Roosevelt%20Symposium | 404 | /node/31 | False |
| https://www.theodorerooseveltcenter.org/Research/Collections/America%20Collection | 404 | /research/archives | False |
| https://www.theodorerooseveltcenter.org/Research/Collections/Dr.%20Danny%20O.%20Crew%20Theodore%20Roosevelt%20Sheet%20Music%20Collection | 404 | /research/archives | False |
| https://www.theodorerooseveltcenter.org/Research/Collections/Fritz%20R%20Gordner%20Collection | 404 | /research/archives | False |
| https://www.theodorerooseveltcenter.org/Research/Collections/Gregory%20A.%20Wynn%20Theodore%20Roosevelt%20Collection | 404 | /research/archives | False |
| https://www.theodorerooseveltcenter.org/Research/Collections/Mike%20Thompson%20Theodore%20Roosevelt%20Postcard%20Collection | 404 | /research/archives | False |
| https://www.theodorerooseveltcenter.org/Research/Digital-Library/Record?libID=o286112. | 404 | /tr/tr-mount-rushmore | False |
| https://www.theodorerooseveltcenter.org/digital-library/o299999 | 404 | /tr/presidency/panama-canal | False |
| https://www.theodorerooseveltcenter.org/digital-library/resource-type/photograph | 404 | /tr/people/candido-rondon | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/americas/panama | 404 | /tr/presidency/panama-canal | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/capitalism-and-labor/interstate-commerce | 404 | /tr/presidency/railroad-regulation | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/capitalism-and-labor/pure-food-drug-act | 404 | /tr/presidency/food-and-drug | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/culture-and-society/the-strenuous-life | 404 | /tr/presidency/strenuous-life-in-office | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/locations/badlands | 404 | /tr/post-presidency/final-visit-medora | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/locations/medora | 404 | /tr/post-presidency/final-visit-medora | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/native-americans | 404 | /tr/complex-legacy/native-americans | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/people/harvey-wiley | 404 | /tr/presidency/food-and-drug | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/personal-life/elkhorn-ranch | 404 | /tr/post-presidency/final-visit-medora | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/personal-life/family-and-friends/kermit | 404 | /tr/post-presidency/man-in-the-arena | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/politics-and-government/citizenship-in-a-republic | 404 | /tr/post-presidency/man-in-the-arena | False |
| https://www.theodorerooseveltcenter.org/media/Images/Blog/2019/Roosevelt_submarine-1024x854-2.jpg | 404 | /tr/presidency-timeline | False |

## Structured data (schema.org) for search engines and AI tools
774 of 911 content pages carry their own markup (85%); 9 sitewide issues (1 high). llms.txt on trlibrary.com: yes (draft: https://seo.labs.trlibrary.com/data/site-llms.txt).

Most fixes are one change to a Drupal template per content type (ask FiveJars); the JSON-LD examples are built from a real page. Values starting 'TODO:' must be filled from the page's own fields, never guessed.

### Sitewide issues
| Severity | Issue | Fix |
|---|---|---|
| high | Sitewide markup doesn't link to the Library's Wikipedia entry | Add these to sameAs in the sitewide schema. |
| medium | Restaurant and store hours are listed as the museum's hours | Keep only museum hours on the Library entity. Give the restaurant and the store their own entities (Restaurant, Store) with their hours, linked with containsPlace. |
| medium | No admission information in the markup | Add admission offers (and isAccessibleForFree: false) to the Library entity. |
| medium | 35 unaliased /node/ URLs are in the sitemap | Ask FiveJars to leave unaliased /node/ URLs out of the XML sitemap. |
| medium | The Theodore Roosevelt entity has 2 values to fix | Edit the meta tags of the “Who was TR” hub page (Schema.org Person). The values are set once there and FiveJars' code prints them on every /tr page. Check names and dates against the Historical Accuracy Standard before saving. |
| low | 274 pages have dates without a colon in the time zone | In the Drupal schema templates, format dateModified, datePublished, endDate, startDate with the PHP date format “c” (e.g. 2020-10-27T06:00:00-06:00). |
| low | The live llms.txt has drifted from the site: 25 pages to add | Edit the sections at /admin/content/llms-txt/sections: add the new pages under their heading and remove or repoint the links that left the sitemap. The draft has the wording for each new line. |
| low | 251 articles use the site logo as their Article image | Map the Article image to the page's share image (og:image), falling back to the logo only when a page has none. |
| low | 93 articles are labelled og:type “website” | Set og:type to “article” on /tr, press release and podcast templates (Drupal Metatag). |

### By content type (biggest gaps first)
| Content type | Should carry | Pages | Has it | Incomplete | Fix |
|---|---|---|---|---|---|
| Good Citizen episodes | PodcastEpisode | 74 | 0 | 0 | Add PodcastEpisode JSON-LD to the podcast episode template (title, summary, release date, Simplecast player). |
| Trip itineraries | TouristTrip | 20 | 0 | 0 | Add TouristTrip JSON-LD to the itinerary template, listing each stop. Check the drafted stop list: it's taken from the page headings. |
| Video playlists | ItemList / VideoObject | 41 | 0 | 0 | Add ItemList of VideoObject JSON-LD to the playlist template. Drupal already stores each video's YouTube data, including its publish date (uploadDate). |
| Press releases | Article / NewsArticle | 19 | 19 | 19 | Add NewsArticle JSON-LD to the press release template, using the release date field. |
| Pages with Q&A | FAQPage | 22 | 20 | 0 | Add FAQPage JSON-LD to the accordion paragraph type: when every item's title is a question, output each as Question/Answer. One template change covers every FAQ page. |
| Trustee profiles | Person / ProfilePage | 12 | 12 | 12 | Add ProfilePage + Person JSON-LD (role: Trustee) to the trustee template. |
| Good Citizen podcast page | PodcastSeries | 1 | 0 | 0 | Add PodcastSeries JSON-LD to the podcast landing page. |
| TR history section pages | Article / CollectionPage | 55 | 54 | 0 | Add CollectionPage JSON-LD to the /tr section landing template. |
| Calendar events | Event | 32 | 32 | 1 | Add Event JSON-LD to the Event content type template, filled from the event's date, time, price and ticket fields. One template change covers every event. |
| Staff profiles | Person / ProfilePage | 42 | 42 | 0 | Add ProfilePage + Person JSON-LD to the staff member template (name, job title, photo). |
| TR history articles | Article | 164 | 164 | 0 | Add Article JSON-LD to the /tr article template with about = Theodore Roosevelt (the sitewide #theodore-roosevelt entity) and dateModified from the node's changed date. |
| TR history: people | Article | 27 | 27 | 0 | Add Article JSON-LD to the /tr people template, with an 'about' Person; a field for the person's Wikidata link makes it precise. |
| TR history: speeches | Article | 6 | 6 | 0 | Add Article JSON-LD with an 'about' CreativeWork (the speech, author: Theodore Roosevelt). |
| Video pages | VideoObject | 418 | 418 | 0 | Add VideoObject JSON-LD to the video view template from the stored YouTube data (title, description, thumbnail, publish date, duration). |

## Ticket checkout (GA4, rates only)
Checkout completion – (prior –); store visitors who buy 11% (prior 23%); ticket page to store 36%. Steps the store doesn't report: view_item, add_to_cart, begin_checkout, add_payment_info.

Store frustration signals (last 3 days, Clarity): dead clicks 5.2% of sessions, rage clicks 0.1%, quick backs 4.5%, scroll depth 32.3%.

| Store page | Dead % | Rage % | Quick back % | Scroll % |
|---|---|---|---|---|
| tickets | 0 | 0 | 0 | 7 |
| holidaytrees | 0 | 0 | 0 | 11 |
| calendar/specialty-tour | 0 | 0 | 0 | 80 |
| visit/national-park | 0 | 0 | 0 | 8 |
| project/living-building-challenge | 100 | 0 | 100 | 45.3 |
| private-events | 0 | 0 | 0 | 38 |
| visit/itineraries/north-on-29 | 0 | 0 | 0 | 8 |
| visit/itineraries/presidential-libraries | 0 | 0 | 0 | 17 |
| calendar/special-event/elkhorn-evenings | 0 | 0 | 0 | 67 |
| orders/tickets | 0 | 0 | 0 | 99.5 |
| visit/scenic-drives | 0 | 0 | 0 | 19 |
| tr/presidency/race | 50 | 0 | 0 | 53.5 |
| holiday-2026 | 0 | 0 | 0 | 15 |
| video/view/1nogFWdneOw | 0 | 0 | 0 | 51 |
| tr/rise-to-power/spanish-american-war | 0 | 0 | 0 | 51.7 |
| visit | 0 | 0 | 0 | 33 |
| quiz/pets | 0 | 0 | 0 | 100 |
| visit/itineraries/chicago-badlands | 0 | 0 | 0 | 3 |
| orders/forms | 0 | 0 | 0 | 100 |
| tr/people/william-howard-taft | 0 | 0 | 0 | 32.2 |
| visit/biking | 0 | 0 | 0 | 4 |
| membership/join | 0 | 0 | 0 | 71.3 |
| staff-members/rachel-moats | 0 | 0 | 0 | 67 |
| visit/itineraries/3-days-medora | 0 | 0 | 0 | 24 |
| tr/rise-to-power/boone-and-crockett | 0 | 0 | 0 | 20 |
| calendar/special-event/visit-santa-claus | 0 | 0 | 0 | 73 |
| tr/badlands/where-to-see | 100 | 0 | 0 | 17 |
| tr/fake-quotes | 0 | 0 | 0 | 66 |
| checkout/process | 0 | 0 | 0 | 100 |
| auth/members | 7.2 | 0 | 0 | 100 |
| orders/calendar | 50 | 0 | 50 | 86.5 |
| tr/tr-mount-rushmore | 30 | 0 | 0 | 67.3 |
| tr/people/leonard-wood | 0 | 0 | 0 | 100 |
| tr/for-educators/middle-school | 50 | 0 | 0 | 27 |
| video/view/FH2iglgaMZE | 0 | 0 | 0 | 98.5 |
| next-250 | 12.5 | 0 | 25 | 71.7 |
| search | 0 | 0 | 0 | 48.3 |
| tr/presidency/foreign-policy | 25 | 0 | 0 | 34.2 |
| tr/presidency/executive-actions/action | 0 | 0 | 0 | 46.5 |
| membership | 0 | 0 | 0 | 92 |
| visit/faq/tickets | 0 | 0 | 100 | 72 |
| tr/people/ted-jr | 0 | 0 | 0 | 13 |
| quiz/presidency | 0 | 0 | 0 | 100 |
| tr/presidency/railroad-regulation | 0 | 0 | 0 | 47 |
| tr/presidency | 0 | 0 | 20 | 47 |
| visit/planner | 0 | 0 | 0 | 15 |
| tr/5-big-adventures | 0 | 0 | 0 | 98 |
| visit/national-park/geology | 0 | 0 | 0 | 6 |
| tr/presidency/second-term | 100 | 0 | 0 | 69 |
| tr/presidency/conservation/john-muir | 0 | 0 | 0 | 16.5 |
| calendar/daily-activity/room-sixty-years-front-lines-history | 0 | 0 | 0 | 43 |
| tr/presidency/conservation | 0 | 0 | 20 | 58.2 |
| calendar | 0 | 0 | 0 | 82 |
| tr/post-presidency | 0 | 0 | 50 | 63 |
| contact | 0 | 0 | 0 | 53.5 |
| visit/hunting-fishing | 0 | 0 | 0 | 8.5 |
| visit/itineraries/weekend-drives | 0 | 0 | 0 | 97 |
| tr/badlands | 50 | 0 | 100 | 21.8 |
| tr/presidency/elections | 0 | 0 | 0 | 38.2 |
| tr/quotes/citizenship | 40 | 0 | 20 | 36.9 |
| visit/exhibits/artificial-intelligence | 0 | 0 | 0 | 54 |
| tr/family/fdr-connection | 9.5 | 0 | 4.8 | 33 |
| tr | 0 | 0 | 0 | 50 |
| calendar/special-event | 0 | 0 | 0 | 95 |
| about/press/press-releases/snohetta-selected-design-architect-trpl | 0 | 0 | 0 | 100 |
| visit/tours | 20 | 0 | 40 | 86.5 |
| / | 0 | 0 | 0 | 100 |
| calendar/specialty-tour/architecture-and-sustainability-tour | 0 | 0 | 0 | 89 |
| events/detail | 0 | 0 | 0 | 99.5 |
| about/trustees | 0 | 0 | 25 | 60.2 |
| research/archives | 0 | 0 | 0 | 100 |
| tr/presidency/panama-canal | 0 | 0 | 0 | 27 |
| tr/quotes/strenuous-life | 16.7 | 0 | 0 | 29.6 |
| podcast/good-citizen/laurie-leshin | 0 | 0 | 0 | 36 |
| project/sustainability | 0 | 0 | 0 | 58.5 |
| tr/people/bamie | 0 | 0 | 0 | 17 |
| visit/directions | 0 | 0 | 100 | 14 |
| tr/new-york-politics/alice-lee | 0 | 0 | 0 | 80 |
| visit/eat | 0 | 0 | 0 | 99 |
| tr/conservation | 0 | 0 | 100 | 72 |
| membership/detail | 0 | 0 | 0 | 99.9 |
| quiz/rough-riders-expert | 0 | 0 | 0 | 100 |
| tr/quotes | 100 | 0 | 0 | 69 |
| tr/presidency/conservation/national-monuments | 0 | 0 | 0 | 6 |
| calendar/specialty-tour/theodore-roosevelt-and-american-empire-tour | 0 | 0 | 0 | 66 |
| tr/early-life/family-roots | 0 | 0 | 0 | 87 |
| staff-members | 0 | 0 | 12.5 | 64.6 |
| about/trustees/victoria-chambers | 0 | 0 | 0 | 100 |
| about | 0 | 0 | 0 | 62.5 |
| tr/presidency/nobel-peace-prize | 0 | 0 | 0 | 100 |
| visit/tickets/plan-ahead | 50 | 0 | 16.7 | 74 |
| video/view/bQzcRqWLR_8 | 0 | 0 | 0 | 31 |
| video/view/k3U8V1HmKDs | 0 | 0 | 0 | 44 |
| tr/presidency/executive-actions | 20 | 0 | 0 | 64.3 |
| quiz | 0 | 0 | 0 | 9 |
| calendar/special-event/butchery-workshop | 0 | 0 | 0 | 23 |
| visit/exhibits | 0 | 0 | 0 | 18 |
| membership/renew | 0 | 0 | 0 | 100 |
| tr/tr-shot | 0 | 0 | 0 | 22.5 |
| support | 7.7 | 0 | 0 | 12.2 |
| tr/speeches/confession-of-faith | 0 | 0 | 0 | 48 |
| visit/itineraries/roosevelt-triangle | 0 | 0 | 0 | 30 |
| visit/itineraries/13-day-denver-wyoming | 0 | 0 | 0 | 3 |
| staff-members/chris-blackwell | 0 | 0 | 0 | 100 |
| join-us | 0 | 0 | 0 | 25 |
| visit/hiking | 0 | 0 | 0 | 19.9 |
| visit/medora | 100 | 0 | 0 | 10 |
| membership/profile | 0 | 0 | 0 | 100 |
| tr/elkhorn-timeline | 0 | 0 | 0 | 6 |
| tr/myths | 0 | 0 | 50 | 96.3 |
| tr/early-life/childhood-illness | 0 | 0 | 0 | 78 |
| visit/itineraries/7-day-bismarck-rapid-city | 0 | 0 | 0 | 12 |
| visit/lodging | 10 | 0 | 30 | 36.8 |
| visit/activities | 0 | 0 | 0 | 94 |
| tr/presidency/conservation/reclamation | 0 | 0 | 0 | 26.5 |
| tr/rise-to-power | 0 | 0 | 0 | 10 |
| tr/post-presidency/river-of-doubt | 0 | 0 | 0 | 30 |
| visit/exhibits/kennerly | 0 | 0 | 0 | 22.5 |
| tr/speeches/strenuous-life | 0 | 0 | 0 | 57 |
| tr/new-york-politics | 0 | 0 | 0 | 68 |
| about/trustees/theodore-roosevelt-v | 20 | 0 | 0 | 88.2 |
| tr/teddy-nickname | 0 | 0 | 0 | 38 |
| tr/people/henry-cabot-lodge | 0 | 0 | 0 | 8 |

## Tracking changes made automatically
Rules and caps: config/tracking.yml. Keep an item permanently by copying it into config/keywords.yml or config/ai_prompts.yml; block it via tracking.yml exclude.

| Date | Change | Type | Item | Why |
|---|---|---|---|---|
| 2026-11-23 | added | keyword | edith roosevelt | position 9.1, 4761 impressions/28d; Essential to Roosevelt family history and her tenure as First Lady. |
| 2026-11-23 | added | keyword | rough riders | position 9.5, 3493 impressions/28d; Core topic in Roosevelt's military service and national rise to fame. |
| 2026-11-23 | added | keyword | henry cabot lodge | position 7.5, 5934 impressions/28d; Key political ally, lifelong friend, and confidant central to Roosevelt's career and correspondence. |
| 2026-11-23 | added | keyword | roosevelt river | position 9.0, 4526 impressions/28d; Captures interest in Roosevelt's scientific and exploratory expedition through the Amazon basin. |
| 2026-11-23 | added | keyword | mt rushmore presidents | position 4.2, 4069 impressions/28d; Connects Roosevelt to fellow presidents carved on Mount Rushmore, directly relevant to regional visitors and historical context. |
| 2026-11-16 | added | question | What was the Roosevelt Corollary to the Monroe Doctrine and why does it matter? | from the Google search "what is the roosevelt corollary"; Key presidential foreign policy doctrine essential for student and teacher research. |
| 2026-11-16 | added | question | What is the meaning and origin of the term bully pulpit in American politics? | from the Google search "what is the bully pulpit"; Core civic education concept coined by Roosevelt regarding presidential communication. |
| 2026-11-16 | added | keyword | bully pulpit meaning | position 4.4, 1506 impressions/28d; Famous concept coined by Theodore Roosevelt; valuable for civic education and presidential history. |
| 2026-11-16 | added | keyword | booker t washington | position 12.6, 2226 impressions/28d; Key historical figure tied directly to TR's presidency and landmark 1901 White House dinner. |
| 2026-11-16 | added | keyword | archibald roosevelt | position 7.8, 3188 impressions/28d; Direct member of TR's immediate family; supports the Library's role as the authority on the Roosevelt family. |
| 2026-11-16 | added | keyword | american imperialism | position 7.0, 3552 impressions/28d; Major curriculum topic tied directly to Theodore Roosevelt's presidency and foreign policy. |
| 2026-11-16 | added | keyword | alice hathaway lee roosevelt | position 5.9, 6064 impressions/28d; Core topic for TR's early life, family history, and his formative move to the Dakota Badlands. |
| 2026-11-09 | added | question | Which four presidents are on Mount Rushmore, and why was Theodore Roosevelt included among them? | from the Google search "what presidents are on mount rushmore"; Connects Roosevelt to a major regional monument and invites context on his national significance. |
| 2026-11-09 | added | question | What years was Theodore Roosevelt president, and what were the dates of his administration? | from the Google search "when was teddy roosevelt president"; Foundational timeline query for TR's presidency. |
| 2026-11-09 | added | keyword | quentin roosevelt | position 11.2, 4775 impressions/28d; Theodore Roosevelt's youngest son, killed in action during World War I. |

## Raw data
All JSON, refreshed daily (Search Console) and weekly (everything else):

- https://seo.labs.trlibrary.com/data/changes.json: Change log: pages changed recently (held back from recommendations) with Search Console before/after numbers
- https://seo.labs.trlibrary.com/data/indexnow.json: IndexNow submissions: changed pages sent to Bing and other engines, by date
- https://seo.labs.trlibrary.com/data/work_queue.json: Work queue: every audit, internal-link and structured-data fix as a task with pages, owner (TRPL or FiveJars), Drupal steps and a done-when check, plus page jobs that bundle all fixes for one page
- https://seo.labs.trlibrary.com/data/status.json: Which data sources are on, last run time, errors
- https://seo.labs.trlibrary.com/data/gsc/summary.json: Search Console totals, last 28 days vs prior 28
- https://seo.labs.trlibrary.com/data/gsc/daily.json: Clicks/impressions/CTR/position per day (~16 months)
- https://seo.labs.trlibrary.com/data/gsc/queries.json: Every search query (last 28 days) with prior-period clicks
- https://seo.labs.trlibrary.com/data/gsc/pages.json: Every page with search traffic (last 28 days)
- https://seo.labs.trlibrary.com/data/gsc/query_pages.json: Query x page pairs, top 10,000 by impressions
- https://seo.labs.trlibrary.com/data/opportunities.json: Ranked opportunity lists (striking distance, low CTR, missing-in-title, declining, cannibalization)
- https://seo.labs.trlibrary.com/data/ranks/latest.json: Tracked keywords: Search Console position, live Google rank, AI Overview presence
- https://seo.labs.trlibrary.com/data/ai/latest.json: Full AI-assistant answers to the weekly travel/history questions, with citations
- https://seo.labs.trlibrary.com/data/ai/history.json: Weekly AI mention and citation rates
- https://seo.labs.trlibrary.com/data/audit/summary.json: Site audit: health score, issue counts, robots.txt AI-crawler access, structured data
- https://seo.labs.trlibrary.com/data/audit/pages.json: Per-page audit: title, meta, H1, canonical, OG tags, word count, issues
- https://seo.labs.trlibrary.com/data/tips.json: AI-drafted page recommendations and the AI-visibility brief
- https://seo.labs.trlibrary.com/data/ux/latest.json: Visitor experience on /visit pages: PageSpeed, accessibility, readability, AI task checks, conflicting facts, GA4/Clarity behaviour
- https://seo.labs.trlibrary.com/data/checkout/latest.json: Ticket-store checkout completion rates from GA4 (rates only)
- https://seo.labs.trlibrary.com/data/links.json: Internal links: broken internal links with proposed 301 redirects, links to add, orphan pages, duplicate topics, related unlinked pages, broken outside links
- https://seo.labs.trlibrary.com/data/redirects.csv: Proposed 301 redirects in Drupal Redirect import format (source,destination,language,status_code,confidence)
- https://seo.labs.trlibrary.com/data/schema.json: Structured data: schema.org coverage by content type, missing properties, sitewide markup issues, ready-to-paste JSON-LD
- https://seo.labs.trlibrary.com/data/site-llms.txt: Draft llms.txt for www.trlibrary.com, built from the sitemap (for review before publishing)
- https://seo.labs.trlibrary.com/data/tracking.json: Keywords and AI questions the system discovered, graduated or retired, with reasons
