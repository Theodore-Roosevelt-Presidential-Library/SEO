# trlibrary.com search & AI visibility digest
Generated 2026-12-11T13:28:03+00:00 from https://seo.labs.trlibrary.com. Full data: see 'Raw data' at the end.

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
51 tasks (2 search, 23 audit, 6 internal links, 18 structured data, 2 AI visibility); 12 with FiveJars or blocked. Ranked by severity x the Google audience of the pages involved. Full lists, every page, and step-by-step Drupal recipes: https://seo.labs.trlibrary.com/data/work_queue.json

### This week's moves
1. **Broken internal addresses: add 301 redirects** (`links:broken`): high priority; pages involved get 856 Google impressions (28 days). Start with: /orders/613/tickets; /orders/613/calendar; /events/613/detail/6a04cbc9b396e88c8b5609dd.
2. **The Theodore Roosevelt entity has 2 values to fix** (`schema:sitewide:tr_entity_values`): medium priority; affects the whole site. Start with: Every /tr page repeats this entity, so a wrong or missing value repeats on all of them. alternateName lacks “Teddy Roosevelt” · award holds several honors in one string; list each one separately.
3. **Pages ranking well that people skip: rewrite title and description** (`search:low_ctr`): medium priority; pages involved get 1,467,899 Google impressions (28 days). Start with: /tr/presidency/brownsville; /tr/family/family-tree; /tr/presidency/roosevelt-corollary.

### What else we checked (and why it can wait)
- Restaurant and store hours are listed as the museum's hours (`schema:sitewide:mixed_hours`): FiveJars work; send as a ticket
- Same topic on two pages (merge or differentiate) (`links:duplicate_topics`): needs a decision first (merge or archive)
- Strengthen pages ranking just off the top for searches people make (`search:striking_distance`): same area as a move this week (search); next in line
- Add internal links where pages already mention each other (`links:add`): same area as a move this week (internal links); next in line
- Pages nothing links to (`links:orphans`): same area as a move this week (internal links); next in line
- Searches AI assistants run where trlibrary.com isn't on page one (`ai:searches_we_miss`): smaller reach (0 Google impressions vs 856 for this week's moves)
- No H1 heading (`audit:h1_missing`): smaller reach (58,471 Google impressions vs 856 for this week's moves)
- Get onto pages AI cites that leave the Library out (`ai:ask_to_be_added`): smaller reach (0 Google impressions vs 856 for this week's moves)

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
| 7 | Add internal links where pages already mention each other | internal links | TRPL | 573 | to do | links:add |
| 8 | Pages nothing links to | internal links | TRPL | 41 | to do | links:orphans |
| 9 | Searches AI assistants run where trlibrary.com isn't on page one | ai visibility | TRPL | 26 | to do | ai:searches_we_miss |
| 10 | No H1 heading | audit | TRPL | 29 | to do | audit:h1_missing |
| 11 | Get onto pages AI cites that leave the Library out | ai visibility | TRPL | 4 | to do | ai:ask_to_be_added |
| 12 | Same title as another page | audit | TRPL | 32 | to do | audit:title_duplicate |
| 13 | TR history section pages: add Article / CollectionPage markup (template, all pages at once) | structured data | FiveJars | 1 | to do | schema:tr_hubs |
| 14 | Turn on IndexNow so Bing and Copilot see changes within hours | audit | FiveJars | 1 | to do | setup:indexnow |
| 15 | Missing Open Graph tags | audit | TRPL | 10 | to do | audit:og_missing |
| 16 | Same title as another page (Video pages: fix once in the video template) | audit | FiveJars | 32 | to do | audit:title_duplicate:template |
| 17 | The live llms.txt has drifted from the site: 24 pages to add | structured data | TRPL | 1 | to do | schema:sitewide:llms_drift |
| 18 | 251 articles use the site logo as their Article image | structured data | FiveJars | 1 | to do | schema:sitewide:article_image |
| 19 | Links that go through a redirect | internal links | TRPL | 73 | to do | links:via_redirect |
| 20 | Sitemap lists a /node/ URL instead of a readable path | audit | TRPL | 35 | to do | audit:unaliased_url |
| 21 | No meta description (Video pages: fix once in the video template) | audit | FiveJars | 17 | to do | audit:meta_missing:template |
| 22 | Missing Open Graph tags (Video pages: fix once in the video template) | audit | FiveJars | 17 | to do | audit:og_missing:template |
| 23 | Related pages that don't link to each other | internal links | TRPL | 27 | to do | links:related |
| 24 | Heading levels skip (e.g. H2 straight to H4) | audit | TRPL | 152 | to do | audit:heading_skip |
| 25 | No meta description | audit | TRPL | 9 | to do | audit:meta_missing |
| 26 | Title over 60 characters, not counting the site-name suffix | audit | TRPL | 93 | to do | audit:title_too_long |
| 27 | More than 4 clicks from the homepage | audit | TRPL | 140 | to do | audit:deep_page |
| 28 | Same meta description as another page | audit | TRPL | 45 | to do | audit:meta_duplicate |
| 29 | Title under 15 characters, not counting the site-name suffix | audit | TRPL | 139 | to do | audit:title_too_short |
| 30 | Under 150 words of body text | audit | TRPL | 240 | to do | audit:thin_content |

### Task details (TRPL can do these now)
**1. Broken internal addresses: add 301 redirects** (`links:broken`, 8 items)
- How: Configuration > Search and metadata > URL redirects > Add redirect: From = broken path, To = target, 301. If Drupal warns the path looks valid, submit again. Bulk: import redirects.csv. Also fix the link on the source page when the target is known.
- Done when: The old address returns 301 to the target
  - `/orders/613/tickets`, 381 impr., -> https://access.trlibrary.com/orders/613/tickets (high)
  - `/orders/613/calendar`, 50 impr., -> https://access.trlibrary.com/orders/613/calendar (high)
  - `/events/613/detail/6a04cbc9b396e88c8b5609dd`, -> https://access.trlibrary.com/events/613/detail/6a04cbc9b396e88c8b5609dd (high)
  - `/auth/613/members`, 38 impr., -> https://access.trlibrary.com/auth/613/members (high)
  - `/about/trustees/edward-okeefe`, 278 impr., -> /podcast/good-citizen/edward-okeefe (high)
  - `/events/613/detail/6a4a8cb76c7bf23066004d67`, -> https://access.trlibrary.com/events/613/detail/6a4a8cb76c7bf23066004d67 (high)
  - `/place/land/badlands`, -> /quiz/badlands (medium)
  - `/membership/613/join`, 109 impr., -> /membership (low)

**3. The Theodore Roosevelt entity has 2 values to fix** (`schema:sitewide:tr_entity_values`, 1 items)
- How: Edit the meta tags of the “Who was TR” hub page (Schema.org Person). The values are set once there and FiveJars' code prints them on every /tr page. Check names and dates against the Historical Accuracy Standard before saving.
- Done when: The issue no longer appears in schema.json after the next weekly run

**4. Pages ranking well that people skip: rewrite title and description** (`search:low_ctr`, 20 items)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: Click-through rate rises at the same position (change log before/after)
  - `/tr/presidency/brownsville`, 253,691 impr.
  - `/tr/family/family-tree`, 118,413 impr.
  - `/tr/presidency/roosevelt-corollary`, 107,806 impr.
  - `/tr/family/fdr-connection`, 85,102 impr.
  - `/tr/tr-mount-rushmore`, 242,055 impr.
  - `/tr/presidency/square-deal`, 86,139 impr.
  - `/tr/presidency/bully-pulpit`, 66,609 impr.
  - `/tr/presidency/trust-busting`, 63,009 impr.
  - ...and 12 more in work_queue.json

**5. Same topic on two pages (merge or differentiate)** (`links:duplicate_topics`, 20 items)
- How: Two pages compete for one subject. Pick the stronger page (clicks, depth), move anything unique onto it, then archive the other and add a 301 from its alias and /node/NID. Get approval first; draft before publishing.
- Done when: One page per topic; the other 301s to it
  - `/tr/tr-mount-rushmore`, 232,258 impr., mount rushmore: /tr/tr-mount-rushmore vs /tr/legacy/mount-rushmore
  - `/tr/rise-to-power/san-juan-hill`, 41,716 impr., rough riders: /tr/rise-to-power/san-juan-hill vs /tr/rise-to-power/rough-riders
  - `/tr/people/booker-t-washington`, 28,244 impr., booker t washington: /tr/people/booker-t-washington vs /tr/presidency/booker-t-washington
  - `/tr/people/alice-longworth`, 26,183 impr., alice roosevelt longworth: /tr/people/alice-longworth vs /tr/people/alice-longworth/complex-legacy
  - `/tr/rise-to-power/sagamore-hill`, 22,293 impr., sagamore hill: /tr/rise-to-power/sagamore-hill vs /tr/homes-and-places/sagamore-hill
  - `/tr/quotes/misquotes`, 15,571 impr., common misquotes: /tr/quotes/misquotes vs /tr/myths/misquotes
  - `/tr/new-york-politics/alice-lee`, 13,198 impr., alice hathaway lee roosevelt: /tr/new-york-politics/alice-lee vs /tr/people/alice-lee
  - `/tr/new-york-politics/alice-lee`, 13,198 impr., alice lee: /tr/new-york-politics/alice-lee vs /tr/people/alice-lee
  - ...and 12 more in work_queue.json

**6. Strengthen pages ranking just off the top for searches people make** (`search:striking_distance`, 30 items)
- How: Open the page and make it the best answer to that exact search: use the search's words in the title or a heading, answer it plainly in the first paragraph, add the specifics people want (facts already on the site), and link to it from 2-3 related pages. Don't rewrite a page that already ranks in the top 3 for its main search.
- Done when: Average position for the search improves over the next 4 weeks (change log before/after)
  - `/tr/presidency/bully-pulpit`, 31,627 impr., "bully pulpit" #4.0, move up from #4 to about #3, upside ~3425 clicks/28d
  - `/tr/family`, 38,896 impr., "roosevelt family" #6.9, move up from #7 to about #5, upside ~2334 clicks/28d
  - `/tr/post-presidency/river-of-doubt`, 27,397 impr., "roosevelt river" #9.0, move up from #9 to about #5, upside ~1644 clicks/28d
  - `/tr/tr-mount-rushmore`, 46,251 impr., "mount rushmore" #11.5, move up from #12 to about #8, upside ~1378 clicks/28d
  - `/tr/people/quentin`, 22,361 impr., "quentin roosevelt" #9.7, move up from #10 to about #5, upside ~1335 clicks/28d
  - `/tr/tr-mount-rushmore`, 10,880 impr., "mount rushmore presidents" #4.3, move up from #4 to about #3, upside ~1170 clicks/28d
  - `/tr/speeches/man-in-the-arena`, 12,955 impr., "the man in the arena" #4.7, move up from #5 to about #3, upside ~1117 clicks/28d
  - `/tr/speeches/man-in-the-arena`, 11,276 impr., "man in the arena" #5.7, move up from #6 to about #3, upside ~1063 clicks/28d
  - ...and 22 more in work_queue.json

**7. Add internal links where pages already mention each other** (`links:add`, 573 items)
- How: Open the source page's Layout. Edit the text block that contains the context sentence and turn the [[bracketed]] words into a link to the target path (relative, e.g. /tr/tr-shot). Don't write new sentences just to hold a link. Save the block, then Save layout.
- Done when: The link appears on the source page; the target's links-in count rises next week
  - `/tr/timeline`, 50,763 impr., [[Pure Food and Drug Act]] -> /tr/presidency/food-and-drug; [[Roosevelt family]] -> /tr/family; [[River of Doubt]] -> /tr/post-presidency/river-of-doubt
  - `/visit/exhibits/main`, 6,458 impr., [[Pure Food and Drug Act]] -> /tr/presidency/food-and-drug; [[Roosevelt family]] -> /tr/family; [[River of Doubt]] -> /tr/post-presidency/river-of-doubt
  - `/tr`, 10,917 impr., [[Booker T. Washington]] -> /tr/people/booker-t-washington; [[Ted Jr]] -> /tr/people/ted-jr; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill
  - `/tr/presidency/white-house-family`, 2,355 impr., [[Quentin Roosevelt]] -> /tr/people/quentin; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Edith Roosevelt]] -> /tr/rise-to-power/edith-roosevelt
  - `/tr/thanksgiving`, 1,893 impr., [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Pine Knot]] -> /tr/homes-and-places/pine-knot; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill
  - `/podcast/good-citizen/edward-okeefe`, 366 impr., [[rough riders]] -> /tr/rise-to-power/san-juan-hill; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[executive power]] -> /tr/presidency/executive-power
  - `/tr/tr-importance`, 43,352 impr., [[Pure Food and Drug Act]] -> /tr/presidency/food-and-drug; [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill; [[Leonard Wood]] -> /tr/people/leonard-wood
  - `/tr/birthday`, 3,264 impr., [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Alice Hathaway Lee]] -> /tr/new-york-politics/alice-lee; [[Governor of New York]] -> /tr/rise-to-power/governor
  - ...and 258 more in work_queue.json

