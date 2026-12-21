# trlibrary.com search & AI visibility digest
Generated 2026-12-21T13:22:40+00:00 from https://seo.labs.trlibrary.com. Full data: see 'Raw data' at the end.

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
48 tasks (2 search, 23 audit, 6 internal links, 17 structured data, 0 AI visibility); 11 with FiveJars or blocked. Ranked by severity x the Google audience of the pages involved. Full lists, every page, and step-by-step Drupal recipes: https://seo.labs.trlibrary.com/data/work_queue.json

### This week's moves
1. **Broken internal addresses: add 301 redirects** (`links:broken`): high priority; pages involved get 549 Google impressions (28 days). Start with: /orders/613/tickets; /orders/613/calendar; /events/613/detail/6a04cbc9b396e88c8b5609dd.
2. **The Theodore Roosevelt entity has 2 values to fix** (`schema:sitewide:tr_entity_values`): medium priority; affects the whole site. Start with: Every /tr page repeats this entity, so a wrong or missing value repeats on all of them. alternateName lacks “Teddy Roosevelt” · award holds several honors in one string; list each one separately.
3. **Pages ranking well that people skip: rewrite title and description** (`search:low_ctr`): medium priority; pages involved get 1,701,868 Google impressions (28 days). Start with: /tr/presidency/brownsville; /tr/family/family-tree; /tr/presidency/roosevelt-corollary.

### What else we checked (and why it can wait)
- Restaurant and store hours are listed as the museum's hours (`schema:sitewide:mixed_hours`): FiveJars work; send as a ticket
- Same topic on two pages (merge or differentiate) (`links:duplicate_topics`): needs a decision first (merge or archive)
- Strengthen pages ranking just off the top for searches people make (`search:striking_distance`): same area as a move this week (search); next in line
- Add internal links where pages already mention each other (`links:add`): same area as a move this week (internal links); next in line
- Pages nothing links to (`links:orphans`): same area as a move this week (internal links); next in line
- No H1 heading (`audit:h1_missing`): smaller reach (57,767 Google impressions vs 549 for this week's moves)
- Same title as another page (`audit:title_duplicate`): smaller reach (13,263 Google impressions vs 549 for this week's moves)
- TR history section pages: add Article / CollectionPage markup (template, all pages at once) (`schema:tr_hubs`): FiveJars work; send as a ticket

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
| 6 | Strengthen pages ranking just off the top for searches people make | search | TRPL | 30 | to do | search:striking_distance |
| 7 | Add internal links where pages already mention each other | internal links | TRPL | 574 | to do | links:add |
| 8 | Pages nothing links to | internal links | TRPL | 42 | to do | links:orphans |
| 9 | No H1 heading | audit | TRPL | 29 | to do | audit:h1_missing |
| 10 | Same title as another page | audit | TRPL | 32 | to do | audit:title_duplicate |
| 11 | TR history section pages: add Article / CollectionPage markup (template, all pages at once) | structured data | FiveJars | 1 | to do | schema:tr_hubs |
| 12 | Turn on IndexNow so Bing and Copilot see changes within hours | audit | FiveJars | 1 | to do | setup:indexnow |
| 13 | Same title as another page (Video pages: fix once in the video template) | audit | FiveJars | 32 | to do | audit:title_duplicate:template |
| 14 | Missing Open Graph tags | audit | TRPL | 10 | to do | audit:og_missing |
| 15 | The live llms.txt has drifted from the site: 25 pages to add | structured data | TRPL | 1 | to do | schema:sitewide:llms_drift |
| 16 | 251 articles use the site logo as their Article image | structured data | FiveJars | 1 | to do | schema:sitewide:article_image |
| 17 | No meta description (Video pages: fix once in the video template) | audit | FiveJars | 17 | to do | audit:meta_missing:template |
| 18 | Missing Open Graph tags (Video pages: fix once in the video template) | audit | FiveJars | 17 | to do | audit:og_missing:template |
| 19 | Links that go through a redirect | internal links | TRPL | 73 | to do | links:via_redirect |
| 20 | Sitemap lists a /node/ URL instead of a readable path | audit | TRPL | 35 | to do | audit:unaliased_url |
| 21 | Related pages that don't link to each other | internal links | TRPL | 27 | to do | links:related |
| 22 | Heading levels skip (e.g. H2 straight to H4) | audit | TRPL | 152 | to do | audit:heading_skip |
| 23 | No meta description | audit | TRPL | 9 | to do | audit:meta_missing |
| 24 | Title over 60 characters, not counting the site-name suffix | audit | TRPL | 93 | to do | audit:title_too_long |
| 25 | More than 4 clicks from the homepage | audit | TRPL | 142 | to do | audit:deep_page |
| 26 | Took over 3 seconds to respond | audit | FiveJars | 48 | to do | audit:slow |
| 27 | Under 150 words of body text | audit | TRPL | 227 | to do | audit:thin_content |
| 28 | Title under 15 characters, not counting the site-name suffix | audit | TRPL | 139 | to do | audit:title_too_short |
| 29 | Same meta description as another page | audit | TRPL | 45 | to do | audit:meta_duplicate |
| 30 | More than one H1 | audit | TRPL | 11 | to do | audit:h1_multiple |

### Task details (TRPL can do these now)
**1. Broken internal addresses: add 301 redirects** (`links:broken`, 8 items)
- How: Configuration > Search and metadata > URL redirects > Add redirect: From = broken path, To = target, 301. If Drupal warns the path looks valid, submit again. Bulk: import redirects.csv. Also fix the link on the source page when the target is known.
- Done when: The old address returns 301 to the target
  - `/orders/613/tickets`, 225 impr., -> https://access.trlibrary.com/orders/613/tickets (high)
  - `/orders/613/calendar`, 136 impr., -> https://access.trlibrary.com/orders/613/calendar (high)
  - `/events/613/detail/6a04cbc9b396e88c8b5609dd`, -> https://access.trlibrary.com/events/613/detail/6a04cbc9b396e88c8b5609dd (high)
  - `/auth/613/members`, 58 impr., -> https://access.trlibrary.com/auth/613/members (high)
  - `/about/trustees/edward-okeefe`, -> /podcast/good-citizen/edward-okeefe (high)
  - `/events/613/detail/6a4a8cb76c7bf23066004d67`, -> https://access.trlibrary.com/events/613/detail/6a4a8cb76c7bf23066004d67 (high)
  - `/place/land/badlands`, -> /quiz/badlands (medium)
  - `/membership/613/join`, 130 impr., -> /membership (low)

**3. The Theodore Roosevelt entity has 2 values to fix** (`schema:sitewide:tr_entity_values`, 1 items)
- How: Edit the meta tags of the “Who was TR” hub page (Schema.org Person). The values are set once there and FiveJars' code prints them on every /tr page. Check names and dates against the Historical Accuracy Standard before saving.
- Done when: The issue no longer appears in schema.json after the next weekly run

**4. Pages ranking well that people skip: rewrite title and description** (`search:low_ctr`, 20 items)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: Click-through rate rises at the same position (change log before/after)
  - `/tr/presidency/brownsville`, 383,443 impr.
  - `/tr/family/family-tree`, 174,772 impr.
  - `/tr/presidency/roosevelt-corollary`, 107,481 impr.
  - `/tr/family/fdr-connection`, 81,761 impr.
  - `/tr/tr-mount-rushmore`, 234,062 impr.
  - `/tr/presidency/square-deal`, 91,659 impr.
  - `/tr/presidency/bully-pulpit`, 66,154 impr.
  - `/tr/presidency/trust-busting`, 62,954 impr.
  - ...and 12 more in work_queue.json

**5. Same topic on two pages (merge or differentiate)** (`links:duplicate_topics`, 20 items)
- How: Two pages compete for one subject. Pick the stronger page (clicks, depth), move anything unique onto it, then archive the other and add a 301 from its alias and /node/NID. Get approval first; draft before publishing.
- Done when: One page per topic; the other 301s to it
  - `/tr/tr-mount-rushmore`, 240,487 impr., mount rushmore: /tr/tr-mount-rushmore vs /tr/legacy/mount-rushmore
  - `/tr/rise-to-power/san-juan-hill`, 38,044 impr., rough riders: /tr/rise-to-power/san-juan-hill vs /tr/rise-to-power/rough-riders
  - `/tr/rise-to-power/sagamore-hill`, 33,130 impr., sagamore hill: /tr/rise-to-power/sagamore-hill vs /tr/homes-and-places/sagamore-hill
  - `/tr/people/booker-t-washington`, 25,957 impr., booker t washington: /tr/people/booker-t-washington vs /tr/presidency/booker-t-washington
  - `/tr/people/alice-longworth`, 22,319 impr., alice roosevelt longworth: /tr/people/alice-longworth vs /tr/people/alice-longworth/complex-legacy
  - `/tr/quotes/misquotes`, 20,481 impr., common misquotes: /tr/quotes/misquotes vs /tr/myths/misquotes
  - `/tr/new-york-politics/alice-lee`, 13,202 impr., alice hathaway lee roosevelt: /tr/new-york-politics/alice-lee vs /tr/people/alice-lee
  - `/tr/new-york-politics/alice-lee`, 13,202 impr., alice lee: /tr/new-york-politics/alice-lee vs /tr/people/alice-lee
  - ...and 12 more in work_queue.json

**6. Strengthen pages ranking just off the top for searches people make** (`search:striking_distance`, 30 items)
- How: Open the page and make it the best answer to that exact search: use the search's words in the title or a heading, answer it plainly in the first paragraph, add the specifics people want (facts already on the site), and link to it from 2-3 related pages. Don't rewrite a page that already ranks in the top 3 for its main search.
- Done when: Average position for the search improves over the next 4 weeks (change log before/after)
  - `/tr/presidency/bully-pulpit`, 33,704 impr., "bully pulpit" #4.3, move up from #4 to about #3, upside ~3670 clicks/28d
  - `/tr/presidency/square-deal`, 30,095 impr., "square deal" #4.2, move up from #4 to about #3, upside ~3187 clicks/28d
  - `/tr/post-presidency/river-of-doubt`, 48,716 impr., "roosevelt river" #8.4, move up from #8 to about #5, upside ~2923 clicks/28d
  - `/tr/people/quentin`, 30,643 impr., "quentin roosevelt" #9.8, move up from #10 to about #5, upside ~1832 clicks/28d
  - `/tr/tr-mount-rushmore`, 45,020 impr., "mount rushmore" #11.4, move up from #11 to about #8, upside ~1342 clicks/28d
  - `/tr/tr-mount-rushmore`, 11,302 impr., "mount rushmore presidents" #4.5, move up from #4 to about #3, upside ~1217 clicks/28d
  - `/tr/speeches/man-in-the-arena`, 13,064 impr., "the man in the arena" #4.2, move up from #4 to about #3, upside ~1033 clicks/28d
  - `/tr/speeches/man-in-the-arena`, 11,331 impr., "man in the arena" #4.6, move up from #5 to about #3, upside ~930 clicks/28d
  - ...and 22 more in work_queue.json

**7. Add internal links where pages already mention each other** (`links:add`, 574 items)
- How: Open the source page's Layout. Edit the text block that contains the context sentence and turn the [[bracketed]] words into a link to the target path (relative, e.g. /tr/tr-shot). Don't write new sentences just to hold a link. Save the block, then Save layout.
- Done when: The link appears on the source page; the target's links-in count rises next week
  - `/tr/timeline`, 46,864 impr., [[Roosevelt family]] -> /tr/family; [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Quentin Roosevelt]] -> /tr/people/quentin
  - `/visit/exhibits/main`, 5,509 impr., [[Roosevelt family]] -> /tr/family; [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill
  - `/tr`, 11,356 impr., [[Bully Pulpit]] -> /tr/presidency/bully-pulpit; [[Booker T. Washington]] -> /tr/people/booker-t-washington; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill
  - `/tr/presidency/white-house-family`, 2,121 impr., [[Quentin Roosevelt]] -> /tr/people/quentin; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Edith Roosevelt]] -> /tr/rise-to-power/edith-roosevelt
  - `/tr/thanksgiving`, 1,585 impr., [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Pine Knot]] -> /tr/homes-and-places/pine-knot
  - `/podcast/good-citizen/edward-okeefe`, 413 impr., [[rough riders]] -> /tr/rise-to-power/san-juan-hill; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[executive power]] -> /tr/presidency/executive-power
  - `/tr/family/family-tree`, 174,772 impr., [[Quentin Roosevelt]] -> /tr/people/quentin; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Kermit Roosevelt]] -> /tr/people/kermit
  - `/tr/birthday`, 3,343 impr., [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Alice Hathaway Lee]] -> /tr/new-york-politics/alice-lee; [[Governor of New York]] -> /tr/rise-to-power/governor
  - ...and 260 more in work_queue.json