**8. Pages nothing links to** (`links:orphans`, 41 items)
- How: Add 2-3 links to this page from the pages listed under 'link from' (each has the sentence and words to link).
- Done when: At least two pages link in
  - `/tr/tr-importance`, 42,154 impr.
  - `/tr/pre-presidency-political-accomplishments`, 34,595 impr.
  - `/tr/10-myths-teddy-bear`, 19,132 impr.
  - `/tr/fake-quotes`, 13,450 impr.
  - `/programs`, 9,169 impr.
  - `/join-us`, 7,022 impr.
  - `/research/books-by-roosevelt`, 6,288 impr.
  - `/tr/tr-save-the-bison`, 4,523 impr.
  - ...and 33 more in work_queue.json

**9. Searches AI assistants run where trlibrary.com isn't on page one** (`ai:searches_we_miss`, 26 items)
- How: These are the searches the assistants ran before answering a question where they left the Library out. Find the trlibrary.com page that should answer each one (or note that none does). Strengthen that page for the search: say it in the title or a heading and answer it in the first paragraph, with facts already on the site. If no page fits, propose one.
- Done when: trlibrary.com ranks top 10 for the search (Search Console) and the next AI run cites it
  - `Dwight D. Eisenhower Presidential Library Museum Abilene official site`, run by ChatGPT; we rank nowhere
  - `Enchanted Highway Regent North Dakota sculptures information`, run by ChatGPT; we rank nowhere
  - `Fort Buford State Historic Site location and info North Dakota`, run by ChatGPT; we rank nowhere
  - `Fort Union Trading Post National Historic Site location and info`, run by ChatGPT; we rank nowhere
  - `Franklin D. Roosevelt Presidential Library and Museum Hyde Park official site`, run by ChatGPT; we rank nowhere
  - `George W. Bush Presidential Center official site Dallas`, run by ChatGPT; we rank nowhere
  - `Harry S. Truman Presidential Library and Museum official site Independence Missouri`, run by ChatGPT; we rank nowhere
  - `Jimmy Carter Presidential Library and Museum Atlanta official site`, run by ChatGPT; we rank nowhere
  - ...and 18 more in work_queue.json

**10. No H1 heading** (`audit:h1_missing`, 29 pages)
- How: Open the page's Layout (/node/NID/layout). Make sure the top section shows the page title block (Content fields > Title), which renders as the H1; or change the first heading in the top text block to Heading 1. Save layout.
- Done when: Exactly one H1
  - `/tr/presidency/executive-actions/action`, 40,591 impr., no H1
  - `/tr/presidency/executive-actions/story`, 15,219 impr., no H1
  - `/research/family-tree`, 970 impr., no H1
  - `/grand-opening/photos/july4`, 444 impr., no H1
  - `/visit/maps/campus`, 432 impr., no H1
  - `/grand-opening/photos/july3`, 117 impr., no H1
  - `/membership/neighbor`, 116 impr., no H1
  - `/grand-opening/photos/july2`, 80 impr., no H1
  - ...and 21 more in work_queue.json

**11. Get onto pages AI cites that leave the Library out** (`ai:ask_to_be_added`, 4 items)
- How: Read the page. If it's a list of things to do or a travel guide that names nearby attractions, find the author or the update/contact link and ask to be added, with a two-sentence blurb (what the Library is, why it's worth the stop, about 3 1/2 hours) and a photo. Draft the note for approval; nothing goes out without it.
- Done when: The page names the Library (next weekly run re-reads it)
  - `https://medorand.org/theodore-roosevelt-national-park`, other, cited in 1 answers; names Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Chateau de Mores
  - `https://mdhta.com/trails/maah-daah-hey`, other, cited in 1 answers; names Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Chateau de Mores
  - `https://www.fdrlibrary.org`, other, cited in 1 answers; names other places
  - `https://lbjlibrary.org`, other, cited in 1 answers; names other places

**12. Same title as another page** (`audit:title_duplicate`, 32 pages)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: No other page has the same title
  - `/visit/exhibits/kennerly`, 11,419 impr., title "In the Room: David Hume Kennerly Photo Exhibition" (49 chars), same as /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf
  - `/project/native-plant-project`, 545 impr., title "Native Plant Project" (20 chars), same as /video/view/1SqdaUrbU7U
  - `/events/teddycon`, 410 impr., title "Theodore Roosevelt Convention (#TeddyCon)" (41 chars), same as /event/24
  - `/visit/accessibility`, 219 impr., title "Accessibility" (13 chars), same as /visit/faq/accessibility
  - `/alexander-hamilton-speaks`, 151 impr., title "Alexander Hamilton Speaks" (25 chars), same as /hamilton-speaks-the-study
  - `/node/246`, 142 impr., title "Book Talk: Candice Millard's The River of Doubt" (47 chars), same as /video/view/dRIXs_adw7U
  - `/press/clips`, 101 impr., title "In the News" (11 chars), same as /video/in-the-news
  - `/gwti-250`, 80 impr., title "From Precedent to Power: Teaching Executive Authority Through George Washington and Theodore Roosevelt" (102 chars), same as /calendar/special-event/precedent-power-teaching-executive-authority-through-george-washington-and
  - ...and 24 more in work_queue.json

**15. Missing Open Graph tags** (`audit:og_missing`, 10 pages)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: og:title and og:description are present
  - `/visit/teddy-trail`, 952 impr.
  - `/rsvp/midwinter`, 73 impr.
  - `/quiz/who-was-tr`, 43 impr.
  - `/project/how-the-library-works`, 22 impr.
  - `/birthdaycard`, 21 impr.
  - `/quiz/the-boardwalk`, 14 impr.
  - `/quiz/native-plant-project`, 8 impr.
  - `/quiz/badlands-wildlife-family`, 6 impr.
  - ...and 2 more in work_queue.json

**17. The live llms.txt has drifted from the site: 24 pages to add** (`schema:sitewide:llms_drift`, 1 items)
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