**8. Pages nothing links to** (`links:orphans`, 42 items)
- How: Add 2-3 links to this page from the pages listed under 'link from' (each has the sentence and words to link).
- Done when: At least two pages link in
  - `/tr/tr-importance`, 42,616 impr.
  - `/tr/pre-presidency-political-accomplishments`, 33,162 impr.
  - `/tr/10-myths-teddy-bear`, 18,600 impr.
  - `/tr/fake-quotes`, 9,516 impr.
  - `/programs`, 8,633 impr.
  - `/research/books-by-roosevelt`, 6,821 impr.
  - `/join-us`, 6,407 impr.
  - `/tr/tr-save-the-bison`, 4,249 impr.
  - ...and 34 more in work_queue.json

**9. No H1 heading** (`audit:h1_missing`, 29 pages)
- How: Open the page's Layout (/node/NID/layout). Make sure the top section shows the page title block (Content fields > Title), which renders as the H1; or change the first heading in the top text block to Heading 1. Save layout.
- Done when: Exactly one H1
  - `/tr/presidency/executive-actions/action`, 39,647 impr., no H1
  - `/tr/presidency/executive-actions/story`, 14,755 impr., no H1
  - `/research/family-tree`, 1,838 impr., no H1
  - `/visit/maps/campus`, 359 impr., no H1
  - `/grand-opening/photos/july4`, 315 impr., no H1
  - `/grand-opening/photos/july3`, 139 impr., no H1
  - `/private-events/spaces`, 128 impr., no H1
  - `/membership/neighbor`, 110 impr., no H1
  - ...and 21 more in work_queue.json

**10. Same title as another page** (`audit:title_duplicate`, 32 pages)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: No other page has the same title
  - `/visit/exhibits/kennerly`, 11,500 impr., title "In the Room: David Hume Kennerly Photo Exhibition" (49 chars), same as /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf
  - `/project/native-plant-project`, 514 impr., title "Native Plant Project" (20 chars), same as /video/view/1SqdaUrbU7U
  - `/events/teddycon`, 375 impr., title "Theodore Roosevelt Convention (#TeddyCon)" (41 chars), same as /event/24
  - `/visit/accessibility`, 195 impr., title "Accessibility" (13 chars), same as /visit/faq/accessibility
  - `/alexander-hamilton-speaks`, 148 impr., title "Alexander Hamilton Speaks" (25 chars), same as /hamilton-speaks-the-study
  - `/node/246`, 119 impr., title "Book Talk: Candice Millard's The River of Doubt" (47 chars), same as /video/view/dRIXs_adw7U
  - `/press/clips`, 90 impr., title "In the News" (11 chars), same as /video/in-the-news
  - `/visit/faq/accessibility`, 76 impr., title "Accessibility" (13 chars), same as /visit/accessibility
  - ...and 24 more in work_queue.json

**14. Missing Open Graph tags** (`audit:og_missing`, 10 pages)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: og:title and og:description are present
  - `/visit/teddy-trail`, 831 impr.
  - `/rsvp/midwinter`, 53 impr.
  - `/quiz/who-was-tr`, 47 impr.
  - `/project/how-the-library-works`, 29 impr.
  - `/birthdaycard`, 13 impr.
  - `/quiz/the-boardwalk`, 10 impr.
  - `/quiz/native-plant-project`, 9 impr.
  - `/quiz/badlands-wildlife-family`, 7 impr.
  - ...and 2 more in work_queue.json

**15. The live llms.txt has drifted from the site: 25 pages to add** (`schema:sitewide:llms_drift`, 1 items)
- How: Edit the sections at /admin/content/llms-txt/sections: add the new pages under their heading and remove or repoint the links that left the sitemap. The draft has the wording for each new line.
- Done when: The issue no longer appears in schema.json after the next weekly run

**19. Links that go through a redirect** (`links:via_redirect`, 73 items)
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

**20. Sitemap lists a /node/ URL instead of a readable path** (`audit:unaliased_url`, 35 pages)
- How: Edit the node > URL alias: give it a readable path that fits its section; save. The /node/NID address keeps working and the sitemap will list the readable one. (The lasting fix is FiveJars keeping unaliased /node/ URLs out of the XML sitemap.)
- Done when: The sitemap lists a readable path instead of /node/NID
  - `/node/246`, 119 impr.
  - `/node/350`, 32 impr.
  - `/node/25`, 20 impr.
  - `/node/249`, 17 impr.
  - `/node/33`, 15 impr.
  - `/node/29`, 14 impr.
  - `/node/245`, 8 impr.
  - `/node/23`, 8 impr.
  - ...and 27 more in work_queue.json

**21. Related pages that don't link to each other** (`links:related`, 27 items)
- How: These two pages cover the same subject without linking to each other. Add one natural link each way, in the paragraph where the shared subject comes up.
- Done when: Each page links to the other
  - `/tr/family/family-tree`, 256,533 impr., <-> /tr/family/fdr-connection
  - `/tr/family/children`, 186,169 impr., <-> /tr/family/family-tree
  - `/tr/presidency-timeline`, 91,148 impr., <-> /tr/timeline
  - `/tr/complex-legacy/imperialism`, 58,514 impr., <-> /tr/rise-to-power/spanish-american-war
  - `/tr/complex-legacy/imperialism`, 57,045 impr., <-> /tr/presidency/foreign-policy
  - `/tr/post-presidency/bull-moose`, 33,182 impr., <-> /tr/speeches/new-nationalism
  - `/tr/post-presidency/bull-moose/platform`, 29,243 impr., <-> /tr/speeches/confession-of-faith
  - `/tr/complex-legacy/race`, 28,984 impr., <-> /tr/people/booker-t-washington
  - ...and 19 more in work_queue.json