### Page jobs: everything to fix on one page, busiest pages first
| Page | Impr. | Fixes | Links to add | Markup |  |
|---|---|---|---|---|---|
| /tr/tr-mount-rushmore | 242055 | – | [[executive power]] -> /tr/presidency/executive-power | – |  |
| /tr/family/family-tree | 118413 | – | [[Quentin Roosevelt]] -> /tr/people/quentin; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Kermit Roosevelt]] -> /tr/people/kermit | – |  |
| /tr/family/fdr-connection | 85102 | – | [[Assistant Secretary of the Navy]] -> /tr/rise-to-power/assistant-navy-secretary | – |  |
| /tr/presidency/bully-pulpit | 66609 | – | [[Doris Kearns Goodwin]] -> /about/trustees/doris-kearns-goodwin | – |  |
| /tr/timeline | 50763 | heading_skip | [[Pure Food and Drug Act]] -> /tr/presidency/food-and-drug; [[Roosevelt family]] -> /tr/family; [[River of Doubt]] -> /tr/post-presidency/river-of-doubt | – |  |
| /tr/family | 47750 | – | [[World War I]] -> /tr/people/ethel/world-war-i | – |  |
| /podcast/good-citizen/senator-chris-murphy | 46834 | deep_page, heading_skip, meta_duplicate | – | – |  |
| / | 46500 | title_too_long, heading_skip | [[Elkhorn Ranch]] -> /tr/badlands/elkhorn-ranch | – |  |
| /tr/presidency-timeline | 45652 | heading_skip | [[Pure Food and Drug Act]] -> /tr/presidency/food-and-drug; [[Nobel Peace Prize]] -> /tr/presidency/nobel-peace-prize | – |  |
| /tr/tr-importance | 43352 | – | [[Pure Food and Drug Act]] -> /tr/presidency/food-and-drug; [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill; [[Leonard Wood]] -> /tr/people/leonard-wood | – |  |
| /tr/presidency/executive-actions/action | 40591 | h1_missing, thin_content | – | – |  |
| /bullet-speech | 38086 | deep_page, h1_multiple | – | – |  |
| /visit | 36158 | – | [[Badlands landscape]] -> /tr/badlands/landscape | – |  |
| /tr/pre-presidency-political-accomplishments | 35533 | – | [[Naval War of 1812]] -> /tr/new-york-politics/naval-war-of-1812 | – |  |
| /tr/complex-legacy/imperialism | 31126 | title_too_long | [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill; [[Assistant Secretary of the Navy]] -> /tr/rise-to-power/assistant-navy-secretary | – |  |

### Waiting on FiveJars or blocked (already ticketed; check whether they've landed, don't re-ask)
- Sitewide markup doesn't link to the Library's Wikipedia entry (`schema:sitewide:sameas`): blocked, the per-page sameAs field is capped at 255 characters; FiveJars asked to raise it. Wikidata is in place; Wikipedia and Bluesky go back in once it's raised
- No admission information in the markup (`schema:sitewide:admission`)
- Good Citizen episodes: add PodcastEpisode markup (template, all pages at once) (`schema:podcast_episode`)
- Trip itineraries: add TouristTrip markup (template, all pages at once) (`schema:itineraries`)
- Video pages: add VideoObject markup (template, all pages at once) (`schema:videos`)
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
| audit | ok | 2026-12-07T12:34:28+00:00 | Crawled 1158 pages, health 95/100 |
| ranks | ok | 2026-12-07T12:45:46+00:00 | 45 keywords checked |
| opportunities | ok | 2026-12-11T13:27:55+00:00 | 122 striking-distance queries, 55 low-CTR pages; 4 recently changed pages held back |
| gsc | ok | 2026-12-11T13:27:55+00:00 | 24839 queries, 2654 pages (2026-11-11 to 2026-12-08); 270 changed pages tracked |
| ai_visibility | error | 2026-12-07T12:51:43+00:00 | 46 answers from ChatGPT, Gemini, Perplexity; 23 failed: Perplexity 403: {"error":{"message":"The Agent API requires paid credits. Sign-up credits and Perplexity Pro or Max subscriptions do not count. Add cr |
| tips | ok | 2026-12-07T13:21:42+00:00 | Gemini wrote tips for 8 pages |
| digest | ok | 2026-12-10T13:27:58+00:00 | llms.txt, digest.md and digest.json rebuilt |
| checkout | ok | 2026-12-11T13:28:03+00:00 | Checkout completion n/a; steps not tracked: view_item, add_to_cart, begin_checkout, add_payment_info |
| curate | ok | 2026-12-07T12:34:29+00:00 | 25 discovered keywords and 8 discovered questions tracked; 0 changes today |
| ux | ok | 2026-12-07T13:14:09+00:00 | 82 pages; PageSpeed on 79; AI task check by gemini (gemini-3.8-flash); GA4 on; Clarity off; 3 errors, e.g. PageSpeed /visit/maps: PageSpeed 500: {   "error": {     "code": 500,     "message": "Lighthouse returned error: PAGE_HUNG. Lighthouse was unable to reliably load the URL you requeste |
| links | ok | 2026-12-07T13:15:23+00:00 | 1193 pages crawled; 8 broken internal links (redirects proposed); 686 suggested links; 41 orphan pages; 27 related pairs without links |
| schema | ok | 2026-12-07T13:16:12+00:00 | 355/907 content pages have their own markup; 9 sitewide issues |
| indexnow | skipped | 2026-12-11T13:28:03+00:00 | No IndexNow key yet: see the work queue task 'Turn on IndexNow'. |

## Google Search (Search Console)
2026-11-11 to 2026-12-08 vs the prior 28 days: **36,933 clicks** (prior 41,773), 3,068,399 impressions (prior 2,799,877), CTR 1.2% (prior 1.5%), average position 5.9 (prior 5.8). Branded clicks 7177, non-branded 10223, search term hidden by Google 19533.

### Top non-branded searches (people who didn't search our name)
| Search | Clicks | Impr. | Pos. |
|---|---|---|---|
| brownsville affair | 3 | 250703 | 2.4 |
| roosevelt family | 11 | 100383 | 3.7 |
| mount rushmore | 11 | 46289 | 11.5 |
| bully pulpit | 55 | 31627 | 4 |
| chris murphy | 20 | 30750 | 11.7 |
| roosevelt river | 1 | 27590 | 9.1 |
| quentin roosevelt | 9 | 25834 | 9.8 |
| theodore roosevelt | 65 | 25637 | 5.8 |
| square deal | 109 | 23349 | 3.7 |
| sagamore hill | 1 | 22952 | 8.3 |
| mt rushmore | 5 | 21069 | 12.1 |
| roosevelt corollary | 47 | 20508 | 3.9 |
| bill kristol | 3 | 17316 | 12.2 |
| jacob riis | 123 | 16832 | 8.2 |
| susannah cahalan | 1 | 15631 | 11.2 |
| karl rove | 24 | 15307 | 6.4 |
| the man in the arena | 309 | 13076 | 4.8 |
| man in the arena | 179 | 11573 | 5.8 |
| kermit roosevelt | 25 | 11558 | 6 |
| mount rushmore presidents | 27 | 10890 | 4.3 |
| teddy roosevelt | 42 | 8942 | 9.3 |
| alice roosevelt | 40 | 8870 | 6.6 |
| booker t washington | 5 | 8869 | 11.6 |
| who is on mount rushmore | 14 | 7454 | 6.5 |
| geronimo | 10 | 7177 | 1.9 |

### Top pages
| Page | Clicks | Prior | Impr. | Pos. |
|---|---|---|---|---|
| / | 4499 | 7111 | 44217 | 5 |
| /tickets?utm_source=gbp&utm_medium=organic | 3602 | 1013 | 28483 | 3.7 |
| /tr/speeches/man-in-the-arena | 1952 | 1022 | 58345 | 4.9 |
| /tr/family/fdr-connection | 1818 | 1797 | 85102 | 3.3 |
| /tickets | 1216 | 2398 | 34055 | 3.3 |
| /tr/presidency/square-deal | 1171 | 1059 | 86139 | 3.6 |
| /tr/presidency/trust-busting | 990 | 1168 | 63009 | 3.5 |
| /visit | 617 | 1108 | 36157 | 3.6 |
| /bullet-speech | 586 | 658 | 38085 | 3.8 |
| /tr/tr-importance | 529 | 344 | 43352 | 5.1 |
| /tr/presidency/ten-facts | 523 | 520 | 13262 | 4.2 |
| /tr/people/jacob-riis | 508 | 562 | 55753 | 5.9 |
| /tr/tr-mount-rushmore | 485 | 465 | 242055 | 7.6 |
| /tr/quotes | 473 | 579 | 17880 | 4.4 |
| /tr/presidency/food-and-drug | 440 | 366 | 40745 | 4.7 |
| /tr/family/family-tree | 424 | 393 | 118413 | 4.5 |
| /tr/presidency/panama-canal | 411 | 407 | 61973 | 4.9 |
| /tr/complex-legacy/imperialism | 313 | 301 | 31126 | 5.7 |
| /tr/rise-to-power/san-juan-hill | 310 | 429 | 27071 | 4.1 |
| /tr/presidency-timeline | 293 | 327 | 45652 | 4.8 |
| /tr/pre-presidency-political-accomplishments | 285 | 460 | 35533 | 6.2 |
| /tr/presidency/bully-pulpit | 281 | 200 | 66609 | 3.9 |
| /tr/presidency/roosevelt-corollary | 280 | 380 | 107806 | 4.4 |
| /tr/fake-quotes | 275 | 340 | 13178 | 7 |
| /tr/presidency/conservation/national-parks | 274 | 213 | 16752 | 5.4 |

## Opportunities (ranked)
_Upside is sized against a realistic next step (a few places up, not #1), minus the clicks the page already gets, using a rough industry click-through curve; overlapping searches for one page aren't added twice. Use it to rank opportunities, never as a forecast, and say how the gain would happen: a new ranking, a higher position, or more clicks at the same position._

### Striking distance: ranking 4-20 with demand; strengthen the page for the exact search
| Search | Page | Pos. | Impr. | How | Upside |
|---|---|---|---|---|---|
| bully pulpit | /tr/presidency/bully-pulpit | 4 | 31627 | move up from #4 to about #3 | 3425 |
| roosevelt family | /tr/family | 6.9 | 38896 | move up from #7 to about #5 | 2334 |
| roosevelt river | /tr/post-presidency/river-of-doubt | 9 | 27397 | move up from #9 to about #5 | 1644 |
| mount rushmore | /tr/tr-mount-rushmore | 11.5 | 46251 | move up from #12 to about #8 | 1378 |
| quentin roosevelt | /tr/people/quentin | 9.7 | 22361 | move up from #10 to about #5 | 1335 |
| mount rushmore presidents | /tr/tr-mount-rushmore | 4.3 | 10880 | move up from #4 to about #3 | 1170 |
| the man in the arena | /tr/speeches/man-in-the-arena | 4.7 | 12955 | move up from #5 to about #3 | 1117 |
| man in the arena | /tr/speeches/man-in-the-arena | 5.7 | 11276 | move up from #6 to about #3 | 1063 |
| alice roosevelt | /tr/people/alice-longworth | 6.3 | 8824 | move up from #6 to about #3 | 931 |
| jacob riis | /tr/people/jacob-riis | 8.2 | 16822 | move up from #8 to about #5 | 887 |
| who is on mount rushmore | /tr/tr-mount-rushmore | 6.5 | 7452 | move up from #6 to about #3 | 806 |
| mt rushmore | /tr/tr-mount-rushmore | 12.1 | 21067 | move up from #12 to about #8 | 628 |
| alice hathaway lee roosevelt | /tr/new-york-politics/alice-lee | 5.3 | 5234 | move up from #5 to about #3 | 567 |
| whos on mount rushmore | /tr/tr-mount-rushmore | 5.8 | 4282 | move up from #6 to about #3 | 464 |
| theodore roosevelt | /tr/tr-importance | 5.6 | 4191 | move up from #6 to about #3 | 444 |

### Ranking well but skipped: rewrite title/meta description
| Page | Pos. | CTR | Typical | Upside |
|---|---|---|---|---|
| /tr/presidency/brownsville | 2.4 | 0.0% | 16.0% | 40514 |
| /tr/family/family-tree | 4.5 | 0.4% | 8.0% | 9047 |
| /tr/presidency/roosevelt-corollary | 4.4 | 0.3% | 8.0% | 8344 |
| /tr/family/fdr-connection | 3.3 | 2.1% | 11.0% | 7540 |
| /tr/tr-mount-rushmore | 7.6 | 0.2% | 3.0% | 6778 |
| /tr/presidency/square-deal | 3.6 | 1.4% | 8.0% | 5720 |
| /tr/presidency/bully-pulpit | 3.9 | 0.4% | 8.0% | 5049 |
| /tr/presidency/trust-busting | 3.5 | 1.6% | 8.0% | 4051 |
| /tr/presidency/panama-canal | 4.9 | 0.7% | 6.0% | 3309 |
| /visit/hours | 2.4 | 1.3% | 16.0% | 2980 |
| /tr/post-presidency/bull-moose/platform | 4.4 | 0.7% | 8.0% | 2498 |
| /bullet-speech | 3.8 | 1.5% | 8.0% | 2460 |
| /tr/presidency-timeline | 4.8 | 0.6% | 6.0% | 2447 |
| /project | 2.8 | 0.2% | 11.0% | 2281 |
| /visit | 3.6 | 1.7% | 8.0% | 2274 |

### Search words missing from the ranking page's title
| Search | Page | Current title | Missing | Impr. |
|---|---|---|---|---|
| mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 21067 |
| roosevelt reservation | /tr/presidency/executive-actions/action?id=proc-758 | Executive Action / Theodore Roosevelt Presidential Library | reservation | 3358 |
| john schrank | /tr/post-presidency/assassination-attempt | The Assassination Attempt: Milwaukee, October 14, 1912 / Theodore Roosevelt Presidential Library | john, schrank | 2910 |
| teddy roosevelt | /tr/tr-importance | What Was Theodore Roosevelt Known For? / Theodore Roosevelt Presidential Library | teddy | 2578 |
| who is on mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 2552 |
| when was mount rushmore built | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | was, built | 1988 |
| how did teddy roosevelt die | /tr/post-presidency/death | Death at Sagamore Hill: January 6, 1919 / Theodore Roosevelt Presidential Library | did, teddy, die | 1911 |
| 1912 election | /tr/post-presidency/bull-moose | The Bull Moose Campaign of 1912: The Third-Party Insurgency / Theodore Roosevelt Presidential Library | election | 1718 |
| how did theodore roosevelt die | /tr/post-presidency/death | Death at Sagamore Hill: January 6, 1919 / Theodore Roosevelt Presidential Library | did, die | 1357 |
| us imperialism | /tr/complex-legacy/imperialism | Theodore Roosevelt & American Imperialism: Power, Destiny, and Dominion / Theodore Roosevelt Presidential Library | us | 1332 |
| whos on mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | whos, mt | 1267 |
| when did teddy roosevelt die | /tr/timeline | Theodore Roosevelt's Life Timeline: Key Dates, 1858–1919 / Theodore Roosevelt Presidential Library | did, teddy, die | 1223 |
| mt. rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 1119 |
| president rankings | /tr/legacy/rankings | TR in Presidential Rankings: A Consistent Top Tier / Theodore Roosevelt Presidential Library | president | 997 |
| when did theodore roosevelt die | /tr/timeline | Theodore Roosevelt's Life Timeline: Key Dates, 1858–1919 / Theodore Roosevelt Presidential Library | did, die | 875 |

### Losing clicks vs prior 28 days (check seasonality first)
| Type | Search/page | Clicks | Prior | Change |
|---|---|---|---|---|
| page | /?utm_source=gbp&utm_medium=organic | 0 | 4209 | -100.0% |
| page | / | 4499 | 7111 | -36.7% |
| query | theodore roosevelt presidential library | 2894 | 4211 | -31.3% |
| page | /tickets | 1216 | 2398 | -49.3% |
| query | teddy roosevelt presidential library | 832 | 1505 | -44.7% |
| page | /tr/square-deal | 0 | 586 | -100.0% |
| page | /visit | 617 | 1108 | -44.3% |
| query | teddy roosevelt library | 957 | 1416 | -32.4% |
| query | theodore roosevelt library | 554 | 907 | -38.9% |
| page | /visit/directions | 198 | 433 | -54.3% |
| page | /tr/pre-presidency-political-accomplishments | 285 | 460 | -38.0% |
| page | /tr/tr-shot | 162 | 316 | -48.7% |
| page | /visit/hours | 262 | 398 | -34.2% |
| query | roosevelt library north dakota | 110 | 242 | -54.5% |
| query | roosevelt presidential library | 139 | 241 | -42.3% |

### Our pages competing for the same search
| Search | Impr. | Pages |
|---|---|---|
| roosevelt family | 135795 | /tr/family/family-tree (pos 3.9), /tr/family (pos 6.9), /tr/family/fdr-connection (pos 32.4) |
| kermit roosevelt | 11069 | /podcast/good-citizen/kermit-roosevelt-iii (pos 6.6), /tr/people/kermit (pos 9.7) |
| teddy roosevelt | 8846 | /tr/tr-importance (pos 8.2), /tr/pre-presidency-political-accomplishments (pos 9.9), /tr/timeline (pos 15.1), /bullet-speech (pos 3.0) |
| bamie roosevelt | 8351 | /tr/early-life/siblings (pos 7.2), /tr/people/bamie (pos 6.1), /tr/people/bamie/political-adviser (pos 8.7), /quiz/mothers-day (pos 11.2) |
| bull moose party | 6480 | /tr/post-presidency/bull-moose (pos 2.8), /tr/post-presidency/bull-moose/platform (pos 3.4) |
| teddy | 5024 | /tr/10-myths-teddy-bear (pos 10.6), /tr/teddy-nickname (pos 7.9) |
| roosevelt library | 4107 | /tickets (pos 5.2), / (pos 3.6), /visit (pos 3.3), /programs (pos 3.4) |
| theodore roosevelt presidential library photos | 3546 | /project/design (pos 4.0), / (pos 3.0), /visit/exhibits/main (pos 6.8), /visit (pos 3.6) |
| teddy roosevelt museum | 2839 | / (pos 1.4), /tickets (pos 2.1), /visit (pos 2.2), /video/view/Vf8ee-gccpc (pos 4.0) |
| man in the arena quote | 1770 | /tr/speeches/man-in-the-arena (pos 8.4), /tr/myths/misquotes (pos 8.4) |
| roosevelt | 1418 | /tr/tr-importance (pos 3.2), /tr/tr-shot (pos 3), /tr/family/fdr-connection (pos 3.9) |
| teddy roosevelt shot | 1298 | /bullet-speech (pos 1.9), /tr/tr-shot (pos 5.4) |
| tr library | 1213 | /tickets (pos 3.0), / (pos 1.8), /visit (pos 1.7), /tickets?utm_source=gbp&utm_medium=organic (pos 5.2) |
| was teddy roosevelt shot | 1142 | /bullet-speech (pos 1.6), /tr/tr-shot (pos 2.1) |
| franklin d roosevelt | 1071 | /tr/family/fdr-connection (pos 3.1), /tr/tr-shot (pos 3.1), /tr/tr-importance (pos 3.0) |

## Tracked keywords (dataforseo+gsc)
| Keyword | Group | Volume | GSC pos. | Google rank | AI Overview | Cites us | Above us |
|---|---|---|---|---|---|---|---|
| theodore roosevelt presidential library | Visit | 90500 | 1.4 | – | False | False | google.com, google.com, google.com |
| things to do in medora nd | Visit | 1600 | 4.3 | – | True | False | google.com, google.com, google.com |
| medora north dakota attractions | Visit | 1600 | – | – | True | False | google.com, google.com, google.com |
| things to do near theodore roosevelt national park | Visit | 50 | 1 | – | True | False | google.com, google.com, google.com |
| museums in north dakota | Visit | 320 | – | – | True | False | google.com, google.com, google.com |
| north dakota road trip | Visit | 140 | 7.5 | – | True | False | google.com, google.com, google.com |
| medora nd hotels | Visit | 8100 | 4.8 | – | True | False | google.com, google.com, google.com |
| badlands north dakota | Visit | 5400 | – | – | True | False | google.com, google.com, google.com |
| theodore roosevelt | History | 450000 | 5.3 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt north dakota | History | 320 | 6.5 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt badlands | History | 140 | 1.6 | – | True | False | google.com, google.com, google.com |
| elkhorn ranch | History | 2900 | 9.8 | – | True | False | google.com, google.com, google.com |
| maltese cross cabin | History | 720 | 12.7 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt conservation | History | 590 | 5.5 | – | True | False | google.com, google.com, google.com |
| presidential libraries | Presidential libraries | 14800 | 5.5 | – | True | False | google.com, google.com, google.com |
| newest presidential library | Presidential libraries | 210 | 2.8 | – | True | False | google.com, google.com, google.com |
| presidential library road trip | Presidential libraries | – | – | – | True | False | google.com, google.com, google.com |
| theodore roosevelt quotes | Learning | 6600 | 3.3 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt man in the arena | Learning | 2400 | 3.7 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt podcast | Learning | 10 | – | – | True | False | google.com, google.com, google.com |
| teddy roosevelt national park | Auto: Visit | 74000 | 8.8 | – | False | False | google.com, google.com, google.com |
| enchanted highway | Auto: Visit | 9900 | 6.5 | – | True | False | google.com, google.com, google.com |
| mount rushmore presidents | Auto: Visit | 27100 | 4.1 | – | True | False | google.com, google.com, google.com |
| teddy roosevelt | Auto: History | 450000 | 9.1 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt died | Auto: History | 5400 | 3.6 | – | True | False | google.com, google.com, google.com |
| brownsville affair | Auto: History | 590 | 2.5 | – | True | False | google.com, google.com, google.com |
| roosevelt corollary | Auto: History | 33100 | 3.9 | – | True | False | google.com, google.com, google.com |
| jacob riis | Auto: History | 33100 | 8 | – | True | False | google.com, google.com, google.com |
| alice roosevelt longworth | Auto: Family | 27100 | 7.4 | – | True | False | google.com, google.com, google.com |
| bull moose party | Auto: History | 9900 | 2.8 | – | True | False | google.com, google.com, google.com |
| alice roosevelt | Auto: Family | 27100 | 6.6 | – | False | False | google.com, google.com, google.com |
| man in the arena | Auto: Learning | 18100 | 6.5 | – | True | False | google.com, google.com, google.com |
| kermit roosevelt | Auto: Family | 12100 | 6.4 | – | False | False | google.com, google.com, google.com |
| who is on mount rushmore | Auto: Learning | 18100 | 6.6 | – | True | False | google.com, google.com, google.com |
| quentin roosevelt | Auto: Family | 9900 | 9.8 | – | True | False | google.com, google.com, google.com |
| alice hathaway lee roosevelt | Auto: History | 9900 | 5.5 | – | True | False | google.com, google.com, google.com |
| american imperialism | Auto: Learning | 12100 | 6.6 | – | True | False | google.com, google.com, google.com |
| archibald roosevelt | Auto: History | 5400 | 7.6 | – | True | False | google.com, google.com, google.com |
| booker t washington | Auto: History | 110000 | 11.5 | – | True | False | google.com, google.com, google.com |
| bully pulpit meaning | Auto: Learning | 4400 | 4.2 | – | True | False | google.com, google.com, google.com |
| mt rushmore presidents | Auto: History | 8100 | 4.3 | – | True | False | google.com, google.com, google.com |
| roosevelt river | Auto: History | 1600 | 9.1 | – | True | False | google.com, google.com, google.com |
| henry cabot lodge | Auto: History | 9900 | 7.6 | – | False | False | google.com, google.com, google.com |
| rough riders | Auto: History | 33100 | 9.4 | – | True | False | google.com, google.com, google.com |
| edith roosevelt | Auto: History | 9900 | 10.4 | – | True | False | google.com, google.com, google.com |

## AI assistant visibility
| Engine | Model | Mentions us | Cites trlibrary.com |
|---|---|---|---|
| ChatGPT | gpt-5-mini | 52.2% | 47.8% |
| Gemini | gemini-3.8-flash | 26.1% | 17.4% |
| Perplexity | fast | – | – |

### Question by question
Some answers failed this week: perplexity: Perplexity 403: {"error":{"message":"The Agent API requires paid credits. Sign-up credits and Perplexity Pro or Max subscriptions do not cou

**I'm visiting Theodore Roosevelt National Park. What else should I see nearby?** (Trip planning)
- ChatGPT: mentioned, #5 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Chateau de Mores, Painted Canyon, Medora Musical, Maah Daah Hey Trail, Elkhorn Ranch. Described as: "- Theodore Roosevelt Presidential Library (near Medora) — a new, major museum resource about Roosevelt and the Badlands (sits just outside Medora). … ([trlibrary.com](https://www.trlibrary.com/visit/medora?utm_source=openai))" Sources: medorand.org, npshistory.com, ndtourism.com, trlibrary.com, en.wikipedia.org, nps.gov
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Elkhorn Ranch, Medora Musical, Pitchfork Steak Fondue, North Dakota Cowboy Hall of Fame, Maah Daah Hey Trail. Sources: none

**What are the best things to do in Medora, North Dakota?** (Trip planning)
- ChatGPT: mentioned, #3 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Medora Musical, Pitchfork Steak Fondue, Maah Daah Hey Trail, Chateau de Mores, North Dakota Cowboy Hall of Fame. Described as: "- Visit the Theodore Roosevelt Presidential Library — a new, immersive TR cultural center on the bluffs above town (timed-entry recommended). … ([trlibrary.com](https://www.trlibrary.com/tr/legacy/the-library?utm_source=openai))" Sources: home.nps.gov, medora.com, trlibrary.com, visitdickinson.com, history.nd.gov, nps.gov
- Gemini: mentioned, #3 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Medora Musical, Pitchfork Steak Fondue, Chateau de Mores, North Dakota Cowboy Hall of Fame, Maah Daah Hey Trail. Described as: "Tour the Theodore Roosevelt Presidential Library … The **Theodore Roosevelt Presidential Library** is a major landmark in Medora." Sources: medora.com, nd.gov, trlibrary.com, aaqeastend.com

**Plan a 3-day road trip through western North Dakota. What are the must-see stops?** (Trip planning)
- ChatGPT: NOT mentioned. Also named: Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Chateau de Mores, Medora Musical, Maah Daah Hey Trail. Sources: home.nps.gov, medorand.org, medora.com, travelmath.com, nps.gov, history.nd.gov
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Chateau de Mores, North Dakota Cowboy Hall of Fame, Medora Musical, Pitchfork Steak Fondue, Maltese Cross Cabin, Painted Canyon. Sources: none

**We're driving from Mount Rushmore to Theodore Roosevelt National Park. What's worth stopping for?** (Trip planning)
- ChatGPT: mentioned, #4 among attractions, cites trlibrary.com. Also named: Mount Rushmore, Painted Canyon, Theodore Roosevelt National Park, Maltese Cross Cabin, Chateau de Mores, Medora Musical. Described as: "(15–45 minutes.) ([trlibrary.com](https://www.trlibrary.com/visit/i-94?utm_source=openai)) … If you have time, the Theodore Roosevelt Presidential Library and Chateau de Mores historic site are in town; the Medora Musical runs seasonally (summer)." Sources: medora.com, visitrapidcity.com, badlandsinfo.com, walldrug.com, nps.gov, en.wikipedia.org
- Gemini: NOT mentioned. Also named: Mount Rushmore, Theodore Roosevelt National Park, Chateau de Mores, North Dakota Cowboy Hall of Fame, Medora Musical, Pitchfork Steak Fondue. Sources: none

**What are the best stops along I-94 in North Dakota?** (Trip planning)
- ChatGPT: mentioned, #3 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Medora Musical, Painted Canyon. Described as: "- Medora & Theodore Roosevelt National Park (South Unit) — gateway town for the park, scenic 36‑mile loop, Medora Musical and the Theodore Roosevelt Presidential Library. … ([trlibrary.com](https://www.trlibrary.com/visit/scenic-drives?utm_source=openai))" Sources: medorand.org, nps.gov, ndtourism.com, visitdickinson.com, d1ohin5pzh9wce.cloudfront.net, api2.roadtrippers.com
- Gemini: NOT mentioned. Also named: Painted Canyon, Theodore Roosevelt National Park, Medora Musical, Pitchfork Steak Fondue, Chateau de Mores. Sources: none

**Fun things to do with kids in the North Dakota Badlands?** (Trip planning)
- ChatGPT: mentioned, #6 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Painted Canyon, Medora Musical, Pitchfork Steak Fondue, Maah Daah Hey Trail. Described as: "([trlibrary.com](https://www.trlibrary.com/visit/stargazing?utm_source=openai))" Sources: nps.gov, visitdickinson.com, medorand.org, ndtourism.com, parkrec.nd.gov, trlibrary.com
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Painted Canyon, Medora Musical, Pitchfork Steak Fondue, North Dakota Cowboy Hall of Fame. Sources: none

**What can we do indoors in Medora if the weather is bad?** (Trip planning)
- ChatGPT: mentioned, #2 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Chateau de Mores, North Dakota Cowboy Hall of Fame, Medora Musical. Described as: "- Theodore Roosevelt Presidential Library: a major indoor museum (opened recently) with interactive galleries, a museum store and an onsite restaurant. … ([trlibrary.com](https://www.trlibrary.com/?utm_source=openai))" Sources: home.nps.gov, trlibrary.com, history.nd.gov, medorand.org, medora.com, ndtourism.com
- Gemini: NOT mentioned. Also named: Medora Musical, North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park. Sources: medorand.org, medora.com, medorachamber.org, nd.gov, wanderlog.com, visitdickinson.com

**What are the best museums in North Dakota?** (Museums)
- ChatGPT: mentioned, #1 among attractions, cites trlibrary.com. Described as: "- Theodore Roosevelt Presidential Library — Medora. … ([trlibrary.com](https://www.trlibrary.com/?utm_source=openai))" Sources: statemuseum.nd.gov, plainsart.org, trlibrary.com, ndmoa.com, bonanzaville.org, fargoairmuseum.org
- Gemini: NOT mentioned. Also named: North Dakota Cowboy Hall of Fame, Theodore Roosevelt National Park. Sources: none

**What is the newest presidential library in the United States?** (Museums)
- ChatGPT: mentioned, #1 among attractions, cites trlibrary.com. Described as: "The newest presidential library is the Theodore Roosevelt Presidential Library in Medora, North Dakota — it opened to the public on July 4, 2026. … ([trlibrary.com](https://www.trlibrary.com/about/press/press-releases/theodore-roosevelt-presidential-library-opening-celebrations-july-4-2026?utm_source=openai))" Sources: trlibrary.com, bushcenter.org
- Gemini: mentioned, #1 among attractions. Described as: "* **The Theodore Roosevelt Presidential Library** (Medora, North Dakota): Opened on **July 4, 2026**, this is the newest presidential library in the United States." Sources: youtube.com, nd.gov, wikipedia.org, cbsnews.com, obama.org

**Which presidential libraries are worth visiting?** (Museums)
- ChatGPT: NOT mentioned. Sources: fdrlibrary.org, presidentialcenters.org, reaganlibrary.gov, lbjlibrary.org, nixonlibrary.gov, clintonlibrary.gov
- Gemini: NOT mentioned. Sources: none

**Where can I learn about Theodore Roosevelt's life in North Dakota?** (History)
- ChatGPT: mentioned, #4 among attractions. Also named: Theodore Roosevelt National Park, Elkhorn Ranch, Maltese Cross Cabin. Described as: "- Theodore Roosevelt Presidential Library (Medora)." Sources: home.nps.gov, nps.gov, nd.gov, medora.com, statemuseum.nd.gov, theodorerooseveltcenter.org
- Gemini: mentioned, #5 among attractions. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Elkhorn Ranch, Chateau de Mores. Described as: "* **The Theodore Roosevelt Presidential Library (Medora, ND)**" Sources: none

**What historic sites are connected to Theodore Roosevelt?** (History)
- ChatGPT: NOT mentioned. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Elkhorn Ranch. Sources: none
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Elkhorn Ranch, Mount Rushmore. Sources: none

**Is the Theodore Roosevelt Presidential Library worth visiting?** (Brand)
- ChatGPT: mentioned, #1 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Elkhorn Ranch, Maah Daah Hey Trail, Medora Musical, Chateau de Mores, Maltese Cross Cabin. Described as: "Short answer: yes — for many visitors the Theodore Roosevelt Presidential Library in Medora, North Dakota is worth visiting, especially if you like presidential history, conservation, or the Badlands landscape that shaped Roosevelt. … ([trlibrary.com](https://www.trlibrary.com/about/press/press-releases/theodore-roosevelt-presidential-library-opening-celebrations-july-4-2026?utm_source=openai))" Sources: trlibrary.com, medora.com, govinfo.gov
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Elkhorn Ranch, Medora Musical. Described as: "**Yes, the Theodore Roosevelt Presidential Library is well worth visiting**, especially for history enthusiasts, nature lovers, architecture buffs, and road-trippers exploring the American West. … If you are already planning a trip through the Northern Plains/Black Hills, visiting Theodore Roosevelt National Park, or looking for a meaningful deep-dive into American conservation and history, the Theodore Roosevelt Presidential Library is an exceptional stop." Sources: nd.gov, ndtourism.com, eastwingmagazine.com, visitdickinson.com, ndliving.com, trlibrary.com

**How much time do I need at the Theodore Roosevelt Presidential Library?** (Brand)
- ChatGPT: mentioned, #1 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Chateau de Mores, Maltese Cross Cabin, Medora Musical. Described as: "Short answer: plan about 3½ hours for a typical visit to the Theodore Roosevelt Presidential Library. … ([trlibrary.com](https://www.trlibrary.com/visit/hours?utm_source=openai))" Sources: trlibrary.com
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Described as: "For a visit to the **Theodore Roosevelt Presidential Library** in Medora, North Dakota, plan to spend **3 to 4 hours**." Sources: shebuystravel.com, trlibrary.com, afar.com, nd.gov, visitdickinson.com

**How much are tickets to the Theodore Roosevelt Presidential Library and when is it open?** (Brand)
- ChatGPT: mentioned, #1 among attractions, cites trlibrary.com. Described as: "([trlibrary.com](https://www.trlibrary.com/tickets)) … ([trlibrary.com](https://www.trlibrary.com/visit/hours))" Sources: trlibrary.com
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Described as: "The **Theodore Roosevelt Presidential Library** (located near Medora, North Dakota) operates with the following ticket prices and seasonal schedules:" Sources: trlibrary.com, ndtourism.com, youtube.com, museumsatlas.com

**What were Theodore Roosevelt's major accomplishments, conservation work, and legacy?** (Auto: History)
- ChatGPT: NOT mentioned. Sources: none
- Gemini: NOT mentioned. Also named: Mount Rushmore. Sources: none

**Can you explain Theodore Roosevelt's Square Deal domestic policy and its main goals?** (Auto: History)
- ChatGPT: NOT mentioned. Sources: none
- Gemini: NOT mentioned. Sources: none

**What years was Theodore Roosevelt in office, and what were the major milestones of his administration?** (Auto: History)
- ChatGPT: NOT mentioned. Sources: none
- Gemini: NOT mentioned. Sources: none

**Which presidents are carved on Mount Rushmore, and why was Theodore Roosevelt included?** (Auto: History)
- ChatGPT: NOT mentioned. Also named: Mount Rushmore. Sources: none
- Gemini: NOT mentioned. Also named: Mount Rushmore. Sources: none

**What years was Theodore Roosevelt president, and what were the dates of his administration?** (Auto: History)
- ChatGPT: NOT mentioned. Sources: none
- Gemini: NOT mentioned. Sources: none

**Which four presidents are on Mount Rushmore, and why was Theodore Roosevelt included among them?** (Auto: History)
- ChatGPT: NOT mentioned. Also named: Mount Rushmore. Sources: none
- Gemini: NOT mentioned. Also named: Mount Rushmore. Sources: none

**What is the meaning and origin of the term bully pulpit in American politics?** (Auto: History)
- ChatGPT: NOT mentioned. Sources: none
- Gemini: NOT mentioned. Sources: none

**What was the Roosevelt Corollary to the Monroe Doctrine and why does it matter?** (Auto: History)
- ChatGPT: NOT mentioned. Sources: none
- Gemini: NOT mentioned. Sources: none

### Sites AI assistants cite most
trlibrary.com (15), ndtourism.com (9), medora.com (9), nps.gov (8), medorand.org (6), home.nps.gov (6), visitdickinson.com (6), nd.gov (6), en.wikipedia.org (3), history.nd.gov (3), govinfo.gov (2), statemuseum.nd.gov (2), bushcenter.org (2), obama.org (2), youtube.com (2)

### Searches the assistants ran before answering
Searches the assistants ran before answering. 'Google' is trlibrary.com's Search Console position for the same search (last 28 days); none means the site doesn't show for it, or too rarely to report. A search we don't rank for is a page to strengthen or write. 126 different searches: we rank top 10 for 1, lower for 0, not at all for 125.

| Search the assistant ran | Engines | In answers missing us | trlibrary.com in Google |
|---|---|---|---|
| Dwight D. Eisenhower Presidential Library Museum Abilene official site | ChatGPT | 1 | – |
| Enchanted Highway Regent North Dakota sculptures information | ChatGPT | 1 | – |
| Fort Buford State Historic Site location and info North Dakota | ChatGPT | 1 | – |
| Fort Union Trading Post National Historic Site location and info | ChatGPT | 1 | – |
| Franklin D. Roosevelt Presidential Library and Museum Hyde Park official site | ChatGPT | 1 | – |
| George W. Bush Presidential Center official site Dallas | ChatGPT | 1 | – |
| Harry S. Truman Presidential Library and Museum official site Independence Missouri | ChatGPT | 1 | – |
| Jimmy Carter Presidential Library and Museum Atlanta official site | ChatGPT | 1 | – |
| John F. Kennedy Presidential Library and Museum official site | ChatGPT | 1 | – |
| Killdeer Mountains North Dakota recreation area lookout information Killdeer Battlefield | ChatGPT | 1 | – |
| Killdeer Mountains scenic area North Dakota information | ChatGPT | 1 | – |
| Knife River Indian Villages National Historic Site location and info | ChatGPT | 1 | – |
| Lyndon B. Johnson Presidential Library official site | ChatGPT | 1 | – |
| Maah Daah Hey Trail information North Dakota | ChatGPT | 1 | – |
| Medora Musical season and info | ChatGPT | 1 | – |
| National Archives presidential libraries list | ChatGPT | 1 | – |
| Paddleford or Lewis and Clark sites in western North Dakota Fort Mandan location | ChatGPT | 1 | – |
| Richard Nixon Presidential Library and Museum Yorba Linda official site | ChatGPT | 1 | – |
| Ronald Reagan Presidential Library and Museum official site | ChatGPT | 1 | – |
| Theodore Roosevelt National Park North Unit Watford City information | ChatGPT | 1 | – |

### Pages AI cites when it leaves the Library out
Pages cited in answers that left the Library out. 'Mentions the Library' comes from reading the page once (blank = not read or couldn't be read). A list that names other attractions but not the Library is the cheapest fix: ask to be added. 28 answers left the Library out. Citations by type: reference 14, other 14, partner 4.

| Page | Type | Answers | Mentions the Library | Attractions it helped name |
|---|---|---|---|---|
| https://home.nps.gov/thro/planyourvisit/south-unit.htm | reference | 1 | NO | Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Chateau de Mores |
| https://medorand.org/theodore-roosevelt-national-park | other | 1 | NO | Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Chateau de Mores |
| https://medora.com/MedoraMusical | partner | 1 | yes | Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Chateau de Mores |
| https://www.travelmath.com/cost-of-driving/from/Medora%2C%2BND/to/Watford%2BCity%2C%2BND | other | 1 | – | Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Chateau de Mores |
| https://www.nps.gov/thro/planyourvisit/wildlife-viewing.htm | reference | 1 | NO | Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Chateau de Mores |
| https://www.nps.gov/articles/000/plan-like-a-park-ranger-top-10-tips-for-visiting-fort-union-trading-post-nhs.htm | reference | 1 | NO | Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Chateau de Mores |
| https://www.history.nd.gov/historicsites/buford | reference | 1 | NO | Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Chateau de Mores |
| https://mdhta.com/trails/maah-daah-hey | other | 1 | NO | Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Chateau de Mores |
| https://www.ndtourism.com/regent/attractions-entertainment/family-fun/enchanted-highway | partner | 1 | – | Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Chateau de Mores |
| https://www.govinfo.gov/content/pkg/GOVPUB-I29-PURL-gpo92186/pdf/GOVPUB-I29-PURL-gpo92186.pdf | reference | 1 | – | Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Chateau de Mores |
| https://www.fdrlibrary.org | other | 1 | NO |  |
| https://www.presidentialcenters.org/centers/the-john-f-kennedy-library | other | 1 | yes |  |
| https://www.reaganlibrary.gov | reference | 1 | NO |  |
| https://lbjlibrary.org | other | 1 | NO |  |
| https://www.nixonlibrary.gov | reference | 1 | NO |  |
| https://www.clintonlibrary.gov/research/guide | reference | 1 | – |  |
| https://www.bushcenter.org/plan-your-visit | other | 1 | – |  |
| https://www.trumanlibrary.gov | reference | 1 | – |  |
| https://www.eisenhowerlibrary.gov | reference | 1 | – |  |
| https://www.jimmycarterlibrary.gov | reference | 1 | – |  |

**Ask to be added** (cited by AI, lists other things, doesn't mention the Library):
- https://medorand.org/theodore-roosevelt-national-park (other; cited in 1 answers)
- https://mdhta.com/trails/maah-daah-hey (other; cited in 1 answers)
- https://www.fdrlibrary.org (other; cited in 1 answers)
- https://lbjlibrary.org (other; cited in 1 answers)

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
Crawled 1158 of 1198 sitemap URLs. Health 95/100, AI readiness 61/100. llms.txt on trlibrary.com: yes. AI crawlers blocked in robots.txt: none. 416 pages have page-specific structured data (sitewide on every page: BreadcrumbList, EntryPoint, GeoCoordinates, ImageObject, ListItem, OpeningHoursSpecification, PostalAddress, SearchAction, WebSite).

| Severity | Issue | Pages | Examples |
|---|---|---|---|
| medium | Same title as another page | 69 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| medium | Sitemap lists a /node/ URL instead of a readable path | 35 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| medium | No H1 heading | 29 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /about/reports/2024-annual-report, /privacy |
| medium | Missing Open Graph tags | 27 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /quiz/the-boardwalk, /video/view/-QfzHHXPYqM |
| medium | No meta description | 26 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /quiz/the-boardwalk, /video/view/-QfzHHXPYqM |
| medium | Sitemap lists a URL that redirects | 5 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /event/24 |
| low | Title over 60 characters, not counting the site-name suffix | 268 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| low | Under 150 words of body text | 240 | /birthdaycard, /project/how-the-library-works, /node/240, /node/241, /node/244 |
| low | Heading levels skip (e.g. H2 straight to H4) | 156 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /node/589 |
| low | Title under 15 characters, not counting the site-name suffix | 144 | /birthdaycard, /quiz/the-boardwalk, /visit/survey, /video/view/Y3jQTzNVVFY, /video/view/YJ_qzszUZUA |
| low | More than 4 clicks from the homepage | 140 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| low | Same meta description as another page | 133 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /event/24 |
| low | Meta description under 70 characters | 18 | /video/view/Y3jQTzNVVFY, /video/view/YJ_qzszUZUA, /video/view/Lk8bs9ilpLI, /video/view/0NiRkijqLGw, /video/view/NoLhSWhiCpA |
| low | More than one H1 | 10 | /support/matching-gifts, /about/mission, /about/foundation, /impact, /project |
| low | Took over 3 seconds to respond | 6 | /video/view/38eoqKxRCMM, /video/view/BF6ZHFqp2Qg, /video/view/f6vMgSjDDw8, /video/view/BS3yKf3afxc, /video/view/jKQoYEPX860 |

## Recently changed pages (held back from recommendations for 28 days)
Before = the 28 days before the change; after = the days since, up to the latest settled Search Console day. Compare per-day numbers; a week or two after a change is still early.

| Page | Changed | What | Clicks/day before → after | CTR | Position |
|---|---|---|---|---|---|
| /tickets | 2026-11-16 | Title 'Tickets and Admission: Timed Entry and Prices'; prices, 3½ hours and discounts in d | 69.0 → 42.9 | 4.2% → 3.5% | 3.0 → 3.4 |
| /tr/presidency/nobel-peace-prize | 2026-11-16 | Title 'Why Theodore Roosevelt Won the Nobel Peace Prize'; Portsmouth and first American No | 2.4 → 2.4 | 0.6% → 0.5% | 4.5 → 5.1 |
| /tr/presidency/foreign-policy | 2026-11-16 | Title 'Theodore Roosevelt’s Foreign Policy: The Big Stick Era'; Panama Canal and Great Whi | 3.0 → 5.7 | 0.6% → 0.7% | 4.7 → 5.8 |
| /visit/itineraries/enchanted-highway | 2026-11-16 | Title adds 'North Dakota' | 0.6 → 0.3 | 0.5% → 0.1% | 8.2 → 6.9 |
| /visit/itineraries/sturgis-medora | 2026-11-16 | Removed past rally dates ('runs 7–16 August 2026' → 'Every August') | 0.0 → 0.1 | 0.0% → 0.5% | 7.8 → 10.2 |
| /visit/itineraries/presidential-libraries | 2026-11-16 | Hoover museum: 'reopens on 6 August 2026' → 'has reopened after a $20 million renovation' | 0.6 → 1.0 | 1.6% → 1.8% | 6.9 → 8.2 |
| /visit/scenic-drives | 2026-11-16 | Loop drive: dropped 'late 2025' from reopening | 0.1 → 0.2 | 0.8% → 1.3% | 7.8 → 7.5 |

## Drafted recommendations (Gemini (gemini-3.8-flash), 2026-12-07T13:17:50+00:00)
**AI visibility:** ChatGPT frequently recommends the Library for Medora visits, rainy days, and museum queries, while Gemini trails behind and both engines completely overlook the Library for history and road-trip itineraries.
- Reinforce the recommended 3 1/2 hour dwell time across road-trip and driving route pages so AI crawlers stop treating the Library as a quick roadside photo stop. (low effort; trlibrary.com/visit/i-94 and trlibrary.com/visit/hours): ChatGPT told road-trippers driving between Mount Rushmore and the national park that the stop takes only 15 to 45 minutes.
- Publish structured 3-day western North Dakota itinerary guides that integrate the Badlands, Medora, and a half-day stop at the Library. (medium effort; trlibrary.com/visit): Both AI engines leave out the Library entirely when users ask for North Dakota road trip itineraries.
- Build out concise legacy topic guides covering Roosevelt's conservation milestones, the Square Deal, and his time in the Badlands. (high effort; trlibrary.com/tr/legacy): AI engines currently rely on third-party domains for fundamental historical queries and cite none of the Library's educational materials.

**/tr/presidency/brownsville**: With over 200,000 impressions and position 2.5 for 'brownsville affair' yielding only 3 clicks, the page urgently needs an engaging, search-focused meta description and an upfront summary answering key questions like the names of the affair and Roosevelt's role.
- Title: The Brownsville Affair: Theodore Roosevelt & 25th Infantry
- Meta: Explore how a 1906 Texas shooting led Theodore Roosevelt to discharge 167 Black soldiers without trial—and why it took 66 years to clear their names.
- Verify: Verify that referring to the event as the 'Brownsville Raid' or 'Brownsville Affray' in the drafted opening text aligns with the Library's preferred historical terminology.

**/tr/presidency/square-deal**: Clarify the definition and key examples of the Square Deal right at the top to win high-volume definitional searches, while cleaning up an editorial 'our' slip in the text.
- Title: Square Deal: Theodore Roosevelt's Domestic Policy
- Meta: Explore Theodore Roosevelt's Square Deal, from the 'Three Cs' to trust-busting and consumer safety. See how an honest referee changed American business.
- Verify: Confirm whether the bulleted examples in the draft (anthracite coal strike, Pure Food and Drug Act, Meat Inspection Act, 230 million acres, 40 antitrust suits) correctly represent the preferred institutional summary of Square Deal actions.

**/tr/presidency/roosevelt-corollary**: Despite ranking in top positions for high-volume search queries, this page suffers from very low click-through rates because it lacks a clear, prominent definition block and a direct comparison between the Monroe Doctrine and the Corollary.
- Title: Roosevelt Corollary: Definition, Purpose, and Impact
- Meta: What was the Roosevelt Corollary? Learn how Theodore Roosevelt expanded the Monroe Doctrine into a police power and altered Latin American relations.
- Verify: Verify historical phrasing and date references: Roosevelt Corollary announced in December 1904 Annual Message to Congress as an addition to the 1823 Monroe Doctrine asserting U.S. international police power in Latin America.

**/tr/family/family-tree**: The page earns over 74,000 monthly impressions for 'roosevelt family' but converts almost none into clicks; adding a direct quick-reference guide explaining how Theodore, Franklin, and Eleanor connect will capture searchers wanting immediate answers.
- Title: Roosevelt Family Tree: TR, FDR, and Eleanor
- Meta: Explore the Roosevelt family tree from Dutch roots to Oyster Bay and Hyde Park. See how Theodore Roosevelt, FDR, and Eleanor connect across generations.
- Verify: Verify that Nicholas Roosevelt is the correct shared ancestor linking Johannes (Oyster Bay) and Jacobus (Hyde Park) lines as stated in the text.; Confirm whether all six children of Theodore Roosevelt Jr. are listed accurately in the proposed quick-reference draft.

**/tr/tr-mount-rushmore**: The page earns heavy search impressions for queries asking who is on Mount Rushmore, but lacks a concise quick-answer summary block to win featured snippets and fails to connect Black Hills road-trippers northward to Medora and the Library.
- Title: Mount Rushmore Presidents: Who Is on It & Why TR Was Chosen
- Meta: Discover which four presidents are on Mount Rushmore and why sculptor Gutzon Borglum chose Theodore Roosevelt to stand alongside Washington and Lincoln.
- Verify: Verify driving route recommendations and geographical context between Mount Rushmore (Keystone, SD) and the Theodore Roosevelt Presidential Library (Medora, ND).; Confirm that Doane Robinson envisioned Lewis, Clark, and Buffalo Bill Cody specifically, as stated in the source text, if reformatting historical sections.

**/tr/family/fdr-connection**: This page already ranks near the top for direct relationship queries, but adding a concise Q&A callout for common search questions like 'How many Roosevelts were president?' and 'How was Eleanor related to FDR?' can capture featured snippets and AI overviews.
- Title: Were FDR and Teddy Roosevelt Related? Family Connections
- Meta: Theodore and Franklin Roosevelt were fifth cousins, linked by blood and Eleanor's marriage. Explore the family tree behind two American presidents.
- Verify: Verify whether the site style guide prefers referring to Theodore as the 26th president and Franklin as the 32nd president in quick-fact callouts.

**/tr/presidency/trust-busting**: Clarify direct definitions of 'trust-busting' and 'trust buster' right at the top to capture high-volume definitional searches, while connecting Roosevelt's monopoly-busting record directly to the Square Deal and visitor exhibits.
- Title: Trust-Busting: How Roosevelt Took On Monopolies
- Meta: What was trust-busting? Discover how Theodore Roosevelt challenged monopolies like Standard Oil and reshaped the balance between government and big business.
- Verify: Verify whether Taft brought more antitrust suits than Roosevelt during his presidency before publishing that comparative claim in visitor copy.

**/tr/presidency/bully-pulpit**: The page ranks in the top four for high-volume queries like 'bully pulpit' and 'bully pulpit meaning' but gets low clicks because the core definition is buried in paragraph text rather than highlighted for quick reference and search snippets.
- Title: Bully Pulpit Meaning & Definition: Roosevelt's Platform
- Meta: Discover what the bully pulpit means, why Roosevelt coined the phrase, and how he turned the White House into a platform to shape national opinion.
- Verify: Verify that attributing the definition 'excellent or wonderful platform used to rally popular support for policy reforms' aligns with the Library's educational curriculum guidelines.

## Visitor experience (/visit pages)
Findability 46/100, mobile speed 52/100, accessibility 97/100, average reading grade 8.3, 0 facts that disagree between pages.

### Can a first-time visitor find what they need?
| Page | Score | Missing or buried | Biggest fix |
|---|---|---|---|
| /visit | 82 | directions, food | Add clear parking instructions and lot locations directly to the Directions section so drivers know where to park upon arrival. |
| /visit/accessibility | 29 | hours, price, buy, visit_length | Clarify whether strollers are permitted alongside wheelchairs and note the typical 3 1/2 hour visit duration so visitors with mobility needs can plan pacing. |
| /visit/directions | 68 | visit_length, accessibility | State clearly near the top and in the I-94 travel section that a visit to the Library takes about 3 1/2 hours so travelers can budget their stops accurately. |
| /visit/eat | 25 | hours, price, buy, visit_length, accessibility | Add quick links to Library admission and operating hours so visitors planning meals know how dining fits into their 3 1/2 hour visit. |
| /visit/faq | 75 |  | Answer the most essential questions—hours, admission prices, and the recommended 3 1/2 hour visit—directly on this page instead of sending visitors through another click. |
| /visit/faq/tickets | 44 | hours, visit_length | List general admission prices directly on this FAQ so visitors do not have to click into the checkout flow just to see what tickets cost. |
| /visit/groups | 29 | hours, price, directions, accessibility, food | Add base ticket prices along with motorcoach arrival and parking details so group organizers have the practical information needed to budget and plan their visit. |
| /visit/hours | 68 | visit_length, accessibility | Move the recommended visit length of three and a half hours and the 90-minute last entry cutoff above the seasonal schedules so visitors can easily plan their arrival. |
| /visit/lodging | 29 | hours, price, directions, visit_length, accessibility | Add travel times or transit distance to the Library for each lodging section so trip planners can easily choose the right home base. |
| /visit/maps | 43 | visit_length, accessibility, food | Add clear practical notes stating the recommended 3 1/2-hour visit length and confirming wheelchair and stroller accessibility for the building and boardwalk. |
| /visit/tickets/plan-ahead | 14 | hours, price, directions, visit_length, accessibility, food | Add core visit details right under the opening text, specifically ticket prices, daily hours, and the recommended 3 1/2 hours to explore. |

### Slowest pages on mobile
| Page | Speed /100 | Load (s) |
|---|---|---|
| /visit/itineraries/roosevelt-triangle | 18 | 14 |
| /visit/i-94 | 28 | 16.2 |
| /visit/roosevelt-in-medora | 28 | 15.6 |
| /visit/stargazing | 28 | 16.4 |
| /visit/itineraries/10-day-denver-salt-lake-city | 29 | 6 |
| /visit/lodging | 29 | 5.9 |
| /visit/itineraries/trs-badlands | 30 | 7.7 |
| /visit/itineraries/weekend-drives | 31 | 15.2 |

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
8 broken internal addresses (41 links), 686 links worth adding, 41 pages with no links in, 20 topics with two pages, 40 broken outside links (LinkChecker scan 2026-12-07 04:25 UTC).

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
| /tr/timeline | …Roosevelt urged Congress to pass a pure food bill. On June 30, 1906, Roosevelt signed the [[Pure Food and Drug Act]] into law. | /tr/presidency/food-and-drug |
| /tr/timeline | …tille Day—July 14, 1918—near Chamery, France. For several days after Quentin’s death, the [[Roosevelt family]] only knew that he had been reported missing. After learning of his death, 59-year-old The… | /tr/family |
| /tr/presidency-timeline | The [[Pure Food and Drug Act]] that Theodore Roosevelt signed into law was an attempt to protect the health of American … | /tr/presidency/food-and-drug |
| /tr/tr-importance | …the political arena. One of his most lasting domestic achievements was the passage of the [[Pure Food and Drug Act]] and the Meat Inspection Act in 1906. | /tr/presidency/food-and-drug |
| /tr/timeline | …r, a Brazilian military officer suggested descending an unknown river: Rio da Dúvida, the [[River of Doubt]]. Together Roosevelt, his Brazilian counterpart expedition leader, Cândido Mariano da Silv… | /tr/post-presidency/river-of-doubt |
| /tr/tr-mount-rushmore | Learn more about Theodore Roosevelt and his concept of [[executive power]] with this Inquiry Design Model (IDM) lesson plan. | /tr/presidency/executive-power |
| /tr/timeline | …inted him Lieutenant Colonel of the First US Volunteer Calvary, which became known as the [[Rough Riders]]. The official uniform of the unit was a slouch hat, blue flannel shirt, brown trousers an… | /tr/rise-to-power/san-juan-hill |
| /tr/tr-importance | …as the 1st U.S. Volunteer Cavalry, the unit became famous under a more colorful name: the [[Rough Riders]]. | /tr/rise-to-power/san-juan-hill |
| /tr/timeline | …velt had declared he would not run again, promoting the presidency of his cabinet member, [[William Howard Taft]] during the 1908 election. When Roosevelt returned home from his African safari in 1910, h… | /tr/people/william-howard-taft |
| /tr/family/family-tree | [[Quentin Roosevelt]] (1897–1918), Theodore's youngest son. A pilot in World War I, Quentin was killed in aeria… | /tr/people/quentin |
| /tr/family/family-tree | …osevelt and Edith with five of their children (Kermit, Ted, Ethel, Archie and Quentin) at [[Sagamore Hill]], 1907. Alice, already married, is not in the picture. (Library of Congress) | /tr/rise-to-power/sagamore-hill |
| /tr/complex-legacy/imperialism | Colonel Theodore Roosevelt (center) with officers of the [[Rough Riders]] during the 1898 Spanish-American War, the conflict that transformed the United States int… | /tr/rise-to-power/san-juan-hill |
| /tr/timeline | …after his thirty-nineth birthday, Theodore Roosevelt and Edith welcomed their last child, [[Quentin Roosevelt]]. Born at 7:30 a.m., Quentin arrived “very unexpectedly” as Roosevelt mentions in a letter… | /tr/people/quentin |
| /tr/timeline | …ore and Edith Roosevelt’s first child, Theodore Jr. “Ted,” was born at the family home at [[Sagamore Hill]] in Oyster Bay, New York. As Roosevelt referred to him in a letter to his sister Corinne a… | /tr/rise-to-power/sagamore-hill |
| /tr/people/quentin | …e anguish had broken something in him that could not be repaired. The man who had led the [[Rough Riders]], a nation, and expeditions across two continents never fully recovered from the loss of h… | /tr/rise-to-power/san-juan-hill |
| /tr/teddy-nickname | In fact, before Roosevelt’s unit during the Spanish-American War became known as the [[Rough Riders]], they were “ ⁣ .” (Roosevelt ⁣ did not like the name.) | /tr/rise-to-power/san-juan-hill |
| /tr/rise-to-power/vice-presidency | The MacNaughton Cottage at Tahawus, where the [[Roosevelt family]] vacationed in the Adirondacks in the summer of 1901. (Harvard College Library) | /tr/family |
| /tr/presidency | [[Booker T. Washington]], October 1901 | /tr/people/booker-t-washington |
| /tr/people/henry-cabot-lodge | …f Roosevelt's military service during the Spanish-American War. When Roosevelt charged up [[San Juan Hill]] as a Rough Rider colonel and returned as a national hero in 1898, Lodge immediately recog… | /tr/rise-to-power/san-juan-hill |
| /tr/timeline | … 1905. Just over a year later, 48-year-old Roosevelt became the first American to win the [[Nobel Peace Prize]], announced on December 10, 1906. Roosevelt was not able to collect the prize himself and … | /tr/presidency/nobel-peace-prize |
| /visit/exhibits/main | …powerful. After The Jungle exposed the horrors of the meatpacking industry, he backed the [[Pure Food and Drug Act]] and federal meat inspection — the foundations of today's food and drug protections. | /tr/presidency/food-and-drug |
| /tr/presidency-timeline | …ssia and Japan, the Russo-Japanese War ended in September 1905. Roosevelt was awarded the [[Nobel Peace Prize]] for his successful negotiations. He was not able to accept the prize in person. Instead, … | /tr/presidency/nobel-peace-prize |
| /visit/exhibits/main | Look up. In the windows above, the house comes alive: silhouettes of the [[Roosevelt family]], and the very adventures Theodore is reading play out across the glass — the stories fill… | /tr/family |
| /tr | Edith and the children, John Muir and [[Booker T. Washington]] — the family, friends, and rivals who shaped his life. | /tr/people/booker-t-washington |
| /visit/exhibits/main | …eded reviving: he went looking for the wildest thing he could find. What he found was the [[River of Doubt]] — an uncharted Amazon tributary so unknown that no map could tell him where it went or wh… | /tr/post-presidency/river-of-doubt |
| /tr/presidency/foreign-policy | …ility to intervene in world affairs became mainstream American thinking. The assertion of [[executive power]] in foreign policy—the president's ability to act boldly without waiting for Congressional… | /tr/presidency/executive-power |
| /tr/people/leonard-wood | Officers of the 1st U.S. Volunteer Cavalry — the [[Rough Riders]] — that Colonel Wood raised and led with Lieutenant Colonel Roosevelt, Tampa, 1898. (Libra… | /tr/rise-to-power/san-juan-hill |
| /tr/timeline | Theodore and [[Edith Roosevelt]]’s first child, Theodore Jr. “Ted,” was born at the family home at Sagamore Hill in Oyster… | /tr/rise-to-power/edith-roosevelt |
| /tr/people/quentin | …rld seems to have shut down upon me,” he wrote. Flora Whitney, Quentin's fiancée, came to [[Sagamore Hill]] to be with the grieving family. She too was devastated, her future and her happiness exti… | /tr/rise-to-power/sagamore-hill |
| /visit/exhibits/main | …lry unlike any the Army had seen — and the press quickly gave them a name that stuck: the [[Rough Riders]] . | /tr/rise-to-power/san-juan-hill |
| /tr/complex-legacy/race | [[Booker T. Washington]], the era’s most prominent African American leader, whom Roosevelt invited to dine at the … | /tr/people/booker-t-washington |
| /tr | Six — Alice, [[Ted Jr]]., Kermit, Ethel, Archie, Quentin | /tr/people/ted-jr |
| /tr/teddy-nickname | How much do you know about [[Theodore Roosevelt's early life]]? | /tr/early-life |
| /visit/exhibits/main | … from them. On race, Roosevelt was, in his own era and ours, a divided figure. He invited [[Booker T. Washington]] to dine at the White House and stood by Minnie Cox, the first Black postmaster in Mississ… | /tr/people/booker-t-washington |
| /tr/fake-quotes | Learn more about Theodore Roosevelt and his concept of [[executive power]] with this Inquiry Design Model (IDM) lesson plan. | /tr/presidency/executive-power |
| /tr | January 6, 1919, at [[Sagamore Hill]] | /tr/rise-to-power/sagamore-hill |
| /tr/family/children | The Roosevelt Family of [[Sagamore Hill]] by Hermann Hagedorn (1954) | /tr/rise-to-power/sagamore-hill |
| /tr/people/henry-cabot-lodge | …osevelt, deserved party loyalty. Lodge also believed that some of Roosevelt's ideas about [[executive power]] and Progressive reform were too radical for his tastes. Yet Lodge also remained personall… | /tr/presidency/executive-power |
| /tr/family/family-tree | [[Kermit Roosevelt]] (1889–1943), Theodore's second son and perhaps his closest companion in adventure. Kermit… | /tr/people/kermit |

### Pages nothing links to
| Page | Title | Impr. |
|---|---|---|
| /tr/tr-importance | WHY IS THEODORE ROOSEVELT IMPORTANT? | 42154 |
| /tr/pre-presidency-political-accomplishments | WHAT WERE THEODORE ROOSEVELT’S FIVE SIGNIFICANT ACCOMPLISHMENTS PRIOR TO BECOMING PRESIDENT? | 34595 |
| /tr/10-myths-teddy-bear | TOP 10 MYTHS ABOUT THEODORE ROOSEVELT + THE INVENTION OF THE TEDDY BEAR | 19132 |
| /tr/fake-quotes | DID TR REALLY SAY THAT? | 13450 |
| /programs | Programs | 9169 |
| /join-us | Join Us | 7022 |
| /research/books-by-roosevelt | TR's Published Books | 6288 |
| /tr/tr-save-the-bison | DID THEODORE ROOSEVELT SAVE THE BISON? | 4523 |
| /tr/5-big-adventures | TR’S FIVE BIG POST-PRESIDENTIAL ADVENTURES | 4224 |
| /research/archives | Archives | 2224 |
| /visit/medora/history | History of Medora | 1731 |
| /visit/teddy-trail | The Teddy Trail | 916 |
| /research/family-tree | Theodore Roosevelt Family Tree / Theodore Roosevelt Presidential Library | 807 |
| /visit/exhibits/artificial-intelligence | Artificial Intelligence and Responsible Stewardship | 529 |
| /vote | Step Into the Arena | 476 |
| /events/teddycon | Theodore Roosevelt Convention (#TeddyCon) | 445 |
| /visit/weather | Weather | 409 |
| /tr/badlands/timeline | The Badlands Years: 1883–1887 Timeline | 397 |
| /digital-guide | Free Digital Guide | 257 |
| /alexander-hamilton-speaks | Alexander Hamilton Speaks | 154 |
| /support/heritage-society | The TRPL HERITAGE SOCIETY | 110 |
| /visit/groups | Group Reservations | 91 |
| /beam-signing-ceremony | Beam Signing Ceremony | 75 |
| /rsvp/midwinter | Midwinter Table RSVP / Theodore Roosevelt Presidential Library | 63 |
| /impact |  | 62 |

### Same topic, two pages
| Topic | Pages |
|---|---|
| mount rushmore | /tr/tr-mount-rushmore, /tr/legacy/mount-rushmore |
| rough riders | /tr/rise-to-power/san-juan-hill, /tr/rise-to-power/rough-riders |
| booker t washington | /tr/people/booker-t-washington, /tr/presidency/booker-t-washington |
| alice roosevelt longworth | /tr/people/alice-longworth, /tr/people/alice-longworth/complex-legacy |
| sagamore hill | /tr/rise-to-power/sagamore-hill, /tr/homes-and-places/sagamore-hill |
| common misquotes | /tr/quotes/misquotes, /tr/myths/misquotes |
| alice hathaway lee roosevelt | /tr/new-york-politics/alice-lee, /tr/people/alice-lee |
| alice lee | /tr/new-york-politics/alice-lee, /tr/people/alice-lee |
| edith roosevelt | /tr/rise-to-power/edith-roosevelt, /tr/people/edith-roosevelt |
| gifford pinchot | /tr/presidency/conservation/gifford-pinchot, /tr/people/gifford-pinchot |
| elliott roosevelt | /tr/family/elliott-roosevelt, /tr/people/elliott |
| ten facts | /tr/rise-to-power/ten-facts, /tr/badlands/ten-facts, /tr/early-life/ten-facts |
| martha "mittie" bulloch roosevelt | /tr/early-life/mother, /tr/people/mittie |
| 7-day trip | /visit/itineraries/7-day-bismarck-rapid-city, /visit/itineraries/7-day-billings-bismarck |
| teaching theodore roosevelt | /tr/for-educators/high-school, /tr/for-educators/elementary, /tr/for-educators/middle-school |

### Broken links to other websites (fix on the page; /video/ ones come from YouTube descriptions)
| Link | Status | On pages | Video page |
|---|---|---|---|
| https://www.rizzolibookstore.com/product/room-60-years-front-lines-history | 456 | /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/gallery-david-hume-kennerly, /visit/exhibits/kennerly | False |
| https://www.theodorerooseveltcenter.org/subject/white-house | 404 | /tr/presidency/white-house-family/pets, /tr/presidency/white-house-family/pets.html, /tr/presidency/white-house-family/white-house-gang | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/foreign-policy | 404 | /tr/complex-legacy/imperialism, /tr/presidency/panama-canal | False |
| https://abcnews.go.com/US/wireStory/reconstructed-road-opens-grand-views-theodore-roosevelt-national-127851476 | 404 | /press/clips | False |
| https://abcnews.go.com/US/wireStory/theodore-roosevelt-library-opening-visitors-pack-bag-north-126510433 | 404 | /press/clips | False |
| https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Ftedxfargo.us7.list-manage.com%2Ftrack%2Fclick%3Fu%3D42126281e0ac794ca800574d6%26id%3Df7ebdfb4ff%26e%3D1462c24ed9&data=05%7C02%7C%7C35bcbf6698764ab622a208dcb6cfbeee%7Cc3f9fd833dac4d1ea4c3573c4fcf9600%7C0%7C0%7C638586250598216425%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=nXcwCuy9%2FDCyUR0Q0K6LYfUovy2c365RPeUeFVqxr8c%3D&reserved=0 | 404 | /node/30 | False |
| https://nationaltoday.com/us/nd/medora-nd/news/2026/04/01/theodore-roosevelt-presidential-library-nears-completion/ | 404 | /press/clips | False |
| https://www.am1100theflag.com/show-episodes/74671-the-steve-hallstrom-show-episode-174-trump-is-selling-bibles-but-should-he-be | 404 | /press/clips | False |
| https://www.argusleader.com/story/news/2025/07/09/theodore-roosevelt-presidential-library-expected-to-open-in-july-2026/84505352007/ | 402 | /press/clips | False |
| https://www.fargomoorhead.org/teddy-roosevelt-trail/ | 404 | /visit/teddy-trail | False |
| https://www.kvrr.com/2026/06/21/america250-president-trump-to-visit-medora-for-theodore-roosevelt-presidential-library-dedication/ | 404 | /press/clips | False |
| https://www.kvrr.com/2026/06/30/bill-makes-presidential-library-official-home-for-theodore-roosevelt-artifacts-authorizes-funding/ | 404 | /press/clips | False |
| https://www.nationalparkstraveler.org/2026/06/trump-and-burgum-visit-north-dakota-open-theodore-roosevelt-presidential-library | 503 | /press/clips | False |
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
| https://www.theodorerooseveltcenter.org/encyclopedia/americas/panama | 404 | /tr/presidency/panama-canal | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/capitalism-and-labor/interstate-commerce | 404 | /tr/presidency/railroad-regulation | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/capitalism-and-labor/pure-food-drug-act | 404 | /tr/presidency/food-and-drug | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/culture-and-society/the-strenuous-life | 404 | /tr/presidency/strenuous-life-in-office | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/native-americans | 404 | /tr/complex-legacy/native-americans | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/nature-and-conservation | 404 | /tr/homes-and-places/pine-knot | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/people/harvey-wiley | 404 | /tr/presidency/food-and-drug | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/personal-life/family-and-friends/kermit | 404 | /tr/post-presidency/man-in-the-arena | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/politics-and-government/citizenship-in-a-republic | 404 | /tr/post-presidency/man-in-the-arena | False |
| https://www.theodorerooseveltcenter.org/media/Images/Blog/2019/Roosevelt_submarine-1024x854-2.jpg | 404 | /tr/presidency-timeline | False |
| https://www.usatoday.com/story/news/politics/2026/07/01/roosevelt-library-set-to-open-to-public-on-independence-day/90714775007/ | 402 | /press/clips | False |
| https://www.usatoday.com/story/news/politics/2026/07/01/trump-dedicates-new-theodore-roosevelt-library/90760301007/ | 402 | /press/clips | False |
| https://www.usatoday.com/videos/news/local/2026/07/20/griffins-26-m-gift-renames-roosevelt-wing/90984868007/ | 402 | /press/clips | False |

## Structured data (schema.org) for search engines and AI tools
355 of 907 content pages carry their own markup (39%); 9 sitewide issues (1 high). llms.txt on trlibrary.com: yes (draft: https://seo.labs.trlibrary.com/data/site-llms.txt).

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
| low | The live llms.txt has drifted from the site: 24 pages to add | Edit the sections at /admin/content/llms-txt/sections: add the new pages under their heading and remove or repoint the links that left the sitemap. The draft has the wording for each new line. |
| low | 251 articles use the site logo as their Article image | Map the Article image to the page's share image (og:image), falling back to the logo only when a page has none. |
| low | 93 articles are labelled og:type “website” | Set og:type to “article” on /tr, press release and podcast templates (Drupal Metatag). |

### By content type (biggest gaps first)
| Content type | Should carry | Pages | Has it | Incomplete | Fix |
|---|---|---|---|---|---|
| Video pages | VideoObject | 416 | 0 | 0 | Add VideoObject JSON-LD to the video view template from the stored YouTube data (title, description, thumbnail, publish date, duration). |
| Good Citizen episodes | PodcastEpisode | 74 | 0 | 0 | Add PodcastEpisode JSON-LD to the podcast episode template (title, summary, release date, Simplecast player). |
| Trip itineraries | TouristTrip | 20 | 0 | 0 | Add TouristTrip JSON-LD to the itinerary template, listing each stop. Check the drafted stop list: it's taken from the page headings. |
| Video playlists | ItemList / VideoObject | 40 | 0 | 0 | Add ItemList of VideoObject JSON-LD to the playlist template. Drupal already stores each video's YouTube data, including its publish date (uploadDate). |
| Press releases | Article / NewsArticle | 19 | 19 | 19 | Add NewsArticle JSON-LD to the press release template, using the release date field. |
| Trustee profiles | Person / ProfilePage | 12 | 12 | 12 | Add ProfilePage + Person JSON-LD (role: Trustee) to the trustee template. |
| Pages with Q&A | FAQPage | 21 | 20 | 0 | Add FAQPage JSON-LD to the accordion paragraph type: when every item's title is a question, output each as Question/Answer. One template change covers every FAQ page. |
| Good Citizen podcast page | PodcastSeries | 1 | 0 | 0 | Add PodcastSeries JSON-LD to the podcast landing page. |
| TR history section pages | Article / CollectionPage | 55 | 54 | 0 | Add CollectionPage JSON-LD to the /tr section landing template. |
| Calendar events | Event | 31 | 31 | 1 | Add Event JSON-LD to the Event content type template, filled from the event's date, time, price and ticket fields. One template change covers every event. |
| Staff profiles | Person / ProfilePage | 42 | 42 | 0 | Add ProfilePage + Person JSON-LD to the staff member template (name, job title, photo). |
| TR history articles | Article | 164 | 164 | 0 | Add Article JSON-LD to the /tr article template with about = Theodore Roosevelt (the sitewide #theodore-roosevelt entity) and dateModified from the node's changed date. |
| TR history: people | Article | 27 | 27 | 0 | Add Article JSON-LD to the /tr people template, with an 'about' Person; a field for the person's Wikidata link makes it precise. |
| TR history: speeches | Article | 6 | 6 | 0 | Add Article JSON-LD with an 'about' CreativeWork (the speech, author: Theodore Roosevelt). |

## Ticket checkout (GA4, rates only)
Checkout completion – (prior –); store visitors who buy 11% (prior 27%); ticket page to store 37%. Steps the store doesn't report: view_item, add_to_cart, begin_checkout, add_payment_info.

Store frustration signals (last 3 days, Clarity): dead clicks 7.7% of sessions, rage clicks 0.2%, quick backs 4.2%, scroll depth 35.8%.

| Store page | Dead % | Rage % | Quick back % | Scroll % |
|---|---|---|---|---|
| tickets | 0 | 0 | 0 | 7 |
| private-events/inquiry | 0 | 0 | 0 | 100 |
| visit/national-park | 0 | 0 | 0 | 6 |
| membership/join | 0 | 0 | 0 | 100 |
| search | 0 | 0 | 100 | 53 |
| visit/biking | 0 | 0 | 0 | 3 |
| visit/itineraries/one-day | 0 | 0 | 0 | 59 |
| visit/itineraries/north-on-29 | 0 | 0 | 0 | 10 |
| holiday-2026 | 0 | 0 | 0 | 9 |
| project/living-building-challenge | 0 | 0 | 0 | 34 |
| visit/itineraries/presidential-libraries | 0 | 0 | 0 | 100 |
| holidaytrees | 0 | 0 | 0 | 10 |
| orders/tickets | 0 | 0 | 12.5 | 79.2 |
| tr/presidency/race | 0 | 0 | 0 | 9 |
| visit | 0 | 0 | 0 | 30 |
| visit/itineraries/3-days-medora | 0 | 0 | 0 | 12 |
| tr/presidency/executive-actions/story | 50 | 0 | 0 | 100 |
| tr/rise-to-power/spanish-american-war | 0 | 0 | 0 | 39.4 |
| tr/people | 20 | 0 | 0 | 61.3 |
| tr/people/alice-longworth/1905-asia-mission | 0 | 0 | 0 | 73 |
| visit/itineraries/chicago-badlands | 0 | 0 | 0 | 11 |
| tr/for-educators/elementary | 100 | 0 | 0 | 96 |
| visit/itineraries/enchanted-highway | 0 | 0 | 0 | 21 |
| visit/scenic-drives | 0 | 0 | 0 | 8 |
| staff-members/rachel-moats | 0 | 0 | 0 | 100 |
| calendar/special-event/elkhorn-evenings | 0 | 0 | 0 | 29 |
| about/press/press-releases/trplf-elects-spencer-zwick-board | 0 | 0 | 0 | 84 |
| tr/fake-quotes | 20 | 0 | 0 | 23.6 |
| / | 0 | 0 | 0 | 8.5 |
| checkout/process | 100 | 0 | 0 | 94 |
| membership | 0 | 0 | 0 | 23 |
| tr/presidency/railroad-regulation | 20 | 0 | 0 | 28.3 |
| orders/calendar | 0 | 0 | 0 | 99.8 |
| tr/post-presidency/new-nationalism | 0 | 0 | 0 | 5 |
| checkout/confirm | 0 | 0 | 0 | 99.9 |
| tr/tr-mount-rushmore | 25 | 12.5 | 0 | 78.5 |
| tr/people/leonard-wood | 50 | 0 | 0 | 16.8 |
| tr/people/john-muir | 0 | 0 | 0 | 16 |
| visit/planner | 0 | 0 | 0 | 92 |
| tr/for-educators/middle-school | 66.7 | 0 | 33.3 | 75 |
| calendar | 0 | 0 | 0 | 90 |
| next-250 | 14.3 | 0 | 0 | 54.8 |
| tr/new-york-politics/double-tragedy | 0 | 0 | 0 | 98 |
| tr/rise-to-power/jacob-riis | 33.3 | 0 | 0 | 23.1 |
| tr/presidency/indian-policy | 0 | 0 | 0 | 81 |
| auth/members | 21.4 | 0 | 7.2 | 94 |
| tr/presidency/foreign-policy | 9.1 | 0 | 0 | 28.9 |
| about/press/press-releases/theodore-roosevelt-presidential-library-opening-celebrations-july-4-2026 | 0 | 0 | 0 | 86 |
| visit/groups/field-trips | 0 | 0 | 50 | 56.5 |
| visit/one-medora | 0 | 0 | 50 | 98.3 |
| membership/profile | 0 | 0 | 0 | 100 |
| quiz/gilded-age | 0 | 0 | 0 | 100 |
| teach-tr | 0 | 0 | 0 | 60 |
| visit/faq/tickets | 0 | 0 | 33.3 | 94 |
| tr/presidency/executive-power | 0 | 0 | 0 | 62 |
| visit/stargazing/northern-lights | 0 | 0 | 0 | 63.7 |
| tr/presidency/conservation/national-forests | 0 | 0 | 0 | 98 |
| tr/presidency | 0 | 0 | 0 | 6 |
| tr/presidency/strenuous-life-in-office | 0 | 0 | 0 | 18 |
| tr/kids-timeline | 20 | 0 | 0 | 69.8 |
| visit/camping | 0 | 0 | 50 | 100 |
| tr/5-big-adventures | 0 | 0 | 0 | 78 |
| tr/complex-legacy/equestrian-statue | 0 | 0 | 0 | 13 |
| tr/presidency/conservation/john-muir | 0 | 0 | 0 | 51.3 |
| visit/maps/print | 0 | 0 | 0 | 99 |
| research/books-by-roosevelt | 100 | 0 | 0 | 73 |
| tr/presidency/conservation | 0 | 0 | 0 | 54.2 |
| video/view/gPqE13bB8YI | 0 | 0 | 0 | 17 |
| visit/maps/campus | 0 | 0 | 0 | 100 |
| tr/tr-save-the-bison | 0 | 0 | 0 | 51 |
| bullet-speech | 0 | 0 | 0 | 99 |
| tr/post-presidency | 0 | 0 | 0 | 78.5 |
| contact | 0 | 0 | 0 | 37 |
| visit/itineraries/13-day-denver-wyoming | 0 | 0 | 0 | 4 |
| visit/hunting-fishing | 0 | 0 | 100 | 14 |
| tr/badlands | 0 | 0 | 0 | 20.4 |
| tr/presidency/elections | 40 | 0 | 0 | 38.6 |
| tr/quotes/citizenship | 50 | 0 | 0 | 34 |
| about/press/press-releases/equestrian-statue-heading-trpl | 0 | 0 | 0 | 80 |
| video/view/qrwdZmqFO5A | 0 | 0 | 0 | 35 |
| calendar/specialty-tour | 0 | 0 | 0 | 100 |
| visit/exhibits/artificial-intelligence | 0 | 0 | 0 | 44 |
| tr/early-life/family-travels | 0 | 0 | 0 | 48 |
| tr/family/fdr-connection | 100 | 0 | 0 | 100 |
| support | 0 | 0 | 0 | 12.2 |
| staff-members/clancy-griggs | 0 | 0 | 0 | 71 |
| visit/tours | 0 | 0 | 0 | 92 |
| video/tr-history | 0 | 0 | 100 | 59 |
| tr/quotes | 0 | 0 | 100 | 93 |
| about/trustees | 0 | 0 | 25 | 69.1 |
| research/archives | 33.3 | 0 | 0 | 95 |
| tr/presidency/panama-canal | 32 | 4 | 4 | 30.4 |
| staff-members/susan-sarna | 0 | 0 | 0 | 97 |
| tr/quotes/strenuous-life | 0 | 0 | 0 | 33.4 |
| project/sustainability | 0 | 0 | 12.5 | 61.9 |
| tr | 0 | 0 | 100 | 27 |
| private-events | 0 | 0 | 0 | 11 |
| visit/directions | 0 | 0 | 9.1 | 21.6 |
| tr/presidency/executive-actions/action | 0 | 0 | 0 | 44.5 |
| events/teddycon | 0 | 0 | 0 | 98 |
| visit/eat | 0 | 0 | 12.5 | 20.6 |
| tr/people/quanah-parker | 0 | 0 | 0 | 57 |
| tr/conservation | 0 | 0 | 0 | 100 |
| membership/detail | 0 | 0 | 75 | 100 |
| quiz | 0 | 0 | 0 | 54.5 |
| tr/presidency/conservation/national-monuments | 0 | 0 | 0 | 62 |
| podcast/good-citizen/rahm-emanuel-fight-center-and-winning-lottery-life | 0 | 0 | 0 | 39 |
| about/trustees/john-palfrey | 0 | 0 | 0 | 71 |
| calendar/specialty-tour/theodore-roosevelt-and-american-empire-tour | 0 | 0 | 0 | 80 |
| tr/presidency/brownsville | 0 | 0 | 0 | 19.5 |
| tr/early-life/family-roots | 0 | 0 | 0 | 42.5 |
| staff-members | 25 | 0 | 25 | 69.1 |
| about/trustees/victoria-chambers | 0 | 0 | 0 | 93 |
| tr/presidency/nobel-peace-prize | 12.5 | 0 | 0 | 65.4 |
| about | 0 | 0 | 0 | 100 |
| research/family-tree | 0 | 0 | 0 | 99 |
| visit/tickets/plan-ahead | 0 | 0 | 0 | 45 |
| tr/quotes/leadership | 0 | 0 | 0 | 8 |
| tr/books-and-writings | 0 | 0 | 0 | 99 |
| calendar/special-event | 0 | 0 | 0 | 100 |
| visit/itineraries/weekend-drives | 0 | 0 | 0 | 10 |
| tr/legacy/the-library | 0 | 0 | 0 | 22.9 |
| tr/presidency/executive-actions | 0 | 0 | 12.5 | 12 |
| tr/timeline | 10 | 0 | 0 | 27.1 |
| digital-guide | 0 | 0 | 0 | 81 |
| quiz/progressive-era | 0 | 0 | 0 | 92 |
| tr/legacy | 0 | 0 | 0 | 89 |
| calendar/special-event/butchery-workshop | 0 | 0 | 0 | 100 |
| visit/exhibits | 15.4 | 0 | 7.7 | 68.9 |
| tr/speeches/confession-of-faith | 0 | 0 | 0 | 16 |
| orders/forms | 0 | 0 | 0 | 100 |
| about/trustees/dr-chevy-humphrey | 0 | 0 | 0 | 83 |
| tr/people/booker-t-washington | 25 | 0 | 0 | 50.4 |
| staff-members/chris-blackwell | 100 | 0 | 0 | 91 |
| join-us | 0 | 0 | 0 | 48.5 |
| events/detail | 0 | 0 | 0 | 100 |
| staff-members/alice-wynd | 0 | 0 | 0 | 89 |
| visit/hiking | 0 | 0 | 33.3 | 78 |
| about/trustees/doris-kearns-goodwin | 0 | 0 | 0 | 86 |
| tr/people/medora-de-mores | 0 | 0 | 0 | 100 |
| tr/early-life/childhood-illness | 0 | 0 | 0 | 21 |
| tr/myths | 0 | 0 | 0 | 80 |
| video/view/FH2iglgaMZE | 0 | 0 | 0 | 67 |
| tr/complex-legacy/race | 0 | 0 | 0 | 23.2 |
| tr/post-presidency/final-visit-medora | 100 | 0 | 0 | 75 |
| tr/badlands/frontier-life | 66.7 | 0 | 0 | 22 |
| tr/badlands/day-in-the-life | 0 | 0 | 0 | 38.3 |
| visit/lodging | 15.4 | 0 | 7.7 | 37.9 |
| tr/presidency/white-house-family/pets | 0 | 0 | 0 | 81 |
| tr/rise-to-power | 0 | 0 | 0 | 84.5 |
| tr/presidency/conservation/governors-conference | 0 | 0 | 0 | 95 |
| visit/itineraries/conservation | 100 | 0 | 0 | 25 |
| tr/post-presidency/river-of-doubt | 14.3 | 0 | 0 | 58.2 |
| tr/complex-legacy | 0 | 0 | 0 | 50 |
| visit/exhibits/kennerly | 0 | 0 | 0 | 68.5 |
| tr/speeches/strenuous-life | 0 | 0 | 25 | 70 |
| tr/new-york-politics | 0 | 0 | 0 | 66 |
| video/view/Hjg-Lz0WqnA | 0 | 0 | 0 | 53 |
| about/trustees/theodore-roosevelt-v | 0 | 0 | 0 | 96 |
| tr/teddy-nickname | 37.5 | 0 | 0 | 33.2 |
| tr/people/henry-cabot-lodge | 100 | 0 | 0 | 10 |
| staff-members/sigrid-letcher | 0 | 0 | 0 | 88 |
| tr/presidency/food-and-drug | 21.1 | 0 | 0 | 33.5 |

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