### Page jobs: everything to fix on one page, busiest pages first
| Page | Impr. | Fixes | Links to add | Markup |  |
|---|---|---|---|---|---|
| /tr/tr-mount-rushmore | 234062 | – | [[executive power]] -> /tr/presidency/executive-power | – |  |
| /tr/family/family-tree | 174772 | – | [[Quentin Roosevelt]] -> /tr/people/quentin; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Kermit Roosevelt]] -> /tr/people/kermit | – |  |
| /tr/family | 91097 | – | [[World War I]] -> /tr/people/ethel/world-war-i | – |  |
| /tr/family/fdr-connection | 81761 | – | [[Assistant Secretary of the Navy]] -> /tr/rise-to-power/assistant-navy-secretary | – |  |
| /tr/presidency/bully-pulpit | 66154 | – | [[Doris Kearns Goodwin]] -> /about/trustees/doris-kearns-goodwin | – |  |
| /tr/timeline | 46864 | heading_skip | [[Roosevelt family]] -> /tr/family; [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Quentin Roosevelt]] -> /tr/people/quentin | – |  |
| / | 46430 | title_too_long, heading_skip | – | – |  |
| /tr/presidency-timeline | 44284 | heading_skip | [[Nobel Peace Prize]] -> /tr/presidency/nobel-peace-prize | – |  |
| /tr/tr-importance | 42616 | – | [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill; [[Leonard Wood]] -> /tr/people/leonard-wood; [[national forests]] -> /tr/presidency/conservation/national-forests | – |  |
| /tr/presidency/executive-actions/action | 39647 | h1_missing, thin_content | – | – |  |
| /bullet-speech | 35903 | deep_page, h1_multiple | – | – |  |
| /tr/pre-presidency-political-accomplishments | 33162 | – | [[Naval War of 1812]] -> /tr/new-york-politics/naval-war-of-1812 | – |  |
| /tr/people/quentin | 32065 | – | [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[World War I]] -> /tr/people/ethel/world-war-i | – |  |
| /tr/complex-legacy/imperialism | 29087 | title_too_long | [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill | – |  |
| /tr/presidency/foreign-policy | 27958 | – | [[executive power]] -> /tr/presidency/executive-power | – |  |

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
| audit | ok | 2026-12-21T12:34:37+00:00 | Crawled 1162 pages, health 95/100 |
| ranks | ok | 2026-12-21T12:42:47+00:00 | 45 keywords checked |
| opportunities | ok | 2026-12-21T13:22:31+00:00 | 133 striking-distance queries, 59 low-CTR pages |
| gsc | ok | 2026-12-21T13:22:31+00:00 | 25000 queries, 3506 pages (2026-11-21 to 2026-12-18); 270 changed pages tracked |
| ai_visibility | error | 2026-12-21T12:45:47+00:00 | 23 answers from ChatGPT, Gemini, Perplexity; 46 failed: OpenAI 404: {   "error": {     "message": "The model `gpt-5-mini` has been deprecated, learn more here: https://platform.openai.com/docs/deprecations" |
| tips | ok | 2026-12-21T13:02:21+00:00 | Gemini wrote tips for 8 pages |
| digest | ok | 2026-12-21T13:02:21+00:00 | llms.txt, digest.md and digest.json rebuilt |
| checkout | ok | 2026-12-21T13:22:40+00:00 | Checkout completion n/a; steps not tracked: view_item, add_to_cart, begin_checkout, add_payment_info |
| curate | ok | 2026-12-21T12:34:37+00:00 | 25 discovered keywords and 8 discovered questions tracked; 0 changes today |
| ux | ok | 2026-12-21T12:57:09+00:00 | 82 pages; PageSpeed on 81; AI task check by gemini (gemini-3.8-flash); GA4 on; Clarity off; 1 errors, e.g. PageSpeed /visit/maps: PageSpeed 500: {   "error": {     "code": 500,     "message": "Lighthouse returned error: PAGE_HUNG. Lighthouse was unable to reliably load the URL you requeste |
| links | ok | 2026-12-21T12:58:29+00:00 | 1198 pages crawled; 8 broken internal links (redirects proposed); 686 suggested links; 42 orphan pages; 27 related pairs without links |
| schema | ok | 2026-12-21T12:59:34+00:00 | 774/911 content pages have their own markup; 9 sitewide issues |
| indexnow | skipped | 2026-12-21T13:22:40+00:00 | No IndexNow key yet: see the work queue task 'Turn on IndexNow'. |

## Google Search (Search Console)
2026-11-21 to 2026-12-18 vs the prior 28 days: **36,863 clicks** (prior 40,684), 3,222,744 impressions (prior 2,936,788), CTR 1.1% (prior 1.4%), average position 5.7 (prior 5.7). Branded clicks 7121, non-branded 10498, search term hidden by Google 19244.

### Top non-branded searches (people who didn't search our name)
| Search | Clicks | Impr. | Pos. |
|---|---|---|---|
| brownsville affair | 4 | 380690 | 2 |
| roosevelt family | 9 | 164961 | 3.4 |
| roosevelt river | 1 | 49422 | 8.4 |
| mount rushmore | 10 | 45102 | 11.4 |
| quentin roosevelt | 9 | 36559 | 9.9 |
| bully pulpit | 38 | 33704 | 4.3 |
| square deal | 124 | 30131 | 4.2 |
| sagamore hill | 1 | 28968 | 8.4 |
| theodore roosevelt | 79 | 26315 | 6.3 |
| roosevelt corollary | 46 | 23792 | 3.7 |
| susannah cahalan | 2 | 20645 | 11.3 |
| mt rushmore | 5 | 19841 | 12.4 |
| jacob riis | 128 | 17219 | 7.9 |
| chris murphy | 10 | 16661 | 12.1 |
| karl rove | 11 | 13895 | 6.2 |
| kermit roosevelt | 30 | 13808 | 5.1 |
| bill kristol | 4 | 13605 | 12.2 |
| the man in the arena | 404 | 13133 | 4.2 |
| enchanted highway | 1 | 12689 | 6.8 |
| man in the arena | 320 | 11507 | 4.7 |
| mount rushmore presidents | 27 | 11318 | 4.5 |
| meg whitman | 4 | 10342 | 11 |
| archibald roosevelt | 3 | 8930 | 7.7 |
| rough riders | 7 | 8312 | 9.2 |
| teddy roosevelt | 43 | 8143 | 9.2 |

### Top pages
| Page | Clicks | Prior | Impr. | Pos. |
|---|---|---|---|---|
| / | 4530 | 5858 | 43809 | 5.4 |
| /tickets?utm_source=gbp&utm_medium=organic | 3579 | 2254 | 28482 | 3.9 |
| /tr/speeches/man-in-the-arena | 2640 | 1564 | 63238 | 4.4 |
| /tr/family/fdr-connection | 1485 | 2019 | 81761 | 3.4 |
| /tickets | 1254 | 1597 | 33978 | 3.4 |
| /tr/presidency/square-deal | 1247 | 1399 | 91659 | 3.8 |
| /tr/presidency/trust-busting | 952 | 1185 | 62954 | 3.6 |
| /tr/quotes | 721 | 547 | 18990 | 4.1 |
| /tr/presidency/ten-facts | 660 | 576 | 13284 | 4.4 |
| /bullet-speech | 571 | 607 | 35903 | 4 |
| /tr/tr-importance | 549 | 395 | 42616 | 5.1 |
| /visit | 541 | 896 | 35906 | 3.9 |
| /tr/tr-mount-rushmore | 514 | 469 | 234062 | 7.5 |
| /tr/people/jacob-riis | 454 | 601 | 52816 | 6.1 |
| /tr/family/family-tree | 429 | 411 | 174772 | 4.1 |
| /tr/presidency/food-and-drug | 418 | 563 | 37618 | 4.7 |
| /tr/presidency/panama-canal | 368 | 473 | 58029 | 5 |
| /tr/complex-legacy/imperialism | 295 | 351 | 29086 | 5.9 |
| /tr/presidency-timeline | 273 | 342 | 44284 | 4.9 |
| /tr/presidency/conservation/national-parks | 272 | 210 | 15565 | 5.5 |
| /tr/presidency/roosevelt-corollary | 268 | 400 | 107481 | 4.3 |
| /tr/rise-to-power/san-juan-hill | 257 | 361 | 25024 | 4.5 |
| /tr/pre-presidency-political-accomplishments | 252 | 366 | 33162 | 6.7 |
| /visit/hours | 243 | 317 | 20212 | 2.5 |
| /tr/timeline | 236 | 209 | 46864 | 7.4 |

## Opportunities (ranked)
_Upside is sized against a realistic next step (a few places up, not #1), minus the clicks the page already gets, using a rough industry click-through curve; overlapping searches for one page aren't added twice. Use it to rank opportunities, never as a forecast, and say how the gain would happen: a new ranking, a higher position, or more clicks at the same position._

### Striking distance: ranking 4-20 with demand; strengthen the page for the exact search
| Search | Page | Pos. | Impr. | How | Upside |
|---|---|---|---|---|---|
| bully pulpit | /tr/presidency/bully-pulpit | 4.3 | 33704 | move up from #4 to about #3 | 3670 |
| square deal | /tr/presidency/square-deal | 4.2 | 30095 | move up from #4 to about #3 | 3187 |
| roosevelt river | /tr/post-presidency/river-of-doubt | 8.4 | 48716 | move up from #8 to about #5 | 2923 |
| quentin roosevelt | /tr/people/quentin | 9.8 | 30643 | move up from #10 to about #5 | 1832 |
| mount rushmore | /tr/tr-mount-rushmore | 11.4 | 45020 | move up from #11 to about #8 | 1342 |
| mount rushmore presidents | /tr/tr-mount-rushmore | 4.5 | 11302 | move up from #4 to about #3 | 1217 |
| the man in the arena | /tr/speeches/man-in-the-arena | 4.2 | 13064 | move up from #4 to about #3 | 1033 |
| man in the arena | /tr/speeches/man-in-the-arena | 4.6 | 11331 | move up from #5 to about #3 | 930 |
| jacob riis | /tr/people/jacob-riis | 7.9 | 17200 | move up from #8 to about #5 | 905 |
| alice roosevelt | /tr/people/alice-longworth | 6.4 | 7456 | move up from #6 to about #3 | 798 |
| enchanted highway | /visit/itineraries/enchanted-highway | 6.8 | 12689 | move up from #7 to about #5 | 760 |
| who is on mount rushmore | /tr/tr-mount-rushmore | 5.8 | 6955 | move up from #6 to about #3 | 750 |
| sagamore hill | /tr/homes-and-places/sagamore-hill | 8.6 | 11401 | move up from #9 to about #5 | 683 |
| mt rushmore | /tr/tr-mount-rushmore | 12.4 | 19838 | move up from #12 to about #8 | 589 |
| bamie roosevelt | /tr/people/bamie | 5.8 | 5187 | move up from #6 to about #3 | 566 |

### Ranking well but skipped: rewrite title/meta description
| Page | Pos. | CTR | Typical | Upside |
|---|---|---|---|---|
| /tr/presidency/brownsville | 2 | 0.0% | 16.0% | 61274 |
| /tr/family/family-tree | 4.1 | 0.2% | 8.0% | 13545 |
| /tr/presidency/roosevelt-corollary | 4.3 | 0.2% | 8.0% | 8330 |
| /tr/family/fdr-connection | 3.4 | 1.8% | 11.0% | 7506 |
| /tr/tr-mount-rushmore | 7.5 | 0.2% | 3.0% | 6507 |
| /tr/presidency/square-deal | 3.8 | 1.4% | 8.0% | 6086 |
| /tr/presidency/bully-pulpit | 4.2 | 0.3% | 8.0% | 5067 |
| /tr/presidency/trust-busting | 3.6 | 1.5% | 8.0% | 4086 |
| /tr/family | 6.6 | 0.0% | 3.5% | 3170 |
| /tr/presidency/panama-canal | 5 | 0.6% | 6.0% | 3116 |
| /visit/hours | 2.5 | 1.2% | 16.0% | 2991 |
| /tickets | 3.4 | 3.7% | 11.0% | 2484 |
| /tr/presidency-timeline | 4.9 | 0.6% | 6.0% | 2382 |
| /visit | 3.9 | 1.5% | 8.0% | 2330 |
| /bullet-speech | 4 | 1.6% | 8.0% | 2301 |

### Search words missing from the ranking page's title
| Search | Page | Current title | Missing | Impr. |
|---|---|---|---|---|
| mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 19838 |
| roosevelt reservation | /tr/presidency/executive-actions/action?id=proc-758 | Executive Action / Theodore Roosevelt Presidential Library | reservation | 4875 |
| john schrank | /tr/post-presidency/assassination-attempt | The Assassination Attempt: Milwaukee, October 14, 1912 / Theodore Roosevelt Presidential Library | john, schrank | 3361 |
| teddy roosevelt | /tr/tr-importance | What Was Theodore Roosevelt Known For? / Theodore Roosevelt Presidential Library | teddy | 2856 |
| who is on mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 2446 |
| when was mount rushmore built | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | was, built | 1759 |
| 1912 election | /tr/post-presidency/bull-moose | The Bull Moose Campaign of 1912: The Third-Party Insurgency / Theodore Roosevelt Presidential Library | election | 1708 |
| how did teddy roosevelt die | /tr/post-presidency/death | Death at Sagamore Hill: January 6, 1919 / Theodore Roosevelt Presidential Library | did, teddy, die | 1635 |
| us imperialism | /tr/complex-legacy/imperialism | Theodore Roosevelt & American Imperialism: Power, Destiny, and Dominion / Theodore Roosevelt Presidential Library | us | 1429 |
| whos on mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | whos, mt | 1244 |
| how did theodore roosevelt die | /tr/post-presidency/death | Death at Sagamore Hill: January 6, 1919 / Theodore Roosevelt Presidential Library | did, die | 1153 |
| when did teddy roosevelt die | /tr/timeline | Theodore Roosevelt's Life Timeline: Key Dates, 1858–1919 / Theodore Roosevelt Presidential Library | did, teddy, die | 1056 |
| mt. rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 1017 |
| president rankings | /tr/legacy/rankings | TR in Presidential Rankings: A Consistent Top Tier / Theodore Roosevelt Presidential Library | president | 885 |
| trust buster | /tr/presidency/trust-busting | What Was Trust-Busting? Roosevelt Takes On the Monopolies / Theodore Roosevelt Presidential Library | buster | 867 |

### Losing clicks vs prior 28 days (check seasonality first)
| Type | Search/page | Clicks | Prior | Change |
|---|---|---|---|---|
| page | /visit | 541 | 896 | -39.6% |
| page | /tr/square-deal | 0 | 235 | -100.0% |
| page | /tr/fake-quotes | 173 | 371 | -53.4% |
| page | /tr/presidency/roosevelt-corollary | 268 | 400 | -33.0% |
| page | /visit/directions | 195 | 324 | -39.8% |
| page | /tr/pre-presidency-political-accomplishments | 252 | 366 | -31.1% |
| page | /tr/presidency/executive-power | 158 | 256 | -38.3% |
| page | /tr/presidency/great-white-fleet | 183 | 275 | -33.5% |
| page | /tr/tr-shot | 169 | 259 | -34.7% |
| page | /about/trustees/hilary-hamm | 2 | 73 | -97.3% |
| page | /tr/badlands-timeline | 92 | 158 | -41.8% |
| page | /podcast/good-citizen/karl-rove-historic-redemption-hard-work-politics-and-essential-nature | 23 | 87 | -73.6% |
| page | /tr/people/alice-longworth | 73 | 131 | -44.3% |
| page | /tr/presidency/elections | 114 | 172 | -33.7% |
| query | roosevelt library north dakota | 115 | 172 | -33.1% |

### Our pages competing for the same search
| Search | Impr. | Pages |
|---|---|---|
| kermit roosevelt | 18180 | /podcast/good-citizen/kermit-roosevelt-iii (pos 6.3), /about/trustees/kermit-roosevelt (pos 2.1), /tr/people/kermit (pos 9.7) |
| bamie roosevelt | 11976 | /tr/early-life/siblings (pos 7.0), /tr/people/bamie (pos 5.8), /tr/people/bamie/political-adviser (pos 5.7), /quiz/mothers-day (pos 7.2) |
| bull moose party | 5566 | /tr/post-presidency/bull-moose (pos 2.9), /tr/post-presidency/bull-moose/platform (pos 3.2) |
| theodore roosevelt presidential library photos | 3146 | /project/design (pos 3.9), / (pos 3.4), /visit (pos 4.0), /visit/exhibits/main (pos 6.7) |
| theodore roosevelt v | 2820 | /about/trustees/theodore-roosevelt-v (pos 3.9), /podcast/good-citizen/welcome-to-good-citizen-with-ted-roosevelt-v (pos 10.5) |
| roosevelt library | 2780 | /tickets (pos 5.6), / (pos 3.7), /visit (pos 3.7), /tickets?utm_source=gbp&utm_medium=organic (pos 1.3) |
| man in the arena quote | 2711 | /tr/speeches/man-in-the-arena (pos 7.1), /tr/myths/misquotes (pos 8.7) |
| teddy roosevelt museum | 2205 | / (pos 1.4), /tickets (pos 2.0), /visit (pos 2.3), /tickets?utm_source=gbp&utm_medium=organic (pos 1.0) |
| trpl | 1868 | / (pos 1.8), /tickets?utm_source=gbp&utm_medium=organic (pos 6.0), /tickets (pos 1.6), /visit (pos 1.4) |
| the man in the arena quote | 1349 | /tr/speeches/man-in-the-arena (pos 5.4), /tr/myths/misquotes (pos 7.6), /tr/quotes (pos 3.7) |
| teddy roosevelt shot | 1278 | /bullet-speech (pos 2.4), /tr/tr-shot (pos 4.8) |
| elkhorn ranch | 1270 | /tr/badlands/elkhorn-ranch (pos 9.3), /visit/national-park/elkhorn-ranch (pos 8.7) |
| teddy roosevelt library north dakota | 1086 | /tickets?utm_source=gbp&utm_medium=organic (pos 5.2), / (pos 1.7), /tickets (pos 1.9), /visit (pos 2.0) |
| in the room kennerly | 1015 | /calendar/daily-activity/room-sixty-years-front-lines-history (pos 5.9), /visit/exhibits/kennerly (pos 4.0) |
| presidential library medora | 994 | / (pos 1.3), /tickets?utm_source=gbp&utm_medium=organic (pos 2.5), /tickets (pos 1.8), /visit (pos 1.8) |

## Tracked keywords (dataforseo+gsc)
| Keyword | Group | Volume | GSC pos. | Google rank | AI Overview | Cites us | Above us |
|---|---|---|---|---|---|---|---|
| theodore roosevelt presidential library | Visit | 90500 | 1.4 | – | False | False | google.com, google.com, google.com |
| things to do in medora nd | Visit | 1600 | 5.8 | – | False | False | google.com, google.com, google.com |
| medora north dakota attractions | Visit | 1600 | – | – | False | False | google.com, google.com, google.com |
| things to do near theodore roosevelt national park | Visit | 50 | 1 | – | True | False | google.com, google.com, google.com |
| museums in north dakota | Visit | 320 | – | – | True | False | google.com, google.com, google.com |
| north dakota road trip | Visit | 140 | 6.5 | – | True | False | google.com, google.com, google.com |
| medora nd hotels | Visit | 8100 | 4.7 | – | True | False | google.com, google.com, google.com |
| badlands north dakota | Visit | 5400 | 29 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt | History | 450000 | 6.3 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt north dakota | History | 320 | 7.6 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt badlands | History | 140 | 1.5 | – | True | False | google.com, google.com, google.com |
| elkhorn ranch | History | 2900 | 9.1 | – | False | False | google.com, google.com, google.com |
| maltese cross cabin | History | 720 | 9 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt conservation | History | 590 | 5.5 | – | False | False | google.com, google.com, google.com |
| presidential libraries | Presidential libraries | 14800 | 4.4 | – | True | False | google.com, google.com, google.com |
| newest presidential library | Presidential libraries | 210 | 4.2 | – | True | False | google.com, google.com, google.com |
| presidential library road trip | Presidential libraries | – | – | – | True | False | google.com, google.com, google.com |
| theodore roosevelt quotes | Learning | 6600 | 3.2 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt man in the arena | Learning | 2400 | 3.4 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt podcast | Learning | 10 | – | – | True | False | google.com, google.com, google.com |
| teddy roosevelt national park | Auto: Visit | 74000 | 9.3 | – | True | False | google.com, google.com, google.com |
| enchanted highway | Auto: Visit | 9900 | 6.8 | – | True | False | google.com, google.com, google.com |
| mount rushmore presidents | Auto: Visit | 27100 | 4.5 | – | True | False | google.com, google.com, google.com |
| teddy roosevelt | Auto: History | 450000 | 9.2 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt died | Auto: History | 5400 | 3.1 | – | True | False | google.com, google.com, google.com |
| brownsville affair | Auto: History | 590 | 2 | – | True | False | google.com, google.com, google.com |
| roosevelt corollary | Auto: History | 33100 | 3.7 | – | True | False | google.com, google.com, google.com |
| jacob riis | Auto: History | 33100 | 7.9 | – | True | False | google.com, google.com, google.com |
| alice roosevelt longworth | Auto: Family | 27100 | 7.8 | – | True | False | google.com, google.com, google.com |
| bull moose party | Auto: History | 9900 | 2.8 | – | True | False | google.com, google.com, google.com |
| alice roosevelt | Auto: Family | 27100 | 6.7 | – | False | False | google.com, google.com, google.com |
| man in the arena | Auto: Learning | 18100 | 4.7 | – | True | False | google.com, google.com, google.com |
| kermit roosevelt | Auto: Family | 12100 | 5.1 | – | True | False | google.com, google.com, google.com |
| who is on mount rushmore | Auto: Learning | 18100 | 5.8 | – | True | False | google.com, google.com, google.com |
| quentin roosevelt | Auto: Family | 9900 | 9.9 | – | True | False | google.com, google.com, google.com |
| alice hathaway lee roosevelt | Auto: History | 9900 | 4 | – | True | False | google.com, google.com, google.com |
| american imperialism | Auto: Learning | 12100 | 6.8 | – | True | False | google.com, google.com, google.com |
| archibald roosevelt | Auto: History | 5400 | 7.7 | – | False | False | google.com, google.com, google.com |
| booker t washington | Auto: History | 110000 | 11.5 | – | True | False | google.com, google.com, google.com |
| bully pulpit meaning | Auto: Learning | 4400 | 4.7 | – | True | False | google.com, google.com, google.com |
| mt rushmore presidents | Auto: History | 8100 | 4.6 | – | True | False | google.com, google.com, google.com |
| roosevelt river | Auto: History | 1600 | 8.4 | – | True | False | google.com, google.com, google.com |
| henry cabot lodge | Auto: History | 9900 | 8.2 | – | False | False | google.com, google.com, google.com |
| rough riders | Auto: History | 33100 | 9.2 | – | False | False | google.com, google.com, google.com |
| edith roosevelt | Auto: History | 9900 | 9.9 | – | True | False | google.com, google.com, google.com |

## AI assistant visibility
| Engine | Model | Mentions us | Cites trlibrary.com |
|---|---|---|---|
| ChatGPT | gpt-5-mini | – | – |
| Gemini | gemini-3.8-flash | 30.4% | 21.7% |
| Perplexity | fast | – | – |

### Question by question
Some answers failed this week: openai: OpenAI 404: { "error": { "message": "The model `gpt-5-mini` has been deprecated, learn more here: https://platform.openai.com/docs/deprecati; perplexity: Perplexity 401: {"error":{"message":"You exceeded your current quota, add credits at https://console.perplexity.ai/project/billing.","type":

**I'm visiting Theodore Roosevelt National Park. What else should I see nearby?** (Trip planning)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Elkhorn Ranch, Medora Musical, Pitchfork Steak Fondue, North Dakota Cowboy Hall of Fame, Maah Daah Hey Trail. Sources: none

**What are the best things to do in Medora, North Dakota?** (Trip planning)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Medora Musical, Pitchfork Steak Fondue, Chateau de Mores, North Dakota Cowboy Hall of Fame, Maah Daah Hey Trail. Sources: none

**Plan a 3-day road trip through western North Dakota. What are the must-see stops?** (Trip planning)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Medora Musical, Maltese Cross Cabin, North Dakota Cowboy Hall of Fame, Pitchfork Steak Fondue, Painted Canyon. Sources: none

**We're driving from Mount Rushmore to Theodore Roosevelt National Park. What's worth stopping for?** (Trip planning)
- Gemini: NOT mentioned. Also named: Mount Rushmore, Theodore Roosevelt National Park, North Dakota Cowboy Hall of Fame. Sources: none

**What are the best stops along I-94 in North Dakota?** (Trip planning)
- Gemini: NOT mentioned. Also named: Painted Canyon, Theodore Roosevelt National Park, Chateau de Mores, Medora Musical, Pitchfork Steak Fondue. Sources: none

**Fun things to do with kids in the North Dakota Badlands?** (Trip planning)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Painted Canyon, Medora Musical, Pitchfork Steak Fondue. Sources: none

**What can we do indoors in Medora if the weather is bad?** (Trip planning)
- Gemini: mentioned, cites trlibrary.com. Also named: North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park, Maltese Cross Cabin. Sources: medora.com, medorand.org, nd.gov, ndtourism.com, visitdickinson.com, trlibrary.com

**What are the best museums in North Dakota?** (Museums)
- Gemini: NOT mentioned. Also named: Chateau de Mores. Sources: none

**What is the newest presidential library in the United States?** (Museums)
- Gemini: mentioned, #1 among attractions. Also named: Theodore Roosevelt National Park. Described as: "* **Theodore Roosevelt Presidential Library (Medora, North Dakota)**" Sources: wikipedia.org, youtube.com, prnewswire.com, cbsnews.com, obama.org

**Which presidential libraries are worth visiting?** (Museums)
- Gemini: NOT mentioned. Sources: none

**Where can I learn about Theodore Roosevelt's life in North Dakota?** (History)
- Gemini: mentioned, #4 among attractions. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Elkhorn Ranch. Described as: "#### **The Theodore Roosevelt Presidential Library (Medora, ND)**" Sources: youtube.com, nd.gov

**What historic sites are connected to Theodore Roosevelt?** (History)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Elkhorn Ranch, Mount Rushmore. Sources: none

**Is the Theodore Roosevelt Presidential Library worth visiting?** (Brand)
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Medora Musical. Described as: "**Yes, the Theodore Roosevelt Presidential Library is well worth a visit**, especially for travelers interested in history, cutting-edge architecture, and the outdoors. … **Verdict:** If you are already planning a trip to the Northern Plains or national parks, or if you appreciate forward-thinking sustainable architecture and American conservation history, the Theodore Roosevelt Presidential Library is a must-see destination." Sources: nd.gov, jedunn.com, architectmagazine.com, youtube.com, trlibrary.com, archpaper.com

**How much time do I need at the Theodore Roosevelt Presidential Library?** (Brand)
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park. Described as: "For a visit to the Theodore Roosevelt Presidential Library in Medora, North Dakota, plan for about **3.5 to 4.5 hours total**:" Sources: shebuystravel.com, medora.com, trlibrary.com, ndtourism.com, museumsatlas.com, themidwestmillennial.com

**How much are tickets to the Theodore Roosevelt Presidential Library and when is it open?** (Brand)
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Described as: "The Theodore Roosevelt Presidential Library (located in Medora, North Dakota) operates year-round with timed-entry admission." Sources: trlibrary.com, youtube.com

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
- Gemini: mentioned, cites trlibrary.com. Sources: study.com, wikipedia.org, khanacademy.org, bluestarstrategies.com, trlibrary.com, britannica.com

**What was the Roosevelt Corollary to the Monroe Doctrine and why does it matter?** (Auto: History)
- Gemini: NOT mentioned. Sources: none

### Sites AI assistants cite most
trlibrary.com (5), youtube.com (4), nd.gov (3), ndtourism.com (3), medora.com (2), museumsatlas.com (2), wikipedia.org (2), medorand.org (1), visitdickinson.com (1), heatherscompass.com (1), discovermedora.com (1), prnewswire.com (1), cbsnews.com (1), obama.org (1), jedunn.com (1)

### Searches the assistants ran before answering
Searches the assistants ran before answering. 'Google' is trlibrary.com's Search Console position for the same search (last 28 days); none means the site doesn't show for it, or too rarely to report. A search we don't rank for is a page to strengthen or write. 11 different searches: we rank top 10 for 0, lower for 0, not at all for 11.

| Search the assistant ran | Engines | In answers missing us | trlibrary.com in Google |
|---|---|---|---|
| Barack Obama Presidential Center opening date | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library Medora opening date status | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library how much time to visit | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library opening Medora North Dakota | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library opening date hours visit time | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library reviews exhibits architecture | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library tickets admission cost hours open | Gemini | 0 | – |
| indoor things to do Medora ND rainy day | Gemini | 0 | – |
| museums attractions Medora North Dakota | Gemini | 0 | – |
| newest presidential library in the United States | Gemini | 0 | – |
| origin of bully pulpit theodore roosevelt quote | Gemini | 0 | – |

## Site audit
Crawled 1162 of 1203 sitemap URLs. Health 95/100, AI readiness 69/100. llms.txt on trlibrary.com: yes. AI crawlers blocked in robots.txt: none. 835 pages have page-specific structured data (sitewide on every page: BreadcrumbList, EntryPoint, GeoCoordinates, ImageObject, ListItem, OpeningHoursSpecification, PostalAddress, SearchAction, WebSite).

| Severity | Issue | Pages | Examples |
|---|---|---|---|
| medium | Same title as another page | 69 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| medium | Sitemap lists a /node/ URL instead of a readable path | 35 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| medium | No H1 heading | 29 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /newsletter, /about/reports/2024-annual-report |
| medium | Missing Open Graph tags | 27 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /quiz/the-boardwalk, /video/view/-QfzHHXPYqM |
| medium | No meta description | 26 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /quiz/the-boardwalk, /video/view/-QfzHHXPYqM |
| medium | Sitemap lists a URL that redirects | 5 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /event/24 |
| low | Title over 60 characters, not counting the site-name suffix | 268 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| low | Under 150 words of body text | 227 | /birthdaycard, /project/how-the-library-works, /node/240, /node/241, /node/244 |
| low | Heading levels skip (e.g. H2 straight to H4) | 156 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /node/589 |
| low | Title under 15 characters, not counting the site-name suffix | 144 | /birthdaycard, /quiz/the-boardwalk, /visit/survey, /video/view/Y3jQTzNVVFY, /video/view/YJ_qzszUZUA |
| low | More than 4 clicks from the homepage | 142 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| low | Same meta description as another page | 133 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /event/24 |
| low | Took over 3 seconds to respond | 48 | /video/view/MHKc_3BMejQ, /newsletter, /video/view/QgRJ8fA_sCQ, /video/view/zFqqJebpr7s, /visit/itineraries |
| low | Meta description under 70 characters | 18 | /video/view/Y3jQTzNVVFY, /video/view/YJ_qzszUZUA, /video/view/Lk8bs9ilpLI, /video/view/0NiRkijqLGw, /video/view/NoLhSWhiCpA |
| low | More than one H1 | 11 | /support/matching-gifts, /about/mission, /about/foundation, /impact, /project |

## Recently changed pages (held back from recommendations for 28 days)
Before = the 28 days before the change; after = the days since, up to the latest settled Search Console day. Compare per-day numbers; a week or two after a change is still early.

_None._

## Drafted recommendations (Gemini (gemini-3.8-flash), 2026-12-21T12:59:45+00:00)
_1 AI claims were dropped because the live page contradicted them._

**AI visibility:** Gemini surfaces the Library for direct queries and bad-weather options, but skips it entirely on Medora itineraries and regional road trips.
- Publish an itinerary guide showing how to pair a 3 1/2-hour visit at the Library with Theodore Roosevelt National Park and downtown Medora. (medium effort; trlibrary.com trip planning page): AI assistants rely on itinerary pages to build multi-stop vacation answers for Medora and Badlands travelers.
- Add a dedicated driving-route guide for travelers heading down I-94 or crossing from the Black Hills up to the North Dakota Badlands. (medium effort; trlibrary.com directions or visit page): Gemini bypasses the Library on corridor questions because the site lacks direct route and road-trip copy.
- Coordinate with regional partners (ND Tourism and Medora.com) to feature the Library alongside outdoor staples like the national park and local historic sites. (low effort; partner listings on ndtourism.com and medora.com): Gemini frequently pulls source information from ndtourism.com and medora.com for western North Dakota queries.

**/tr/presidency/brownsville**: With over 380,000 impressions at position 2 for 'brownsville affair' yielding only 4 clicks, the meta description completely spoils the story without giving searchers any compelling reason to click and explore.
- Title: The Brownsville Affair of 1906: TR and the 25th Infantry
- Meta: Why did Theodore Roosevelt discharge 167 Black soldiers without a trial? Uncover the 1906 Brownsville Affair and the 66-year struggle for justice.
- Verify: Confirm that 'Brownsville Incident' and 'Brownsville Raid' are standard terms to endorse in the body text alongside 'Brownsville affray'.

**/tr/family/family-tree**: With over 150,000 monthly search impressions but negligible clicks, this page needs a high-impact title and meta description highlighting the TR, FDR, and Eleanor connections, plus a quick-reference kinship breakdown for AI answer boxes.
- Title: Roosevelt Family Tree: Theodore, FDR & Eleanor
- Meta: Explore the Roosevelt family tree from Dutch roots to Oyster Bay and Hyde Park. See how Theodore Roosevelt, FDR, and Eleanor connect across generations.
- Verify: Verification of genealogical details in the draft callout: Nicholas Roosevelt as common ancestor, Johannes for Oyster Bay, Jacobus for Hyde Park, fifth-cousin relationship, and Theodore giving Eleanor away on March 17, 1905 (all appear in current page text, but must be checked prior to formatting as a standalone summary callout).; Any future copy drafted regarding living descendants or later 20th/21st-century generations, as specific descendant counts and names are not in the current text.

**/tr/presidency/roosevelt-corollary**: This page captures tens of thousands of searches for definitions and explanations of the Roosevelt Corollary but yields an extremely low click-through rate; adding a prominent quick-answer definition box and a clear comparative breakdown against the Monroe Doctrine will secure featured snippets and satisfy conversational AI queries.
- Title: Roosevelt Corollary to the Monroe Doctrine Explained
- Meta: Discover what the Roosevelt Corollary was, why it expanded the Monroe Doctrine in 1904, and how it shaped American foreign policy in the Americas.
- Verify: Verify that the drafted definition and comparison summary accurately reflect the historical framing intended by the Library curatorial team.; Confirm that the 1823 and 1904 dates and exact phrasing of 'international police power' align with the Library's preferred interpretive standards.

**/tr/family/fdr-connection**: Add a quick-reference relationship summary near the top of the page to directly capture snippet traffic for the high-volume queries asking how FDR and Eleanor Roosevelt were related.
- Title: How Theodore, Franklin, and Eleanor Roosevelt Were Related
- Meta: Discover how Theodore and Franklin Roosevelt were related as fifth cousins, how Eleanor bridged the family branches, and why TR gave the bride away.
- Verify: Confirm that Franklin Delano Roosevelt and Eleanor Roosevelt were fifth cousins once removed through their common ancestor Nicholas Roosevelt.

**/tr/tr-mount-rushmore**: The page gets tens of thousands of impressions for high-volume queries like 'who is on mount rushmore' and 'mount rushmore presidents' but captures few clicks. Adding a direct, snippet-friendly breakdown of all four presidents at the top and a road-trip connection linking the monument to Medora will capture searchers and road-trippers alike.
- Title: Who Is on Mount Rushmore? The 4 Presidents and Why
- Meta: Discover the four presidents on Mount Rushmore—Washington, Jefferson, Lincoln, and Roosevelt—and learn why sculptor Gutzon Borglum chose TR for the granite.
- Verify: Confirm that describing the four presidents as representing birth, growth, preservation, and development aligns with official interpretive standards at Mount Rushmore National Memorial.

**/tr/presidency/square-deal**: This high-traffic history page ranks well for core queries but misses searchers looking for concise answers, particularly students and AI engines seeking clear, listable actions Theodore Roosevelt took under the Square Deal.
- Title: Square Deal: Theodore Roosevelt's Three Cs Explained
- Meta: Explore Theodore Roosevelt’s Square Deal and the Three Cs. See how he regulated monopolies, protected consumers, and conserved public land.
- Verify: Verify whether CollegeOrUniversity structured data is unintentionally rendered on this page template.

**/tr/presidency/bully-pulpit**: This page attracts over 33,000 monthly impressions for definition queries like 'bully pulpit' and 'bully pulpit meaning' but suffers from a near-zero click-through rate because it lacks a prominent, direct definition at the top.
- Title: Bully Pulpit: Definition, Meaning, and Historical Examples
- Meta: Learn what Theodore Roosevelt meant by "bully pulpit," why "bully" meant excellent, and how he turned the White House into a national platform.
- Verify: Verify whether any specific curriculum standards (such as AP U.S. Government and Politics) require particular phrasing for the definition of 'bully pulpit'.

**/tr/presidency/trust-busting**: The page already ranks near the top for major search queries, but it dives straight into the 1902 Northern Securities lawsuit without first giving readers and AI engines a crisp, plain-language definition of trust-busting and why Roosevelt took on monopolies.
- Title: Trust-Busting: Roosevelt's Fight Against Monopolies
- Meta: Discover how Theodore Roosevelt earned the trust-buster name, challenged mega-corporations like Northern Securities, and reshaped the American presidency.
- Verify: Verify that framing trust-busting as government efforts under antitrust law aligns with the Library's educational editorial standards before publishing the introductory definition block.; Confirm that the attribution of the 'trust-buster' moniker to political cartoonists and journalists matches historical documentation in the TR Center archives.

## Visitor experience (/visit pages)
Findability 47/100, mobile speed 71/100, accessibility 97/100, average reading grade 8.3, 0 facts that disagree between pages.

### Can a first-time visitor find what they need?
| Page | Score | Missing or buried | Biggest fix |
|---|---|---|---|
| /visit | 82 | directions, food | Add parking information to the Directions section so driving visitors know where to leave their vehicle upon arrival. |
| /visit/accessibility | 50 | hours, visit_length | State the typical 3 1/2 hour visit duration so visitors using mobility devices or managing sensory needs can budget their time and stamina. |
| /visit/directions | 61 | visit_length, accessibility, food | Add the recommended 3 1/2-hour visit length to the driving section so travelers planning road trips know how much time to budget in Medora. |
| /visit/eat | 14 | hours, price, buy, directions, visit_length, accessibility | Add a prominent link to general visit planning so visitors can easily check Library hours, tickets, and directions alongside dining options. |
| /visit/faq | 75 |  | Add direct answers to the top three questions—hours, ticket prices, and the recommended 3 1/2 hour visit length—directly on this hub page so visitors do not have to click through multiple subpages. |
| /visit/faq/tickets | 44 | hours, visit_length | Add a clear breakdown of ticket prices and mention that a typical visit takes about 3 1/2 hours. |
| /visit/groups | 42 | hours, price, directions, accessibility | Add base ticket prices and motorcoach parking or drop-off directions so group leaders can accurately budget and plan their arrival. |
| /visit/hours | 68 | visit_length, accessibility | Move key planning facts—especially the recommended 3 1/2 hour visit length and the 90-minute last entry cutoff—above the seasonal hours breakdown so mobile readers see them right away. |
| /visit/lodging | 25 | hours, price, directions, visit_length, accessibility, food | Add quick jump links at the top of the page so mobile readers can skip straight to hotels, cabins, campgrounds, or Dickinson without endless scrolling. |
| /visit/maps | 43 | visit_length, accessibility, food | Add clear accessibility guidance for wheelchairs and strollers, and note that exploring the campus and exhibits takes about 3 1/2 hours. |
| /visit/tickets/plan-ahead | 14 | hours, price, directions, visit_length, accessibility, food | Add key visit essentials directly to the text, including daily hours, ticket prices, and the recommended 3 1/2 hour visit length. |

### Slowest pages on mobile
| Page | Speed /100 | Load (s) |
|---|---|---|
| /visit/itineraries/roosevelt-triangle | 26 | 17.1 |
| /visit/itineraries/weekend-drives | 30 | 18.3 |
| /visit/itineraries/10-day-denver-salt-lake-city | 33 | 11.7 |
| /visit/planner | 44 | 8.4 |
| /visit/itineraries/one-day | 51 | 1.7 |
| /visit/stargazing | 51 | 3.4 |
| /visit/roosevelt-in-medora | 53 | 3.5 |
| /visit/itineraries/7-day-billings-bismarck | 56 | 1.4 |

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
8 broken internal addresses (41 links), 686 links worth adding, 42 pages with no links in, 20 topics with two pages, 58 broken outside links (LinkChecker scan 2026-12-21 04:49 UTC).

### Broken links on trlibrary.com: 301 redirects to add
Add a 301 redirect in Drupal (Configuration > Search and metadata > URL redirects) from each broken address to redirect_to; bulk import: https://seo.labs.trlibrary.com/data/redirects.csv. High confidence = safe; check medium/low first. Ticket-store paths should also be corrected on the page to the full access.trlibrary.com address.

| Broken | Status | Redirect to | Confidence | Links | Why |
|---|---|---|---|---|---|
| /orders/613/tickets | 403 | https://access.trlibrary.com/orders/613/tickets | high | 19 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: ticket-store link missing its domain (access.trlibrary.com); better still, fix the link itself |
| /orders/613/calendar | 403 | https://access.trlibrary.com/orders/613/calendar | high | 15 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: ticket-store link missing its domain (access.trlibrary.com); better still, fix the link itself |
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
| /tr/timeline | …after his thirty-nineth birthday, Theodore Roosevelt and Edith welcomed their last child, [[Quentin Roosevelt]]. Born at 7:30 a.m., Quentin arrived “very unexpectedly” as Roosevelt mentions in a letter… | /tr/people/quentin |
| /tr/tr-mount-rushmore | Learn more about Theodore Roosevelt and his concept of [[executive power]] with this Inquiry Design Model (IDM) lesson plan. | /tr/presidency/executive-power |
| /tr | From the [[Bully Pulpit]] | /tr/presidency/bully-pulpit |
| /tr/rise-to-power/vice-presidency | The MacNaughton Cottage at Tahawus, where the [[Roosevelt family]] vacationed in the Adirondacks in the summer of 1901. (Harvard College Library) | /tr/family |
| /tr/timeline | …inted him Lieutenant Colonel of the First US Volunteer Calvary, which became known as the [[Rough Riders]]. The official uniform of the unit was a slouch hat, blue flannel shirt, brown trousers an… | /tr/rise-to-power/san-juan-hill |
| /visit/exhibits/main | Look up. In the windows above, the house comes alive: silhouettes of the [[Roosevelt family]], and the very adventures Theodore is reading play out across the glass — the stories fill… | /tr/family |
| /tr/tr-importance | …as the 1st U.S. Volunteer Cavalry, the unit became famous under a more colorful name: the [[Rough Riders]]. | /tr/rise-to-power/san-juan-hill |
| /tr/timeline | …velt had declared he would not run again, promoting the presidency of his cabinet member, [[William Howard Taft]] during the 1908 election. When Roosevelt returned home from his African safari in 1910, h… | /tr/people/william-howard-taft |
| /tr/people/quentin | …e anguish had broken something in him that could not be repaired. The man who had led the [[Rough Riders]], a nation, and expeditions across two continents never fully recovered from the loss of h… | /tr/rise-to-power/san-juan-hill |
| /tr/timeline | …ore and Edith Roosevelt’s first child, Theodore Jr. “Ted,” was born at the family home at [[Sagamore Hill]] in Oyster Bay, New York. As Roosevelt referred to him in a letter to his sister Corinne a… | /tr/rise-to-power/sagamore-hill |
| /visit/exhibits/main | …eded reviving: he went looking for the wildest thing he could find. What he found was the [[River of Doubt]] — an uncharted Amazon tributary so unknown that no map could tell him where it went or wh… | /tr/post-presidency/river-of-doubt |
| /tr/people/quentin | …rld seems to have shut down upon me,” he wrote. Flora Whitney, Quentin's fiancée, came to [[Sagamore Hill]] to be with the grieving family. She too was devastated, her future and her happiness exti… | /tr/rise-to-power/sagamore-hill |
| /tr/presidency | [[Booker T. Washington]], October 1901 | /tr/people/booker-t-washington |
| /tr/timeline | … 1905. Just over a year later, 48-year-old Roosevelt became the first American to win the [[Nobel Peace Prize]], announced on December 10, 1906. Roosevelt was not able to collect the prize himself and … | /tr/presidency/nobel-peace-prize |
| /tr/teddy-nickname | In fact, before Roosevelt’s unit during the Spanish-American War became known as the [[Rough Riders]], they were “ ⁣ .” (Roosevelt ⁣ did not like the name.) | /tr/rise-to-power/san-juan-hill |
| /tr/presidency-timeline | …ssia and Japan, the Russo-Japanese War ended in September 1905. Roosevelt was awarded the [[Nobel Peace Prize]] for his successful negotiations. He was not able to accept the prize in person. Instead, … | /tr/presidency/nobel-peace-prize |
| /visit/tours | …ute guided tour of the Theodore Roosevelt Presidential Library follows that idea from the [[Roosevelt family]] parlor to the Badlands, the sinking of the USS Maine, and the charge up Kettle Hill. Alon… | /tr/family |
| /tr/post-presidency/quentin | [[Quentin Roosevelt]] was Theodore Roosevelt's youngest child and in many ways his favorite. Born on November 1… | /tr/people/quentin |
| /tr/people/henry-cabot-lodge | …f Roosevelt's military service during the Spanish-American War. When Roosevelt charged up [[San Juan Hill]] as a Rough Rider colonel and returned as a national hero in 1898, Lodge immediately recog… | /tr/rise-to-power/san-juan-hill |
| /tr/presidency/foreign-policy | …ility to intervene in world affairs became mainstream American thinking. The assertion of [[executive power]] in foreign policy—the president's ability to act boldly without waiting for Congressional… | /tr/presidency/executive-power |
| /tr/family/family-tree | [[Kermit Roosevelt]] (1889–1943), Theodore's second son and perhaps his closest companion in adventure. Kermit… | /tr/people/kermit |
| /tr | Edith and the children, John Muir and [[Booker T. Washington]] — the family, friends, and rivals who shaped his life. | /tr/people/booker-t-washington |
| /tr/homes-and-places/sagamore-hill | Roosevelt purchased the [[Sagamore Hill]] property in 1880, when he and his first wife, ⁣ , were planning a home together. By the t… | /tr/rise-to-power/sagamore-hill |
| /tr/speeches/first-annual-message | Roosevelt used the [[bully pulpit]] to carry his vision to the public and build support for his agenda. He speaks here to a l… | /tr/presidency/bully-pulpit |
| /tr/people/leonard-wood | Officers of the 1st U.S. Volunteer Cavalry — the [[Rough Riders]] — that Colonel Wood raised and led with Lieutenant Colonel Roosevelt, Tampa, 1898. (Libra… | /tr/rise-to-power/san-juan-hill |
| /tr/family/children | The Roosevelt Family of [[Sagamore Hill]] by Hermann Hagedorn (1954) | /tr/rise-to-power/sagamore-hill |
| /tr | January 6, 1919, at [[Sagamore Hill]] | /tr/rise-to-power/sagamore-hill |
| /tr/christmas | In 1913, on the journey that would take him down the [[River of Doubt]], he reached Corumbá, Brazil, on Christmas Eve. "Christmas Day saw us making our way stead… | /tr/post-presidency/river-of-doubt |
| /tr/thanksgiving | …was in Chile on a speaking tour of South America, the trip that led to his descent of the [[River of Doubt]]. Edith had started for home from Santiago the day before Thanksgiving, while T.R. went to… | /tr/post-presidency/river-of-doubt |
| /tr/quotes/family | The [[Roosevelt family]] gathered at Sagamore Hill in Oyster Bay, New York, in August 1907 (Library of Congress). | /tr/family |
| /tr/homes-and-places/sagamore-hill | … Roosevelt family at Sagamore Hill in 1903: Theodore and Edith with their children Alice, [[Ted Jr]]., Kermit, Ethel, Archie and Quentin. (Harvard College Library) | /tr/people/ted-jr |
| /tr/timeline | Theodore and [[Edith Roosevelt]]’s first child, Theodore Jr. “Ted,” was born at the family home at Sagamore Hill in Oyster… | /tr/rise-to-power/edith-roosevelt |
| /tr/teddy-nickname | How much do you know about [[Theodore Roosevelt's early life]]? | /tr/early-life |
| /tr/early-life/family-travels | …amid at Giza, photographed by Felix Bonfils in the 1870s, the kind of ancient wonders the [[Roosevelt family]] beheld in Egypt. (Museo Egizio, Turin) | /tr/family |
| /tr/tr-importance | …to organize a volunteer cavalry regiment. He was second-in-command, serving under Colonel [[Leonard Wood]]. Officially known as the 1st U.S. Volunteer Cavalry, the unit became famous under a more … | /tr/people/leonard-wood |

### Pages nothing links to
| Page | Title | Impr. |
|---|---|---|
| /tr/tr-importance | WHY IS THEODORE ROOSEVELT IMPORTANT? | 42616 |
| /tr/pre-presidency-political-accomplishments | WHAT WERE THEODORE ROOSEVELT’S FIVE SIGNIFICANT ACCOMPLISHMENTS PRIOR TO BECOMING PRESIDENT? | 33162 |
| /tr/10-myths-teddy-bear | TOP 10 MYTHS ABOUT THEODORE ROOSEVELT + THE INVENTION OF THE TEDDY BEAR | 18600 |
| /tr/fake-quotes | DID TR REALLY SAY THAT? | 9516 |
| /programs | Programs | 8633 |
| /research/books-by-roosevelt | TR's Published Books | 6821 |
| /join-us | Join Us | 6407 |
| /tr/tr-save-the-bison | DID THEODORE ROOSEVELT SAVE THE BISON? | 4249 |
| /tr/5-big-adventures | TR’S FIVE BIG POST-PRESIDENTIAL ADVENTURES | 4121 |
| /research/archives | Archives | 2324 |
| /visit/medora/history | History of Medora | 2113 |
| /research/family-tree | Theodore Roosevelt Family Tree / Theodore Roosevelt Presidential Library | 1838 |
| /visit/teddy-trail | The Teddy Trail | 831 |
| /visit/exhibits/artificial-intelligence | Artificial Intelligence and Responsible Stewardship | 499 |
| /vote | Step Into the Arena | 475 |
| /tr/badlands/timeline | The Badlands Years: 1883–1887 Timeline | 441 |
| /visit/weather | Weather | 388 |
| /events/teddycon | Theodore Roosevelt Convention (#TeddyCon) | 375 |
| /digital-guide | Free Digital Guide | 264 |
| /alexander-hamilton-speaks | Alexander Hamilton Speaks | 148 |
| /support/heritage-society | The TRPL HERITAGE SOCIETY | 122 |
| /next-250 | To the Next 250 | 116 |
| /visit/groups | Group Reservations | 103 |
| /impact |  | 69 |
| /visit/groups/field-trips | Field Trips | 58 |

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
| martha "mittie" bulloch roosevelt | /tr/early-life/mother, /tr/people/mittie |
| ten facts | /tr/rise-to-power/ten-facts, /tr/badlands/ten-facts, /tr/early-life/ten-facts |
| 7-day trip | /visit/itineraries/7-day-bismarck-rapid-city, /visit/itineraries/7-day-billings-bismarck |
| teaching theodore roosevelt | /tr/for-educators/middle-school, /tr/for-educators/high-school, /tr/for-educators/elementary |

### Broken links to other websites (fix on the page; /video/ ones come from YouTube descriptions)
| Link | Status | On pages | Video page |
|---|---|---|---|
| https://www.rizzolibookstore.com/product/room-60-years-front-lines-history | 456 | /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/gallery-david-hume-kennerly, /visit/exhibits/kennerly | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/complex-legacy | 404 | /tr/complex-legacy/equestrian-statue, /tr/complex-legacy/eugenics, /tr/complex-legacy/eugenics, /tr/complex-legacy/race, /tr/complex-legacy/race | False |
| https://www.theodorerooseveltcenter.org/subject/conservation | 404 | /tr/conservation/by-the-numbers, /tr/conservation/by-the-numbers.html, /tr/conservation/quotes, /tr/conservation/quotes.html | False |
| https://npshistory.com/publications/whho/clr.pdf | – | /tr/people/edith-roosevelt/colonial-gardens, /tr/people/edith-roosevelt/white-house-renovation | False |
| https://www.theodorerooseveltcenter.org/digital-library/resource-type/diary | 404 | /tr/new-york-politics/double-tragedy, /tr/people/bill-sewall | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/foreign-policy | 404 | /tr/complex-legacy/imperialism, /tr/presidency/panama-canal | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/homes-and-places | 404 | /tr/homes-and-places/birthplace, /tr/homes-and-places/sagamore-hill | False |
| https://www.theodorerooseveltcenter.org/subject/progressivism | 404 | /tr/complex-legacy/eugenics, /tr/complex-legacy/eugenics | False |
| https://www.theodorerooseveltcenter.org/subject/race-and-ethnicity | 404 | /tr/complex-legacy/race, /tr/complex-legacy/race | False |
| https://www.theodorerooseveltcenter.org/theodore-roosevelt-encyclopedia/roosevelt-sons-world-war-i | 404 | /tr/people/quentin, /tr/post-presidency/world-war-i | False |
| https://abcnews.go.com/US/wireStory/reconstructed-road-opens-grand-views-theodore-roosevelt-national-127851476 | 404 | /press/clips | False |
| https://abcnews.go.com/US/wireStory/theodore-roosevelt-library-opening-visitors-pack-bag-north-126510433 | 404 | /press/clips | False |
| https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Ftedxfargo.us7.list-manage.com%2Ftrack%2Fclick%3Fu%3D42126281e0ac794ca800574d6%26id%3Df7ebdfb4ff%26e%3D1462c24ed9&data=05%7C02%7C%7C35bcbf6698764ab622a208dcb6cfbeee%7Cc3f9fd833dac4d1ea4c3573c4fcf9600%7C0%7C0%7C638586250598216425%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=nXcwCuy9%2FDCyUR0Q0K6LYfUovy2c365RPeUeFVqxr8c%3D&reserved=0 | 404 | /node/30 | False |
| https://nationaltoday.com/us/nd/medora-nd/news/2026/04/01/theodore-roosevelt-presidential-library-nears-completion/ | 404 | /press/clips | False |
| https://www.am1100theflag.com/show-episodes/74671-the-steve-hallstrom-show-episode-174-trump-is-selling-bibles-but-should-he-be | 404 | /press/clips | False |
| https://www.argusleader.com/story/news/2025/07/09/theodore-roosevelt-presidential-library-expected-to-open-in-july-2026/84505352007/ | 402 | /press/clips | False |
| https://www.fargomoorhead.org/teddy-roosevelt-trail/ | 404 | /visit/teddy-trail | False |
| https://www.kvrr.com/2024/08/14/gov-burgum-marks-a-significant-milestone-for-theodore-roosevelt-presidential-library/ | 404 | /press/clips | False |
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
| https://www.theodorerooseveltcenter.org/about/theodore-roosevelt-center | 404 | /tr/complex-legacy/equestrian-statue | False |
| https://www.theodorerooseveltcenter.org/digital-library/o299999 | 404 | /tr/presidency/panama-canal | False |
| https://www.theodorerooseveltcenter.org/digital-library/resource-type/photograph | 404 | /tr/people/candido-rondon | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/americas/panama | 404 | /tr/presidency/panama-canal | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/capitalism-and-labor/interstate-commerce | 404 | /tr/presidency/railroad-regulation | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/capitalism-and-labor/pure-food-drug-act | 404 | /tr/presidency/food-and-drug | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/culture-and-society/the-strenuous-life | 404 | /tr/presidency/strenuous-life-in-office | False |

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
Checkout completion – (prior –); store visitors who buy 10% (prior 17%); ticket page to store 32%. Steps the store doesn't report: view_item, add_to_cart, begin_checkout, add_payment_info.

Store frustration signals (last 3 days, Clarity): dead clicks 5.2% of sessions, rage clicks 0.1%, quick backs 5.2%, scroll depth 32.0%.

| Store page | Dead % | Rage % | Quick back % | Scroll % |
|---|---|---|---|---|
| visit/itineraries/north-on-29 | 0 | 0 | 0 | 19 |
| visit/national-park | 100 | 0 | 0 | 21 |
| visit/itineraries/chicago-badlands | 0 | 0 | 0 | 6 |
| tickets | 0 | 0 | 0 | 48 |
| private-events/inquiry | 0 | 0 | 0 | 72.7 |
| membership/detail | 0 | 0 | 0 | 94.1 |
| visit/itineraries/presidential-libraries | 0 | 0 | 0 | 8 |
| orders/tickets | 60 | 0 | 60 | 76.5 |
| / | 0 | 0 | 0 | 16 |
| checkout/confirm | 0 | 0 | 14.3 | 100 |
| tr/family/family-tree | 16.7 | 0 | 0 | 53.7 |
| membership/join | 0 | 0 | 0 | 70 |
| holidaytrees | 0 | 0 | 0 | 2 |
| visit/itineraries/3-days-medora | 0 | 0 | 0 | 76 |
| calendar/special-event/elkhorn-evenings | 0 | 0 | 0 | 37 |
| tr/homes-and-places/birthplace | 100 | 0 | 0 | 85 |
| holiday-2026 | 0 | 0 | 0 | 31 |
| calendar | 50 | 0 | 0 | 88.3 |
| checkout/process | 0 | 0 | 50 | 74 |
| about/press/press-releases/theodore-roosevelts-groundbreaking-firsts-and-feats-celebration | 0 | 0 | 0 | 49 |
| video/view/qrwdZmqFO5A | 0 | 0 | 0 | 61 |
| visit/itineraries/roosevelt-triangle | 0 | 0 | 0 | 55 |
| tr/people | 0 | 0 | 100 | 15 |
| orders/forms | 0 | 0 | 0 | 100 |
| calendar/daily-activity/room-sixty-years-front-lines-history | 0 | 0 | 100 | 36 |
| quiz/pets | 0 | 0 | 0 | 100 |
| visit | 0 | 0 | 0 | 12 |
| tr/pre-presidency-political-accomplishments | 0 | 0 | 0 | 15 |
| tr/people/william-howard-taft | 0 | 0 | 0 | 30 |
| tr | 0 | 0 | 0 | 62.5 |
| calendar/specialty-tour | 0 | 0 | 0 | 88 |
| tr/presidency/square-deal | 25 | 0 | 0 | 34 |
| tr/presidency/trust-busting | 0 | 0 | 10 | 42.1 |
| tr/presidency/white-house-workers | 0 | 0 | 0 | 7 |
| tr/fake-quotes | 33.3 | 0 | 0 | 63.3 |
| calendar/special-event/visit-santa-claus | 0 | 0 | 0 | 97 |
| project | 0 | 0 | 0 | 10 |
| visit/biking | 0 | 0 | 0 | 4 |
| volunteer | 0 | 0 | 100 | 100 |
| visit/itineraries | 0 | 0 | 0 | 4 |
| visit/medora | 0 | 0 | 0 | 9 |
| visit/hours | 20 | 0 | 20 | 64.4 |
| orders/calendar | 0 | 0 | 50 | 67.8 |
| tr/tr-mount-rushmore | 0 | 0 | 0 | 38.5 |
| support | 0 | 0 | 0 | 11.3 |
| visit/stargazing | 0 | 0 | 0 | 19 |
| visit/planner | 0 | 0 | 0 | 98 |
| research | 0 | 0 | 0 | 99 |
| tr/speeches/man-in-the-arena | 16.3 | 2 | 6.1 | 44.1 |
| visit/itineraries/dinosaurs | 0 | 0 | 0 | 19 |
| next-250 | 0 | 0 | 0 | 26 |
| visit/lodging | 0 | 0 | 0 | 100 |
| events/detail | 0 | 0 | 0 | 100 |
| visit/faq | 0 | 0 | 16.7 | 69 |
| video/view/gPqE13bB8YI | 0 | 0 | 100 | 33.5 |
| staff-members/dan-muus | 0 | 0 | 0 | 83.5 |
| video/view/FH2iglgaMZE | 0 | 0 | 0 | 57 |
| tr/presidency/indian-policy | 0 | 0 | 0 | 26 |
| calendar/special-event/butchery-workshop | 0 | 0 | 0 | 96 |
| tr/post-presidency/man-in-the-arena | 0 | 0 | 0 | 28 |
| tr/early-life/mother | 50 | 0 | 0 | 86 |
| tr/presidency/great-white-fleet | 0 | 0 | 0 | 57 |
| tr/presidency/foreign-policy | 100 | 0 | 0 | 69.7 |
| staff-members/clark-crowley-bunyard | 0 | 0 | 0 | 100 |
| about/press | 0 | 0 | 0 | 17 |
| membership/profile | 50 | 0 | 50 | 100 |
| visit/groups/field-trips | 0 | 0 | 0 | 59.8 |
| visit/one-medora | 0 | 0 | 100 | 99 |
| visit/itineraries/sturgis-medora | 0 | 0 | 0 | 6 |
| tr/early-life | 33.3 | 0 | 0 | 42 |
| podcast/good-citizen/laurie-leshin | 0 | 0 | 0 | 12 |
| visit/faq/tickets | 50 | 0 | 50 | 91 |
| tr/family/children | 0 | 0 | 0 | 71 |
| tr/complex-legacy/imperialism | 100 | 0 | 0 | 20.5 |
| video/view/-mcN1M3ZEps | 0 | 0 | 33.3 | 79.5 |
| search | 0 | 0 | 0 | 76 |
| video/view/PV7mK0ZKoUk | 0 | 0 | 0 | 21.5 |
| teach-tr | 0 | 0 | 0 | 7 |
| visit/stargazing/northern-lights | 0 | 0 | 0 | 38.5 |
| video/view/lPnE-bKve_U | 0 | 0 | 0 | 84 |
| tr/presidency | 0 | 0 | 0 | 6 |
| tr/tr-save-the-bison | 0 | 0 | 0 | 100 |
| tr/kids-timeline | 0 | 0 | 0 | 71 |
| tr/homes-and-places/tr-national-park | 0 | 0 | 0 | 14 |
| staff-members/cj-von-buchwald-wright | 0 | 0 | 0 | 65 |
| about/foundation | 0 | 0 | 0 | 99 |
| tr/new-york-politics/convention-1884 | 0 | 0 | 0 | 96 |
| podcast/good-citizen | 0 | 0 | 0 | 27 |
| tr/presidency/second-term | 0 | 0 | 0 | 15 |
| tr/badlands/medora | 0 | 0 | 0 | 21 |
| tr/complex-legacy/equestrian-statue | 0 | 0 | 0 | 33 |
| quiz/conservation | 0 | 0 | 0 | 100 |
| tr/presidency/conservation/john-muir | 0 | 0 | 0 | 81 |
| membership | 0 | 0 | 0 | 10 |
| staff-members/jenn-carroll | 0 | 0 | 0 | 54 |
| about/trustees/vaughn-williams | 0 | 0 | 0 | 73 |
| video/view/bQzcRqWLR_8 | 0 | 0 | 100 | 38.5 |
| video/view/Lz1yKz3qN7I | 0 | 0 | 0 | 53 |
| tr/rise-to-power/edith-roosevelt | 0 | 0 | 0 | 90 |
| contact | 16.7 | 0 | 0 | 66.5 |
| tr/presidency-timeline | 0 | 0 | 0 | 2 |
| visit/itineraries/weekend-drives | 0 | 0 | 0 | 8 |
| tr/badlands | 0 | 0 | 0 | 13 |
| tr/presidency/elections | 50 | 0 | 0 | 61.5 |
| about/trustees/dick-boyce | 0 | 0 | 0 | 97 |
| tr/quotes | 37.5 | 0 | 12.5 | 74 |
| staff-members | 0 | 0 | 50 | 100 |
| tr/quotes/citizenship | 25 | 0 | 0 | 50.2 |
| tr/presidency/roosevelt-corollary | 10 | 0 | 0 | 43.5 |
| tr/badlands/first-trip | 0 | 0 | 0 | 32.5 |
| visit/exhibits/artificial-intelligence | 0 | 0 | 100 | 100 |
| tr/early-life/family-travels | 0 | 0 | 0 | 24 |
| tr/family/fdr-connection | 0 | 0 | 0 | 33.5 |
| calendar/daily-activity/family-crafting-time | 0 | 0 | 0 | 93 |
| visit/itineraries/13-day-denver-wyoming | 0 | 0 | 0 | 4 |
| bullet-speech | 0 | 0 | 40 | 70.2 |
| visit/tours | 0 | 0 | 0 | 98 |
| visit/faq/during-your-visit | 0 | 0 | 0 | 51 |
| video/view/W9sq8PuGQVo | 0 | 0 | 0 | 69.2 |
| visit/lodging/availability | 0 | 0 | 0 | 11 |
| about/trustees | 0 | 0 | 0 | 48 |
| tr/rise-to-power/buffalo-soldiers | 0 | 0 | 0 | 83 |
| visit/directions | 0 | 0 | 10 | 20.8 |
| about/mission | 0 | 0 | 0 | 31 |
| visit/medora-traditions | 0 | 0 | 100 | 79 |
| research/network | 0 | 0 | 0 | 100 |
| tr/presidency/panama-canal | 28.6 | 0 | 0 | 31.6 |
| tr/quotes/strenuous-life | 28.6 | 0 | 0 | 20.6 |
| membership/renew | 0 | 0 | 0 | 89.4 |
| tr/legacy/mount-rushmore | 0 | 0 | 0 | 23 |
| about/press/press-releases/ed-schafer-theodore-roosevelt-presidential-library-would-influence-world | 0 | 0 | 0 | 95 |
| tr/complex-legacy/native-americans | 0 | 0 | 0 | 10 |
| tr/rise-to-power/rough-riders/who-were-they | 100 | 0 | 0 | 89 |
| tr/new-york-politics/alice-lee | 0 | 0 | 0 | 88 |
| visit/eat | 0 | 0 | 0 | 33.7 |
| tr/people/quanah-parker | 0 | 0 | 0 | 19 |
| tr/presidency/executive-actions | 0 | 0 | 0 | 13 |
| tr/presidency/ten-facts | 0 | 0 | 0 | 33.5 |
| tr/conservation | 0 | 0 | 0 | 47 |
| private-events | 0 | 0 | 33.3 | 57.3 |
| tr/strenuous-life | 0 | 0 | 0 | 48 |
| tr/new-york-politics/assembly | 0 | 0 | 0 | 34 |
| membership/neighbor | 0 | 0 | 0 | 60 |
| tr/presidency/brownsville | 0 | 0 | 0 | 13 |
| about/trustees/gretchen-stenehjem | 0 | 0 | 0 | 100 |
| visit/faq/accessibility | 0 | 0 | 0 | 100 |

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
