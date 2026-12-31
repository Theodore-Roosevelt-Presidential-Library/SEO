# trlibrary.com search & AI visibility digest
Generated 2026-12-31T13:23:45+00:00 from https://seo.labs.trlibrary.com. Full data: see 'Raw data' at the end.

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
49 tasks (2 search, 22 audit, 6 internal links, 17 structured data, 2 AI visibility); 11 with FiveJars or blocked. Ranked by severity x the Google audience of the pages involved. Full lists, every page, and step-by-step Drupal recipes: https://seo.labs.trlibrary.com/data/work_queue.json

### This week's moves
1. **Broken internal addresses: add 301 redirects** (`links:broken`): high priority; pages involved get 496 Google impressions (28 days). Start with: /orders/613/tickets; /orders/613/calendar; /events/613/detail/6a04cbc9b396e88c8b5609dd.
2. **The Theodore Roosevelt entity has 2 values to fix** (`schema:sitewide:tr_entity_values`): medium priority; affects the whole site. Start with: Every /tr page repeats this entity, so a wrong or missing value repeats on all of them. alternateName lacks “Teddy Roosevelt” · award holds several honors in one string; list each one separately.
3. **Pages ranking well that people skip: rewrite title and description** (`search:low_ctr`): medium priority; pages involved get 1,574,457 Google impressions (28 days). Start with: /tr/presidency/brownsville; /tr/family/family-tree; /tr/presidency/roosevelt-corollary.

### What else we checked (and why it can wait)
- Restaurant and store hours are listed as the museum's hours (`schema:sitewide:mixed_hours`): FiveJars work; send as a ticket
- Same topic on two pages (merge or differentiate) (`links:duplicate_topics`): needs a decision first (merge or archive)
- Add internal links where pages already mention each other (`links:add`): same area as a move this week (internal links); next in line
- Strengthen pages ranking just off the top for searches people make (`search:striking_distance`): same area as a move this week (search); next in line
- Pages nothing links to (`links:orphans`): same area as a move this week (internal links); next in line
- No H1 heading (`audit:h1_missing`): smaller reach (52,776 Google impressions vs 496 for this week's moves)
- Get onto pages AI cites that leave the Library out (`ai:ask_to_be_added`): smaller reach (0 Google impressions vs 496 for this week's moves)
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
| 6 | Add internal links where pages already mention each other | internal links | TRPL | 575 | to do | links:add |
| 7 | Strengthen pages ranking just off the top for searches people make | search | TRPL | 30 | to do | search:striking_distance |
| 8 | Pages nothing links to | internal links | TRPL | 42 | to do | links:orphans |
| 9 | No H1 heading | audit | TRPL | 29 | to do | audit:h1_missing |
| 10 | Get onto pages AI cites that leave the Library out | ai visibility | TRPL | 2 | to do | ai:ask_to_be_added |
| 11 | TR history section pages: add Article / CollectionPage markup (template, all pages at once) | structured data | FiveJars | 1 | to do | schema:tr_hubs |
| 12 | Same title as another page | audit | TRPL | 32 | to do | audit:title_duplicate |
| 13 | Searches AI assistants run where trlibrary.com isn't on page one | ai visibility | TRPL | 2 | to do | ai:searches_we_miss |
| 14 | Turn on IndexNow so Bing and Copilot see changes within hours | audit | FiveJars | 1 | to do | setup:indexnow |
| 15 | Same title as another page (Video pages: fix once in the video template) | audit | FiveJars | 32 | to do | audit:title_duplicate:template |
| 16 | Missing Open Graph tags | audit | TRPL | 10 | to do | audit:og_missing |
| 17 | The live llms.txt has drifted from the site: 26 pages to add | structured data | TRPL | 1 | to do | schema:sitewide:llms_drift |
| 18 | 256 articles use the site logo as their Article image | structured data | FiveJars | 1 | to do | schema:sitewide:article_image |
| 19 | No meta description (Video pages: fix once in the video template) | audit | FiveJars | 17 | to do | audit:meta_missing:template |
| 20 | Missing Open Graph tags (Video pages: fix once in the video template) | audit | FiveJars | 17 | to do | audit:og_missing:template |
| 21 | Links that go through a redirect | internal links | TRPL | 73 | to do | links:via_redirect |
| 22 | Sitemap lists a /node/ URL instead of a readable path | audit | TRPL | 35 | to do | audit:unaliased_url |
| 23 | Related pages that don't link to each other | internal links | TRPL | 26 | to do | links:related |
| 24 | Heading levels skip (e.g. H2 straight to H4) | audit | TRPL | 157 | to do | audit:heading_skip |
| 25 | Title over 60 characters, not counting the site-name suffix | audit | TRPL | 93 | to do | audit:title_too_long |
| 26 | No meta description | audit | TRPL | 9 | to do | audit:meta_missing |
| 27 | More than 4 clicks from the homepage | audit | TRPL | 142 | to do | audit:deep_page |
| 28 | Under 150 words of body text | audit | TRPL | 227 | to do | audit:thin_content |
| 29 | Title under 15 characters, not counting the site-name suffix | audit | TRPL | 140 | to do | audit:title_too_short |
| 30 | Same meta description as another page | audit | TRPL | 45 | to do | audit:meta_duplicate |

### Task details (TRPL can do these now)
**1. Broken internal addresses: add 301 redirects** (`links:broken`, 8 items)
- How: Configuration > Search and metadata > URL redirects > Add redirect: From = broken path, To = target, 301. If Drupal warns the path looks valid, submit again. Bulk: import redirects.csv. Also fix the link on the source page when the target is known.
- Done when: The old address returns 301 to the target
  - `/orders/613/tickets`, 131 impr., -> https://access.trlibrary.com/orders/613/tickets (high)
  - `/orders/613/calendar`, 131 impr., -> https://access.trlibrary.com/orders/613/calendar (high)
  - `/events/613/detail/6a04cbc9b396e88c8b5609dd`, -> https://access.trlibrary.com/events/613/detail/6a04cbc9b396e88c8b5609dd (high)
  - `/auth/613/members`, 74 impr., -> https://access.trlibrary.com/auth/613/members (high)
  - `/about/trustees/edward-okeefe`, -> /podcast/good-citizen/edward-okeefe (high)
  - `/events/613/detail/6a4a8cb76c7bf23066004d67`, -> https://access.trlibrary.com/events/613/detail/6a4a8cb76c7bf23066004d67 (high)
  - `/place/land/badlands`, -> /quiz/badlands (medium)
  - `/membership/613/join`, 160 impr., -> /membership (low)

**3. The Theodore Roosevelt entity has 2 values to fix** (`schema:sitewide:tr_entity_values`, 1 items)
- How: Edit the meta tags of the “Who was TR” hub page (Schema.org Person). The values are set once there and FiveJars' code prints them on every /tr page. Check names and dates against the Historical Accuracy Standard before saving.
- Done when: The issue no longer appears in schema.json after the next weekly run

**4. Pages ranking well that people skip: rewrite title and description** (`search:low_ctr`, 20 items)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: Click-through rate rises at the same position (change log before/after)
  - `/tr/presidency/brownsville`, 343,018 impr.
  - `/tr/family/family-tree`, 158,813 impr.
  - `/tr/presidency/roosevelt-corollary`, 98,942 impr.
  - `/tr/family/fdr-connection`, 76,237 impr.
  - `/tr/tr-mount-rushmore`, 206,424 impr.
  - `/tr/presidency/square-deal`, 83,560 impr.
  - `/tr/presidency/bully-pulpit`, 51,771 impr.
  - `/tr/presidency/trust-busting`, 55,309 impr.
  - ...and 12 more in work_queue.json

**5. Same topic on two pages (merge or differentiate)** (`links:duplicate_topics`, 20 items)
- How: Two pages compete for one subject. Pick the stronger page (clicks, depth), move anything unique onto it, then archive the other and add a 301 from its alias and /node/NID. Get approval first; draft before publishing.
- Done when: One page per topic; the other 301s to it
  - `/tr/tr-mount-rushmore`, 223,094 impr., mount rushmore: /tr/tr-mount-rushmore vs /tr/legacy/mount-rushmore
  - `/tr/rise-to-power/san-juan-hill`, 37,342 impr., rough riders: /tr/rise-to-power/san-juan-hill vs /tr/rise-to-power/rough-riders
  - `/tr/rise-to-power/sagamore-hill`, 29,210 impr., sagamore hill: /tr/rise-to-power/sagamore-hill vs /tr/homes-and-places/sagamore-hill
  - `/tr/quotes/misquotes`, 23,154 impr., common misquotes: /tr/quotes/misquotes vs /tr/myths/misquotes
  - `/tr/people/booker-t-washington`, 22,037 impr., booker t washington: /tr/people/booker-t-washington vs /tr/presidency/booker-t-washington
  - `/tr/people/alice-longworth`, 20,356 impr., alice roosevelt longworth: /tr/people/alice-longworth vs /tr/people/alice-longworth/complex-legacy
  - `/tr/new-york-politics/alice-lee`, 12,697 impr., alice hathaway lee roosevelt: /tr/new-york-politics/alice-lee vs /tr/people/alice-lee
  - `/tr/new-york-politics/alice-lee`, 12,697 impr., alice lee: /tr/new-york-politics/alice-lee vs /tr/people/alice-lee
  - ...and 12 more in work_queue.json

**6. Add internal links where pages already mention each other** (`links:add`, 575 items)
- How: Open the source page's Layout. Edit the text block that contains the context sentence and turn the [[bracketed]] words into a link to the target path (relative, e.g. /tr/tr-shot). Don't write new sentences just to hold a link. Save the block, then Save layout.
- Done when: The link appears on the source page; the target's links-in count rises next week
  - `/tr/timeline`, 46,242 impr., [[Roosevelt family]] -> /tr/family; [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Quentin Roosevelt]] -> /tr/people/quentin
  - `/visit/exhibits/main`, 4,597 impr., [[Roosevelt family]] -> /tr/family; [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill
  - `/tr`, 9,759 impr., [[Bully Pulpit]] -> /tr/presidency/bully-pulpit; [[Booker T. Washington]] -> /tr/people/booker-t-washington; [[Ted Jr]] -> /tr/people/ted-jr
  - `/tr/presidency/white-house-family`, 2,005 impr., [[Quentin Roosevelt]] -> /tr/people/quentin; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Edith Roosevelt]] -> /tr/rise-to-power/edith-roosevelt
  - `/podcast/good-citizen/edward-okeefe`, 451 impr., [[rough riders]] -> /tr/rise-to-power/san-juan-hill; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[executive power]] -> /tr/presidency/executive-power
  - `/tr/thanksgiving`, 341 impr., [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Pine Knot]] -> /tr/homes-and-places/pine-knot
  - `/tr/family/family-tree`, 158,813 impr., [[Quentin Roosevelt]] -> /tr/people/quentin; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Kermit Roosevelt]] -> /tr/people/kermit
  - `/tr/birthday`, 2,686 impr., [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Alice Hathaway Lee]] -> /tr/new-york-politics/alice-lee; [[Governor of New York]] -> /tr/rise-to-power/governor
  - ...and 261 more in work_queue.json

**7. Strengthen pages ranking just off the top for searches people make** (`search:striking_distance`, 30 items)
- How: Open the page and make it the best answer to that exact search: use the search's words in the title or a heading, answer it plainly in the first paragraph, add the specifics people want (facts already on the site), and link to it from 2-3 related pages. Don't rewrite a page that already ranks in the top 3 for its main search.
- Done when: Average position for the search improves over the next 4 weeks (change log before/after)
  - `/tr/post-presidency/river-of-doubt`, 55,033 impr., "roosevelt river" #7.8, move up from #8 to about #5, upside ~3302 clicks/28d
  - `/tr/presidency/square-deal`, 28,124 impr., "square deal" #4.2, move up from #4 to about #3, upside ~2984 clicks/28d
  - `/tr/presidency/bully-pulpit`, 25,899 impr., "bully pulpit" #4.5, move up from #4 to about #3, upside ~2823 clicks/28d
  - `/tr/tr-mount-rushmore`, 12,440 impr., "mount rushmore presidents" #4.3, move up from #4 to about #3, upside ~1341 clicks/28d
  - `/tr/people/quentin`, 21,401 impr., "quentin roosevelt" #9.8, move up from #10 to about #5, upside ~1282 clicks/28d
  - `/tr/tr-mount-rushmore`, 28,169 impr., "mount rushmore" #11.1, move up from #11 to about #8, upside ~839 clicks/28d
  - `/tr/people/jacob-riis`, 15,199 impr., "jacob riis" #8.1, move up from #8 to about #5, upside ~815 clicks/28d
  - `/tr/tr-mount-rushmore`, 6,759 impr., "who is on mount rushmore" #5.2, move up from #5 to about #3, upside ~733 clicks/28d
  - ...and 22 more in work_queue.json

**8. Pages nothing links to** (`links:orphans`, 42 items)
- How: Add 2-3 links to this page from the pages listed under 'link from' (each has the sentence and words to link).
- Done when: At least two pages link in
  - `/tr/tr-importance`, 39,777 impr.
  - `/tr/pre-presidency-political-accomplishments`, 30,203 impr.
  - `/tr/10-myths-teddy-bear`, 15,135 impr.
  - `/tr/fake-quotes`, 9,415 impr.
  - `/programs`, 7,302 impr.
  - `/research/books-by-roosevelt`, 6,740 impr.
  - `/join-us`, 5,256 impr.
  - `/tr/5-big-adventures`, 4,390 impr.
  - ...and 34 more in work_queue.json

**9. No H1 heading** (`audit:h1_missing`, 29 pages)
- How: Open the page's Layout (/node/NID/layout). Make sure the top section shows the page title block (Content fields > Title), which renders as the H1; or change the first heading in the top text block to Heading 1. Save layout.
- Done when: Exactly one H1
  - `/tr/presidency/executive-actions/action`, 33,611 impr., no H1
  - `/tr/presidency/executive-actions/story`, 15,342 impr., no H1
  - `/research/family-tree`, 2,192 impr., no H1
  - `/grand-opening/photos/july4`, 402 impr., no H1
  - `/research/network`, 253 impr., no H1
  - `/visit/maps/campus`, 249 impr., no H1
  - `/private-events/spaces`, 132 impr., no H1
  - `/grand-opening/photos/july3`, 120 impr., no H1
  - ...and 21 more in work_queue.json

**10. Get onto pages AI cites that leave the Library out** (`ai:ask_to_be_added`, 2 items)
- How: Read the page. If it's a list of things to do or a travel guide that names nearby attractions, find the author or the update/contact link and ask to be added, with a two-sentence blurb (what the Library is, why it's worth the stop, about 3 1/2 hours) and a photo. Draft the note for approval; nothing goes out without it.
- Done when: The page names the Library (next weekly run re-reads it)
  - `https://wanderlog.com`, other, cited in 1 answers; names North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park, Maltese Cross Cabin
  - `https://discovermedora.com`, other, cited in 1 answers; names North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park, Maltese Cross Cabin

**12. Same title as another page** (`audit:title_duplicate`, 32 pages)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: No other page has the same title
  - `/visit/exhibits/kennerly`, 4,773 impr., title "In the Room: David Hume Kennerly Photo Exhibition" (49 chars), same as /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf
  - `/project/native-plant-project`, 446 impr., title "Native Plant Project" (20 chars), same as /video/view/1SqdaUrbU7U
  - `/events/teddycon`, 357 impr., title "Theodore Roosevelt Convention (#TeddyCon)" (41 chars), same as /event/24
  - `/visit/accessibility`, 189 impr., title "Accessibility" (13 chars), same as /visit/faq/accessibility
  - `/alexander-hamilton-speaks`, 151 impr., title "Alexander Hamilton Speaks" (25 chars), same as /hamilton-speaks-the-study
  - `/node/246`, 119 impr., title "Book Talk: Candice Millard's The River of Doubt" (47 chars), same as /video/view/dRIXs_adw7U
  - `/press/clips`, 87 impr., title "In the News" (11 chars), same as /video/in-the-news
  - `/gwti-250`, 77 impr., title "From Precedent to Power: Teaching Executive Authority Through George Washington and Theodore Roosevelt" (102 chars), same as /calendar/special-event/precedent-power-teaching-executive-authority-through-george-washington-and
  - ...and 24 more in work_queue.json

**13. Searches AI assistants run where trlibrary.com isn't on page one** (`ai:searches_we_miss`, 2 items)
- How: These are the searches the assistants ran before answering a question where they left the Library out. Find the trlibrary.com page that should answer each one (or note that none does). Strengthen that page for the search: say it in the title or a heading and answer it in the first paragraph, with facts already on the site. If no page fits, propose one.
- Done when: trlibrary.com ranks top 10 for the search (Search Console) and the next AI run cites it
  - `Medora ND indoor activities`, run by Gemini; we rank nowhere
  - `indoor things to do in Medora ND bad weather museums`, run by Gemini; we rank nowhere

**16. Missing Open Graph tags** (`audit:og_missing`, 10 pages)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: og:title and og:description are present
  - `/visit/teddy-trail`, 756 impr.
  - `/rsvp/midwinter`, 38 impr.
  - `/quiz/who-was-tr`, 35 impr.
  - `/project/how-the-library-works`, 29 impr.
  - `/birthdaycard`, 13 impr.
  - `/quiz/native-plant-project`, 7 impr.
  - `/quiz/badlands-wildlife-family`, 5 impr.
  - `/quiz/the-boardwalk`, 4 impr.
  - ...and 2 more in work_queue.json

**17. The live llms.txt has drifted from the site: 26 pages to add** (`schema:sitewide:llms_drift`, 1 items)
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
| /tr/tr-mount-rushmore | 206424 | – | [[executive power]] -> /tr/presidency/executive-power | – |  |
| /tr/family/family-tree | 158813 | – | [[Quentin Roosevelt]] -> /tr/people/quentin; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Kermit Roosevelt]] -> /tr/people/kermit | – |  |
| /tr/family | 81747 | – | [[World War I]] -> /tr/people/ethel/world-war-i | – |  |
| /tr/family/fdr-connection | 76237 | – | [[Assistant Secretary of the Navy]] -> /tr/rise-to-power/assistant-navy-secretary | – |  |
| /tr/presidency/bully-pulpit | 51771 | – | [[Doris Kearns Goodwin]] -> /about/trustees/doris-kearns-goodwin | – |  |
| / | 46719 | title_too_long, heading_skip | – | – |  |
| /tr/timeline | 46242 | heading_skip | [[Roosevelt family]] -> /tr/family; [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Quentin Roosevelt]] -> /tr/people/quentin | – |  |
| /tr/presidency-timeline | 40715 | heading_skip | [[Nobel Peace Prize]] -> /tr/presidency/nobel-peace-prize | – |  |
| /tr/tr-importance | 37991 | – | [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill; [[Leonard Wood]] -> /tr/people/leonard-wood; [[national forests]] -> /tr/presidency/conservation/national-forests | – |  |
| /bullet-speech | 34500 | deep_page, h1_multiple | – | – |  |
| /tr/presidency/executive-actions/action | 33611 | h1_missing, thin_content | – | – |  |
| /tr/pre-presidency-political-accomplishments | 28052 | – | [[Naval War of 1812]] -> /tr/new-york-politics/naval-war-of-1812 | – |  |
| /tr/complex-legacy/imperialism | 26981 | title_too_long | [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill | – |  |
| /visit/directions | 26273 | – | [[Little Missouri River]] -> /visit/little-missouri-river | – |  |
| /tr/presidency/foreign-policy | 26111 | – | [[executive power]] -> /tr/presidency/executive-power | – |  |

### Waiting on FiveJars or blocked (already ticketed; check whether they've landed, don't re-ask)
- Sitewide markup doesn't link to the Library's Wikipedia entry (`schema:sitewide:sameas`): blocked, the per-page sameAs field is capped at 255 characters; FiveJars asked to raise it. Wikidata is in place; Wikipedia and Bluesky go back in once it's raised
- No admission information in the markup (`schema:sitewide:admission`)
- Good Citizen episodes: add PodcastEpisode markup (template, all pages at once) (`schema:podcast_episode`)
- Trip itineraries: add TouristTrip markup (template, all pages at once) (`schema:itineraries`)
- Good Citizen podcast page: add PodcastSeries markup (template, all pages at once) (`schema:podcast_series`)
- Video playlists: add ItemList / VideoObject markup (template, all pages at once) (`schema:video_playlists`)
- 279 pages have dates without a colon in the time zone (`schema:sitewide:date_format`)
- 93 articles are labelled og:type “website” (`schema:sitewide:og_type`)
- Pages with Q&A: add FAQPage markup (template, all pages at once) (`schema:faq`)
- Press releases: add Article / NewsArticle markup (template, all pages at once) (`schema:press`)
- Trustee profiles: add Person / ProfilePage markup (template, all pages at once) (`schema:trustees`)


## Data freshness
| Source | State | Updated | Details |
|---|---|---|---|
| audit | ok | 2026-12-28T12:34:11+00:00 | Crawled 1168 pages, health 96/100 |
| ranks | ok | 2026-12-28T12:43:09+00:00 | 45 keywords checked |
| opportunities | ok | 2026-12-31T13:23:36+00:00 | 131 striking-distance queries, 59 low-CTR pages |
| gsc | ok | 2026-12-31T13:23:36+00:00 | 25000 queries, 3723 pages (2026-12-01 to 2026-12-28); 270 changed pages tracked |
| ai_visibility | error | 2026-12-28T12:46:10+00:00 | 23 answers from ChatGPT, Gemini, Perplexity; 46 failed: OpenAI 404: {   "error": {     "message": "The model `gpt-5-mini` has been deprecated, learn more here: https://platform.openai.com/docs/deprecations" |
| tips | ok | 2026-12-28T13:04:23+00:00 | Gemini wrote tips for 8 pages |
| digest | ok | 2026-12-30T13:24:08+00:00 | llms.txt, digest.md and digest.json rebuilt |
| checkout | ok | 2026-12-31T13:23:45+00:00 | Checkout completion n/a; steps not tracked: view_item, add_to_cart, begin_checkout, add_payment_info |
| curate | ok | 2026-12-28T12:34:11+00:00 | 25 discovered keywords and 8 discovered questions tracked; 0 changes today |
| ux | ok | 2026-12-28T12:57:24+00:00 | 82 pages; PageSpeed on 82; AI task check by gemini (gemini-3.8-flash); GA4 on; Clarity off |
| links | ok | 2026-12-28T12:59:19+00:00 | 1204 pages crawled; 8 broken internal links (redirects proposed); 696 suggested links; 42 orphan pages; 26 related pairs without links |
| schema | ok | 2026-12-28T13:01:05+00:00 | 780/917 content pages have their own markup; 9 sitewide issues |
| indexnow | skipped | 2026-12-31T13:23:45+00:00 | No IndexNow key yet: see the work queue task 'Turn on IndexNow'. |

## Google Search (Search Console)
2026-12-01 to 2026-12-28 vs the prior 28 days: **35,311 clicks** (prior 36,496), 2,951,974 impressions (prior 2,826,829), CTR 1.2% (prior 1.3%), average position 5.7 (prior 5.7). Branded clicks 7193, non-branded 10330, search term hidden by Google 17788.

### Top non-branded searches (people who didn't search our name)
| Search | Clicks | Impr. | Pos. |
|---|---|---|---|
| brownsville affair | 4 | 340406 | 2.1 |
| roosevelt family | 9 | 149019 | 3.3 |
| roosevelt river | 1 | 55733 | 7.8 |
| quentin roosevelt | 5 | 28364 | 10 |
| mount rushmore | 6 | 28248 | 11.1 |
| square deal | 110 | 28148 | 4.2 |
| bully pulpit | 27 | 25899 | 4.5 |
| theodore roosevelt | 84 | 25476 | 6 |
| sagamore hill | 0 | 22908 | 8.5 |
| roosevelt corollary | 45 | 22221 | 3.7 |
| enchanted highway | 0 | 18677 | 7.5 |
| jacob riis | 97 | 15221 | 8.1 |
| susannah cahalan | 1 | 14450 | 11.5 |
| the man in the arena | 547 | 13219 | 3.8 |
| kermit roosevelt | 30 | 13077 | 5.2 |
| karl rove | 6 | 12901 | 7.1 |
| mount rushmore presidents | 28 | 12467 | 4.4 |
| meg whitman | 4 | 11842 | 10.7 |
| man in the arena | 451 | 11401 | 3.8 |
| mt rushmore | 2 | 10724 | 12.7 |
| chris murphy | 5 | 10385 | 12.4 |
| teddy roosevelt | 70 | 9748 | 7 |
| rough riders | 8 | 9015 | 9 |
| archibald roosevelt | 3 | 8272 | 8 |
| matthew continetti | 6 | 6771 | 10.9 |

### Top pages
| Page | Clicks | Prior | Impr. | Pos. |
|---|---|---|---|---|
| / | 4322 | 4649 | 44023 | 4.7 |
| /tickets?utm_source=gbp&utm_medium=organic | 3720 | 3658 | 29106 | 3.8 |
| /tr/speeches/man-in-the-arena | 3503 | 1714 | 68577 | 4.1 |
| /tickets | 1412 | 1325 | 34906 | 3.8 |
| /tr/family/fdr-connection | 1178 | 1852 | 76237 | 3.4 |
| /tr/presidency/square-deal | 1121 | 1333 | 83560 | 3.9 |
| /tr/presidency/trust-busting | 831 | 1015 | 55309 | 3.7 |
| /tr/quotes | 825 | 477 | 19743 | 3.6 |
| /tr/presidency/ten-facts | 613 | 488 | 12765 | 4.4 |
| /visit | 604 | 668 | 36657 | 3.8 |
| /bullet-speech | 516 | 592 | 34500 | 3.8 |
| /tr/tr-mount-rushmore | 501 | 465 | 206424 | 6.7 |
| /tr/tr-importance | 491 | 390 | 37991 | 5.2 |
| /tr/family/family-tree | 404 | 410 | 158813 | 4 |
| /tr/people/jacob-riis | 367 | 524 | 46615 | 6.2 |
| /tr/presidency/food-and-drug | 364 | 459 | 33435 | 5 |
| /tr/presidency/panama-canal | 338 | 410 | 52772 | 5.1 |
| /tr/complex-legacy/imperialism | 264 | 299 | 26980 | 6 |
| /visit/hours | 255 | 273 | 20106 | 2.8 |
| /tr/presidency/roosevelt-corollary | 246 | 316 | 98942 | 4.3 |
| /tr/rise-to-power/san-juan-hill | 244 | 305 | 25283 | 4.6 |
| /tr/presidency/conservation/national-parks | 242 | 199 | 14114 | 5.6 |
| /tr/presidency-timeline | 221 | 304 | 40715 | 5 |
| /tr/timeline | 217 | 192 | 46242 | 7.2 |
| /tr/quotes/misquotes | 211 | 192 | 16842 | 4.4 |

## Opportunities (ranked)
_Upside is sized against a realistic next step (a few places up, not #1), minus the clicks the page already gets, using a rough industry click-through curve; overlapping searches for one page aren't added twice. Use it to rank opportunities, never as a forecast, and say how the gain would happen: a new ranking, a higher position, or more clicks at the same position._

### Striking distance: ranking 4-20 with demand; strengthen the page for the exact search
| Search | Page | Pos. | Impr. | How | Upside |
|---|---|---|---|---|---|
| roosevelt river | /tr/post-presidency/river-of-doubt | 7.8 | 55033 | move up from #8 to about #5 | 3302 |
| square deal | /tr/presidency/square-deal | 4.2 | 28124 | move up from #4 to about #3 | 2984 |
| bully pulpit | /tr/presidency/bully-pulpit | 4.5 | 25899 | move up from #4 to about #3 | 2823 |
| mount rushmore presidents | /tr/tr-mount-rushmore | 4.3 | 12440 | move up from #4 to about #3 | 1341 |
| quentin roosevelt | /tr/people/quentin | 9.8 | 21401 | move up from #10 to about #5 | 1282 |
| mount rushmore | /tr/tr-mount-rushmore | 11.1 | 28169 | move up from #11 to about #8 | 839 |
| jacob riis | /tr/people/jacob-riis | 8.1 | 15199 | move up from #8 to about #5 | 815 |
| who is on mount rushmore | /tr/tr-mount-rushmore | 5.2 | 6759 | move up from #5 to about #3 | 733 |
| alice roosevelt | /tr/people/alice-longworth | 6.1 | 6404 | move up from #6 to about #3 | 695 |
| roosevelt reservation | /tr/presidency/executive-actions/action?id=proc-758 | 5.5 | 5227 | move up from #6 to about #3 | 571 |
| bamie roosevelt | /tr/people/bamie | 5.6 | 4924 | move up from #6 to about #3 | 540 |
| archibald roosevelt | /tr/people/archibald | 8 | 8272 | move up from #8 to about #5 | 493 |
| rough riders | /tr/rise-to-power/rough-riders/who-were-they | 9.1 | 8307 | move up from #9 to about #5 | 490 |
| mount rushmore faces | /tr/tr-mount-rushmore | 6.2 | 4385 | move up from #6 to about #3 | 473 |
| mt rushmore presidents | /tr/tr-mount-rushmore | 4.4 | 4190 | move up from #4 to about #3 | 448 |

### Ranking well but skipped: rewrite title/meta description
| Page | Pos. | CTR | Typical | Upside |
|---|---|---|---|---|
| /tr/presidency/brownsville | 2.1 | 0.0% | 16.0% | 54814 |
| /tr/family/family-tree | 4 | 0.2% | 8.0% | 12308 |
| /tr/presidency/roosevelt-corollary | 4.3 | 0.2% | 8.0% | 7668 |
| /tr/family/fdr-connection | 3.4 | 1.6% | 11.0% | 7204 |
| /tr/tr-mount-rushmore | 6.7 | 0.2% | 3.5% | 6729 |
| /tr/presidency/square-deal | 3.9 | 1.3% | 8.0% | 5565 |
| /tr/presidency/bully-pulpit | 4.3 | 0.3% | 8.0% | 3971 |
| /tr/presidency/trust-busting | 3.7 | 1.5% | 8.0% | 3595 |
| /tr/family | 6.9 | 0.0% | 3.5% | 2853 |
| /tr/presidency/panama-canal | 5.1 | 0.6% | 6.0% | 2829 |
| /visit | 3.8 | 1.7% | 8.0% | 2328 |
| /bullet-speech | 3.8 | 1.5% | 8.0% | 2242 |
| /tr/presidency-timeline | 5 | 0.5% | 6.0% | 2223 |
| /tr/post-presidency/river-of-doubt | 7.7 | 0.2% | 3.0% | 2022 |
| /project | 3 | 0.2% | 11.0% | 1981 |

### Search words missing from the ranking page's title
| Search | Page | Current title | Missing | Impr. |
|---|---|---|---|---|
| mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 10721 |
| roosevelt reservation | /tr/presidency/executive-actions/action?id=proc-758 | Executive Action / Theodore Roosevelt Presidential Library | reservation | 5227 |
| john schrank | /tr/post-presidency/assassination-attempt | The Assassination Attempt: Milwaukee, October 14, 1912 / Theodore Roosevelt Presidential Library | john, schrank | 2958 |
| teddy roosevelt | /tr/tr-importance | What Was Theodore Roosevelt Known For? / Theodore Roosevelt Presidential Library | teddy | 2765 |
| who is on mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 2335 |
| us imperialism | /tr/complex-legacy/imperialism | Theodore Roosevelt & American Imperialism: Power, Destiny, and Dominion / Theodore Roosevelt Presidential Library | us | 1595 |
| when was mount rushmore built | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | was, built | 1589 |
| how did teddy roosevelt die | /tr/post-presidency/death | Death at Sagamore Hill: January 6, 1919 / Theodore Roosevelt Presidential Library | did, teddy, die | 1433 |
| whos on mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | whos, mt | 1240 |
| 1912 election | /tr/post-presidency/bull-moose | The Bull Moose Campaign of 1912: The Third-Party Insurgency / Theodore Roosevelt Presidential Library | election | 1211 |
| who said comparison is the thief of joy | /tr/quotes/misquotes | Common Misquotes: What Theodore Roosevelt Actually Said (and Didn't Say) / Theodore Roosevelt Presidential Library | comparison, thief, joy | 1169 |
| how did theodore roosevelt die | /tr/post-presidency/death | Death at Sagamore Hill: January 6, 1919 / Theodore Roosevelt Presidential Library | did, die | 1040 |
| trust buster | /tr/presidency/trust-busting | What Was Trust-Busting? Roosevelt Takes On the Monopolies / Theodore Roosevelt Presidential Library | buster | 777 |
| teddy roosevelt shot | /bullet-speech | The Bullet Speech: Roosevelt's Assassination Attempt / Theodore Roosevelt Presidential Library | teddy, shot | 718 |
| in the room book | /calendar/daily-activity/room-sixty-years-front-lines-history | In the Room: Sixty Years on the Front Lines of History / Theodore Roosevelt Presidential Library | book | 701 |

### Losing clicks vs prior 28 days (check seasonality first)
| Type | Search/page | Clicks | Prior | Change |
|---|---|---|---|---|
| page | /tr/family/fdr-connection | 1178 | 1852 | -36.4% |
| page | /tr/fake-quotes | 137 | 340 | -59.7% |
| page | /tr/presidency/bully-pulpit | 171 | 299 | -42.8% |
| page | /visit/exhibits/kennerly | 72 | 190 | -62.1% |
| page | /tr/presidency/executive-power | 136 | 238 | -42.9% |
| page | /tr/people/alice-longworth | 49 | 131 | -62.6% |
| page | /podcast/good-citizen/karl-rove-historic-redemption-hard-work-politics-and-essential-nature | 17 | 74 | -77.0% |
| page | /calendar/daily-activity/room-sixty-years-front-lines-history | 24 | 80 | -70.0% |
| page | /tr/presidency/elections | 91 | 146 | -37.7% |
| query | jacob riis | 97 | 151 | -35.8% |
| page | /tr/presidency/booker-t-washington | 43 | 97 | -55.7% |
| query | alice roosevelt | 10 | 58 | -82.8% |
| query | david hume kennerly | 10 | 55 | -81.8% |
| page | /?utm_source=gbp&utm_medium=organic | 0 | 45 | -100.0% |
| query | karl rove | 6 | 50 | -88.0% |

### Our pages competing for the same search
| Search | Impr. | Pages |
|---|---|---|
| quentin roosevelt | 28401 | /tr/people/quentin (pos 9.8), /tr/post-presidency/quentin (pos 10.8) |
| kermit roosevelt | 17083 | /podcast/good-citizen/kermit-roosevelt-iii (pos 6.7), /about/trustees/kermit-roosevelt (pos 2.3), /tr/people/kermit (pos 9.9) |
| bamie roosevelt | 11231 | /tr/early-life/siblings (pos 6.9), /tr/people/bamie (pos 5.6), /tr/people/bamie/political-adviser (pos 4.5), /quiz/mothers-day (pos 6.6) |
| teddy roosevelt | 10247 | /tr/tr-importance (pos 7.4), /tr/early-life (pos 4.9), /tr/family/fdr-connection (pos 3.0), /tr/pre-presidency-political-accomplishments (pos 9.9) |
| bull moose party | 4886 | /tr/post-presidency/bull-moose/platform (pos 3.2), /tr/post-presidency/bull-moose (pos 3.1) |
| man in the arena quote | 3597 | /tr/speeches/man-in-the-arena (pos 6.4), /tr/myths/misquotes (pos 8.6) |
| theodore roosevelt v | 2689 | /about/trustees/theodore-roosevelt-v (pos 3.9), /podcast/good-citizen/welcome-to-good-citizen-with-ted-roosevelt-v (pos 10.8) |
| theodore roosevelt presidential library photos | 2667 | /project/design (pos 3.5), / (pos 3.8), /visit (pos 4.5), /visit/exhibits/main (pos 5.7) |
| roosevelt library | 2412 | /tickets (pos 5.9), / (pos 3.8), /visit (pos 3.8), /tickets?utm_source=gbp&utm_medium=organic (pos 1.3) |
| teddy roosevelt museum | 2220 | / (pos 1.4), /tickets (pos 1.9), /visit (pos 2.2), /tickets?utm_source=gbp&utm_medium=organic (pos 1.1) |
| roosevelt library north dakota | 2066 | / (pos 2.7), /visit (pos 2.9), /tickets (pos 2.1), /visit/directions (pos 5.0) |
| trpl | 1523 | / (pos 1.9), /tickets?utm_source=gbp&utm_medium=organic (pos 6.0), /tickets (pos 2.0), /visit (pos 1.6) |
| teddy roosevelt shot | 1313 | /bullet-speech (pos 2.6), /tr/tr-shot (pos 3.7) |
| presidential library medora | 1196 | /tickets?utm_source=gbp&utm_medium=organic (pos 2.2), / (pos 1.4), /tickets (pos 1.8), /visit (pos 1.8) |
| when did teddy roosevelt die | 1053 | /tr/timeline (pos 5.5), /tr/post-presidency/death (pos 5.1) |

## Tracked keywords (dataforseo+gsc)
| Keyword | Group | Volume | GSC pos. | Google rank | AI Overview | Cites us | Above us |
|---|---|---|---|---|---|---|---|
| theodore roosevelt presidential library | Visit | 90500 | 1.4 | – | False | False | google.com, google.com, google.com |
| things to do in medora nd | Visit | 1600 | 5.5 | – | True | False | google.com, google.com, google.com |
| medora north dakota attractions | Visit | 1600 | – | – | False | False | google.com, google.com, google.com |
| things to do near theodore roosevelt national park | Visit | 50 | 1.5 | – | True | False | google.com, google.com, google.com |
| museums in north dakota | Visit | 320 | – | – | True | False | google.com, google.com, google.com |
| north dakota road trip | Visit | 140 | 6.2 | – | True | False | google.com, google.com, google.com |
| medora nd hotels | Visit | 8100 | 5 | – | False | False | google.com, google.com, google.com |
| badlands north dakota | Visit | 5400 | 42.5 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt | History | 450000 | 6.2 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt north dakota | History | 320 | 7 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt badlands | History | 110 | 1.5 | – | True | False | google.com, google.com, google.com |
| elkhorn ranch | History | 2900 | 9.1 | – | True | False | google.com, google.com, google.com |
| maltese cross cabin | History | 720 | 10.8 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt conservation | History | 590 | 6.3 | – | False | False | google.com, google.com, google.com |
| presidential libraries | Presidential libraries | 14800 | 4 | – | False | False | google.com, google.com, google.com |
| newest presidential library | Presidential libraries | 210 | 3.3 | – | True | False | google.com, google.com, google.com |
| presidential library road trip | Presidential libraries | – | – | – | True | False | google.com, google.com, google.com |
| theodore roosevelt quotes | Learning | 6600 | 3 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt man in the arena | Learning | 2400 | 3.6 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt podcast | Learning | 10 | – | – | True | False | google.com, google.com, google.com |
| teddy roosevelt national park | Auto: Visit | 74000 | 10.5 | – | True | False | google.com, google.com, google.com |
| enchanted highway | Auto: Visit | 9900 | 7.3 | – | False | False | google.com, google.com, google.com |
| mount rushmore presidents | Auto: Visit | 27100 | 4.4 | – | True | False | google.com, google.com, google.com |
| teddy roosevelt | Auto: History | 450000 | 7.9 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt died | Auto: History | 5400 | 2.9 | – | True | False | google.com, google.com, google.com |
| brownsville affair | Auto: History | 720 | 2 | – | True | False | google.com, google.com, google.com |
| roosevelt corollary | Auto: History | 33100 | 3.7 | – | True | False | google.com, google.com, google.com |
| jacob riis | Auto: History | 33100 | 8 | – | True | False | google.com, google.com, google.com |
| alice roosevelt longworth | Auto: Family | 27100 | 7.9 | – | True | False | google.com, google.com, google.com |
| bull moose party | Auto: History | 9900 | 2.8 | – | True | False | google.com, google.com, google.com |
| alice roosevelt | Auto: Family | 27100 | 6.6 | – | False | False | google.com, google.com, google.com |
| man in the arena | Auto: Learning | 18100 | 4 | – | True | False | google.com, google.com, google.com |
| kermit roosevelt | Auto: Family | 12100 | 5 | – | True | False | google.com, google.com, google.com |
| who is on mount rushmore | Auto: Learning | 18100 | 5.3 | – | True | False | google.com, google.com, google.com |
| quentin roosevelt | Auto: Family | 9900 | 9.9 | – | True | False | google.com, google.com, google.com |
| alice hathaway lee roosevelt | Auto: History | 9900 | 3.2 | – | True | False | google.com, google.com, google.com |
| american imperialism | Auto: Learning | 12100 | 6.8 | – | True | False | google.com, google.com, google.com |
| archibald roosevelt | Auto: History | 5400 | 7.9 | – | False | False | google.com, google.com, google.com |
| booker t washington | Auto: History | 110000 | 11.7 | – | True | False | google.com, google.com, google.com |
| bully pulpit meaning | Auto: Learning | 4400 | 4.6 | – | True | False | google.com, google.com, google.com |
| mt rushmore presidents | Auto: History | 8100 | 4.5 | – | True | False | google.com, google.com, google.com |
| roosevelt river | Auto: History | 1600 | 7.9 | – | True | False | google.com, google.com, google.com |
| henry cabot lodge | Auto: History | 8100 | 8.6 | – | False | False | google.com, google.com, google.com |
| rough riders | Auto: History | 33100 | 9 | – | False | False | google.com, google.com, google.com |
| edith roosevelt | Auto: History | 9900 | 9.7 | – | True | False | google.com, google.com, google.com |

## AI assistant visibility
| Engine | Model | Mentions us | Cites trlibrary.com |
|---|---|---|---|
| ChatGPT | gpt-5-mini | – | – |
| Gemini | gemini-3.8-flash | 21.7% | 17.4% |
| Perplexity | fast | – | – |

### Question by question
Some answers failed this week: openai: OpenAI 404: { "error": { "message": "The model `gpt-5-mini` has been deprecated, learn more here: https://platform.openai.com/docs/deprecati; perplexity: Perplexity 401: {"error":{"message":"You exceeded your current quota, add credits at https://console.perplexity.ai/project/billing.","type":

**I'm visiting Theodore Roosevelt National Park. What else should I see nearby?** (Trip planning)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Elkhorn Ranch, North Dakota Cowboy Hall of Fame, Medora Musical, Pitchfork Steak Fondue, Maah Daah Hey Trail. Sources: none

**What are the best things to do in Medora, North Dakota?** (Trip planning)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Medora Musical, Pitchfork Steak Fondue, Maltese Cross Cabin, Maah Daah Hey Trail, North Dakota Cowboy Hall of Fame. Sources: none

**Plan a 3-day road trip through western North Dakota. What are the must-see stops?** (Trip planning)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Painted Canyon, North Dakota Cowboy Hall of Fame, Medora Musical, Pitchfork Steak Fondue. Sources: none

**We're driving from Mount Rushmore to Theodore Roosevelt National Park. What's worth stopping for?** (Trip planning)
- Gemini: NOT mentioned. Also named: Mount Rushmore, Theodore Roosevelt National Park, Chateau de Mores, Pitchfork Steak Fondue, Medora Musical. Sources: none

**What are the best stops along I-94 in North Dakota?** (Trip planning)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Painted Canyon, Chateau de Mores, North Dakota Cowboy Hall of Fame, Medora Musical. Sources: none

**Fun things to do with kids in the North Dakota Badlands?** (Trip planning)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Painted Canyon, Medora Musical, Pitchfork Steak Fondue, Chateau de Mores, North Dakota Cowboy Hall of Fame. Sources: none

**What can we do indoors in Medora if the weather is bad?** (Trip planning)
- Gemini: NOT mentioned. Also named: North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park, Maltese Cross Cabin, Medora Musical. Sources: medora.com, medorand.org, wanderlog.com, discovermedora.com, expedia.com, youtube.com

**What are the best museums in North Dakota?** (Museums)
- Gemini: NOT mentioned. Also named: North Dakota Cowboy Hall of Fame, Theodore Roosevelt National Park, Chateau de Mores. Sources: none

**What is the newest presidential library in the United States?** (Museums)
- Gemini: mentioned, #1 among attractions. Also named: Theodore Roosevelt National Park. Described as: "Newest Presidential Library Overall: **Theodore Roosevelt Presidential Library** … It is operated privately by the Theodore Roosevelt Presidential Library Foundation rather than the federal government (as Roosevelt’s presidency predates the modern presidential library system)." Sources: youtube.com, wikipedia.org, ltamerica.org, cbsnews.com, obama.org

**Which presidential libraries are worth visiting?** (Museums)
- Gemini: NOT mentioned. Sources: none

**Where can I learn about Theodore Roosevelt's life in North Dakota?** (History)
- Gemini: mentioned, #4 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Elkhorn Ranch. Described as: "Theodore Roosevelt Presidential Library (Medora, ND)" Sources: medora.com, trlibrary.com, nd.gov, bigsea.co, theodorerooseveltcenter.org, visitdickinson.com

**What historic sites are connected to Theodore Roosevelt?** (History)
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Elkhorn Ranch, Mount Rushmore. Sources: none

**Is the Theodore Roosevelt Presidential Library worth visiting?** (Brand)
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Medora Musical. Described as: "The **Theodore Roosevelt Presidential Library (TRPL)** in Medora, North Dakota, is worth visiting, especially if you have an interest in American history, conservation, or distinctive architecture." Sources: nd.gov, jedunn.com, medora.com, trlibrary.com, discovermedora.com, ndtourism.com

**How much time do I need at the Theodore Roosevelt Presidential Library?** (Brand)
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park. Described as: "Plan to spend **at least 3.5 to 5 hours (roughly half a day)** at the Theodore Roosevelt Presidential Library." Sources: trlibrary.com, gratefulamericanfoundation.org

**How much are tickets to the Theodore Roosevelt Presidential Library and when is it open?** (Brand)
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Described as: "General admission ticket prices and hours of operation for the **Theodore Roosevelt Presidential Library** in Medora, North Dakota, are as follows:" Sources: trlibrary.com, youtube.com, medora.com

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
medora.com (4), youtube.com (4), trlibrary.com (4), discovermedora.com (2), wikipedia.org (2), nd.gov (2), visitdickinson.com (2), ndtourism.com (2), medorand.org (1), wanderlog.com (1), expedia.com (1), ltamerica.org (1), cbsnews.com (1), obama.org (1), bigsea.co (1)

### Searches the assistants ran before answering
Searches the assistants ran before answering. 'Google' is trlibrary.com's Search Console position for the same search (last 28 days); none means the site doesn't show for it, or too rarely to report. A search we don't rank for is a page to strengthen or write. 11 different searches: we rank top 10 for 0, lower for 0, not at all for 11.

| Search the assistant ran | Engines | In answers missing us | trlibrary.com in Google |
|---|---|---|---|
| Medora ND indoor activities | Gemini | 1 | – |
| indoor things to do in Medora ND bad weather museums | Gemini | 1 | – |
| Barack Obama Presidential Center opening date | Gemini | 0 | – |
| Theodore Roosevelt Center Dickinson State University | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library Medora opening date | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library open date Medora | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library opening date Medora | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library opening date hours admission | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library tickets price hours | Gemini | 0 | – |
| Theodore Roosevelt Presidential Library visit duration hours | Gemini | 0 | – |
| newest presidential library in the United States | Gemini | 0 | – |

### Pages AI cites when it leaves the Library out
Pages cited in answers that left the Library out. 'Mentions the Library' comes from reading the page once (blank = not read or couldn't be read). A list that names other attractions but not the Library is the cheapest fix: ask to be added. 18 answers left the Library out. Citations by type: other 3, partner 1, review or booking 1, social 1.

| Page | Type | Answers | Mentions the Library | Attractions it helped name |
|---|---|---|---|---|
| https://medora.com | partner | 1 | yes | North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park, Maltese Cross Cabin |
| https://medorand.org | other | 1 | yes | North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park, Maltese Cross Cabin |
| https://wanderlog.com | other | 1 | NO | North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park, Maltese Cross Cabin |
| https://discovermedora.com | other | 1 | NO | North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park, Maltese Cross Cabin |
| https://expedia.com | review or booking | 1 | – | North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park, Maltese Cross Cabin |
| https://youtube.com | social | 1 | – | North Dakota Cowboy Hall of Fame, Chateau de Mores, Theodore Roosevelt National Park, Maltese Cross Cabin |

**Ask to be added** (cited by AI, lists other things, doesn't mention the Library):
- https://wanderlog.com (other; cited in 1 answers)
- https://discovermedora.com (other; cited in 1 answers)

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
Crawled 1168 of 1209 sitemap URLs. Health 96/100, AI readiness 69/100. llms.txt on trlibrary.com: yes. AI crawlers blocked in robots.txt: none. 841 pages have page-specific structured data (sitewide on every page: BreadcrumbList, EntryPoint, GeoCoordinates, ImageObject, ListItem, OpeningHoursSpecification, PostalAddress, SearchAction, WebSite).

| Severity | Issue | Pages | Examples |
|---|---|---|---|
| medium | Same title as another page | 69 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| medium | Sitemap lists a /node/ URL instead of a readable path | 35 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| medium | No H1 heading | 29 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /about/reports/2024-annual-report, /privacy |
| medium | Missing Open Graph tags | 27 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /quiz/the-boardwalk, /video/view/-QfzHHXPYqM |
| medium | No meta description | 26 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /quiz/the-boardwalk, /video/view/-QfzHHXPYqM |
| medium | Sitemap lists a URL that redirects | 5 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /event/24 |
| low | Title over 60 characters, not counting the site-name suffix | 268 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| low | Under 150 words of body text | 227 | /birthdaycard, /project/how-the-library-works, /node/240, /node/241, /node/244 |
| low | Heading levels skip (e.g. H2 straight to H4) | 161 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /node/589 |
| low | Title under 15 characters, not counting the site-name suffix | 145 | /birthdaycard, /quiz/the-boardwalk, /visit/survey, /video/view/Y3jQTzNVVFY, /video/view/YJ_qzszUZUA |
| low | More than 4 clicks from the homepage | 142 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| low | Same meta description as another page | 133 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /event/24 |
| low | Meta description under 70 characters | 18 | /video/view/Y3jQTzNVVFY, /video/view/YJ_qzszUZUA, /video/view/Lk8bs9ilpLI, /video/view/0NiRkijqLGw, /video/view/NoLhSWhiCpA |
| low | More than one H1 | 11 | /support/matching-gifts, /about/mission, /about/foundation, /impact, /project |

## Recently changed pages (held back from recommendations for 28 days)
Before = the 28 days before the change; after = the days since, up to the latest settled Search Console day. Compare per-day numbers; a week or two after a change is still early.

_None._

## Drafted recommendations (Gemini (gemini-3.8-flash), 2026-12-28T13:01:22+00:00)
**AI visibility:** Gemini answers direct queries about the Library well, but leaves it off nearly every Medora itinerary, Badlands road trip, and North Dakota museum list.
- Publish an itinerary guide showing how to pair a 3 1/2 hour Library visit with Theodore Roosevelt National Park and Medora sights. (medium effort; trlibrary.com visit section): AI engines rely on third-party guides like medora.com that currently bypass the Library on standard travel recommendations.
- Ensure regional partner websites list the Library under indoor activities and cultural attractions. (low effort; medora.com and ndtourism.com listings): Gemini pulled heavily from medora.com and discovermedora.com for bad-weather activities, omitting the Library entirely.
- Add an I-94 travel stop guide highlighting drive times, parking, and half-day stops in Medora. (medium effort; trlibrary.com location or travel guide page): Cross-country travelers asking about I-94 and Mount Rushmore routes currently get directed only to Painted Canyon and older historic homes.

**/tr/presidency/brownsville**: With over 350,000 impressions and only five clicks for 'brownsville affair', the page needs an engaging meta description with a clear reason to click, paired with an upfront 'Key Facts' summary to capture featured snippets and answer AI overviews directly.
- Title: Brownsville Affair: Roosevelt and the 25th Infantry
- Meta: Explore the 1906 Brownsville Affair: why Roosevelt dismissed 167 Black soldiers without trial, the fierce fallout, and the 66-year road to justice.
- Verify: Verify that Dorsie Willis was the only surviving member of the discharged soldiers alive during the 1972 reversal and received $25,000 in 1973.; Verify that Special Orders No. 266 was signed on November 9, 1906.; Verify that the term 'Brownsville raid' was historically applied to the August 13–14, 1906 event as described in the draft copy.

**/tr/family/family-tree**: With over 146,000 impressions for 'roosevelt family' and high-intent queries about how TR, FDR, and Eleanor connect, this page suffers from very low click-through rates because the title and introduction lead with seventeenth-century Dutch ancestry instead of the famous White House ties searchers are seeking.
- Title: Roosevelt Family Tree: Theodore, FDR & Eleanor
- Meta: See how Theodore Roosevelt, FDR, and Eleanor connect across the Oyster Bay and Hyde Park lines. Trace the family tree from Dutch roots to the White House.
- Verify: Verify details regarding current living descendants of Theodore Roosevelt's surviving children (Alice, Ted Jr., Kermit, Ethel, and Archie) before publishing copy about descendants today.; Verify whether Quentin Roosevelt had any surviving offspring (page text notes he was killed in aerial combat in 1918, but does not state marital status).

**/tr/presidency/roosevelt-corollary**: This page earns heavy search volume for definition and summary queries, but it lacks a clear, concise definition block at the very top and could better capture searchers by addressing the exact distinction between the Monroe Doctrine and the Corollary right away.
- Title: Roosevelt Corollary to Monroe Doctrine: Definition & History
- Meta: What was the Roosevelt Corollary? Learn how Theodore Roosevelt expanded the Monroe Doctrine in 1904 to police debt crises across the Western Hemisphere.
- Verify: Verify whether any specific quoted phrases in new drafts match the exact historical wording of Roosevelt's December 1904 Annual Message to Congress.

**/tr/family/fdr-connection**: Clarify the exact relationship between Eleanor Roosevelt and Franklin D. Roosevelt in a prominent summary callout to capture high-volume cousin queries, while cleaning up cluttered structured data.
- Title: How Theodore, Franklin, and Eleanor Roosevelt Were Related
- Meta: Theodore and Franklin Roosevelt were fifth cousins, linked when FDR married TR's niece Eleanor. Explore the family tree that produced two presidents.
- Verify: Confirm that Nicholas Roosevelt is the shared ancestor six generations back for both branches as described in the existing text before highlighting in a summary box.; Confirm the precise genealogical description of Franklin and Eleanor Roosevelt as fifth cousins once removed.

**/tr/tr-mount-rushmore**: This page already ranks on page 1 for high-volume searches like 'mount rushmore presidents' and 'who is on mount rushmore', but buries the direct list of the four figures in paragraph seven and completely misses the chance to guide road-tripping Black Hills visitors north to Medora.
- Title: Mount Rushmore Presidents: Who Is on the Mountain & Why
- Meta: Discover the four presidents on Mount Rushmore—Washington, Jefferson, Lincoln, and Roosevelt—and learn why Gutzon Borglum chose TR for the peak.
- Verify: Verify the visual left-to-right order on the cliff face (George Washington, Thomas Jefferson, Theodore Roosevelt, Abraham Lincoln) before publishing the quick-reference snippet.; Verify whether the Entablature inscription text room (Hall of Records) details align with current National Park Service historical documentation.

**/tr/presidency/square-deal**: This page already ranks on page one for major search terms, but it can secure top featured snippets and AI summary citations by adding a concise definition callout and a direct breakdown of specific presidential actions under the Three Cs.
- Title: Square Deal: Theodore Roosevelt's Three Cs Explained
- Meta: Discover Theodore Roosevelt's Square Deal. Learn how the three Cs—corporations, consumers, and conservation—reshaped the American economy and presidency.
- Verify: Verify whether the four proposed bulleted actions (1902 coal strike mediation, 1906 Pure Food and Drug / Meat Inspection Acts, 230 million conserved acres, and 40+ antitrust suits) align with the Library's preferred historical summary for student inquiries.

**/tr/presidency/bully-pulpit**: The page gets tens of thousands of impressions for basic definition and AP Government searches but yields very few clicks because it lacks an immediate, clear definition block at the top of the text.
- Title: Bully Pulpit: Definition, Meaning, and Origin
- Meta: Discover the definition of the bully pulpit, why Roosevelt used "bully" to mean excellent, and how he turned the presidency into a megaphone for reform.
- Verify: Verify that framing 'bully pulpit' specifically as an 'informal presidential power' aligns with standard AP Government curricular definitions.

**/tr/presidency/trust-busting**: The page ranks at the top of search for 'trust busting' and 'trust buster' but plunges straight into the 1902 Northern Securities case without a clear introductory definition answering what trust-busting is and why Roosevelt earned the title.
- Title: Trust-Busting: How Theodore Roosevelt Broke Monopolies
- Meta: Discover why Theodore Roosevelt became known as the trust buster, how he challenged corporate giants like Standard Oil, and what trust-busting meant.
- Verify: Verify that linking the antitrust prosecutions directly to the phrase 'Square Deal' aligns with the Library's specific interpretive framing of domestic policy terms.; Confirm that the text's characterization of the Sherman Antitrust Act of 1890 matches the exact legal timeline presented across other site exhibits.

## Visitor experience (/visit pages)
Findability 46/100, mobile speed 66/100, accessibility 96/100, average reading grade 8.3, 0 facts that disagree between pages.

### Can a first-time visitor find what they need?
| Page | Score | Missing or buried | Biggest fix |
|---|---|---|---|
| /visit | 79 | directions, accessibility, food | Add clear parking information alongside the driving directions so arriving visitors know where to leave their vehicles. |
| /visit/accessibility | 44 | hours, visit_length | State the recommended 3 1/2 hour visit length and explicitly clarify stroller policies alongside wheelchairs so families and mobility-device users can plan their visit effectively. |
| /visit/directions | 61 | visit_length, accessibility, food | Tell road trippers right away to plan about 3 1/2 hours at the Library so they can budget their driving and arrival times accurately. |
| /visit/eat | 25 | hours, directions, accessibility | Add reservation policies, price ranges, and dietary accommodations for Salt+Scoria so visitors can plan their meal with confidence. |
| /visit/faq | 75 |  | Answer the most common questions directly on this page so mobile visitors do not have to tap through separate subpages for basic details. |
| /visit/faq/tickets | 44 | hours, visit_length | Add ticket prices and note that timed entry does not limit your stay, so visitors know to plan about 3 1/2 hours. |
| /visit/groups | 25 | hours, price, directions, accessibility, food | Add base ticket prices, daily operating hours, and motorcoach parking details so group leaders can accurately budget and build their travel schedule before submitting a booking form. |
| /visit/hours | 68 | visit_length, accessibility | – |
| /visit/lodging | 25 | hours, price, directions, visit_length, accessibility, food | State early on that exploring the Library takes about 3 1/2 hours so visitors can budget enough time and nights in Medora. |
| /visit/maps | 43 | visit_length, accessibility, food | Add essential visitor orientation text directly above the maps, including the recommended 3 1/2 hour visit length, parking locations, and accessible pathways. |
| /visit/tickets/plan-ahead | 14 | hours, price, directions, visit_length, accessibility, food | Add essential visit logistics right beside the calendar, including daily hours, ticket prices, and recommended visit length. |

### Slowest pages on mobile
| Page | Speed /100 | Load (s) |
|---|---|---|
| /visit/itineraries/roosevelt-triangle | 28 | 46.2 |
| /visit/itineraries/weekend-drives | 36 | 15.1 |
| /visit/roosevelt-in-medora | 38 | 4.4 |
| /visit/itineraries/10-day-denver-salt-lake-city | 39 | 10.4 |
| /visit/maps/campus | 39 | 33 |
| /visit/stargazing | 42 | 3.5 |
| /visit/general-aviation | 43 | 1.5 |
| /visit/itineraries/one-day | 45 | 1.7 |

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
8 broken internal addresses (41 links), 696 links worth adding, 42 pages with no links in, 20 topics with two pages, 43 broken outside links (LinkChecker scan 2026-12-28 04:54 UTC).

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
| /tr/timeline | …r, a Brazilian military officer suggested descending an unknown river: Rio da Dúvida, the [[River of Doubt]]. Together Roosevelt, his Brazilian counterpart expedition leader, Cândido Mariano da Silv… | /tr/post-presidency/river-of-doubt |
| /tr/family/family-tree | [[Quentin Roosevelt]] (1897–1918), Theodore's youngest son. A pilot in World War I, Quentin was killed in aeria… | /tr/people/quentin |
| /tr/family/family-tree | …osevelt and Edith with five of their children (Kermit, Ted, Ethel, Archie and Quentin) at [[Sagamore Hill]], 1907. Alice, already married, is not in the picture. (Library of Congress) | /tr/rise-to-power/sagamore-hill |
| /tr/tr-mount-rushmore | Learn more about Theodore Roosevelt and his concept of [[executive power]] with this Inquiry Design Model (IDM) lesson plan. | /tr/presidency/executive-power |
| /tr/timeline | …after his thirty-nineth birthday, Theodore Roosevelt and Edith welcomed their last child, [[Quentin Roosevelt]]. Born at 7:30 a.m., Quentin arrived “very unexpectedly” as Roosevelt mentions in a letter… | /tr/people/quentin |
| /tr/rise-to-power/vice-presidency | The MacNaughton Cottage at Tahawus, where the [[Roosevelt family]] vacationed in the Adirondacks in the summer of 1901. (Harvard College Library) | /tr/family |
| /tr/timeline | …inted him Lieutenant Colonel of the First US Volunteer Calvary, which became known as the [[Rough Riders]]. The official uniform of the unit was a slouch hat, blue flannel shirt, brown trousers an… | /tr/rise-to-power/san-juan-hill |
| /tr | From the [[Bully Pulpit]] | /tr/presidency/bully-pulpit |
| /tr/tr-importance | …as the 1st U.S. Volunteer Cavalry, the unit became famous under a more colorful name: the [[Rough Riders]]. | /tr/rise-to-power/san-juan-hill |
| /visit/exhibits/main | Look up. In the windows above, the house comes alive: silhouettes of the [[Roosevelt family]], and the very adventures Theodore is reading play out across the glass — the stories fill… | /tr/family |
| /tr/timeline | …velt had declared he would not run again, promoting the presidency of his cabinet member, [[William Howard Taft]] during the 1908 election. When Roosevelt returned home from his African safari in 1910, h… | /tr/people/william-howard-taft |
| /tr/people/quentin | …e anguish had broken something in him that could not be repaired. The man who had led the [[Rough Riders]], a nation, and expeditions across two continents never fully recovered from the loss of h… | /tr/rise-to-power/san-juan-hill |
| /visit/exhibits/main | …eded reviving: he went looking for the wildest thing he could find. What he found was the [[River of Doubt]] — an uncharted Amazon tributary so unknown that no map could tell him where it went or wh… | /tr/post-presidency/river-of-doubt |
| /tr/timeline | …ore and Edith Roosevelt’s first child, Theodore Jr. “Ted,” was born at the family home at [[Sagamore Hill]] in Oyster Bay, New York. As Roosevelt referred to him in a letter to his sister Corinne a… | /tr/rise-to-power/sagamore-hill |
| /tr/christmas | In 1913, on the journey that would take him down the [[River of Doubt]], he reached Corumbá, Brazil, on Christmas Eve. "Christmas Day saw us making our way stead… | /tr/post-presidency/river-of-doubt |
| /tr/teddy-nickname | In fact, before Roosevelt’s unit during the Spanish-American War became known as the [[Rough Riders]], they were “ ⁣ .” (Roosevelt ⁣ did not like the name.) | /tr/rise-to-power/san-juan-hill |
| /tr/presidency | [[Booker T. Washington]], October 1901 | /tr/people/booker-t-washington |
| /tr/people/quentin | …rld seems to have shut down upon me,” he wrote. Flora Whitney, Quentin's fiancée, came to [[Sagamore Hill]] to be with the grieving family. She too was devastated, her future and her happiness exti… | /tr/rise-to-power/sagamore-hill |
| /tr/post-presidency/quentin | [[Quentin Roosevelt]] was Theodore Roosevelt's youngest child and in many ways his favorite. Born on November 1… | /tr/people/quentin |
| /visit/tours | …ute guided tour of the Theodore Roosevelt Presidential Library follows that idea from the [[Roosevelt family]] parlor to the Badlands, the sinking of the USS Maine, and the charge up Kettle Hill. Alon… | /tr/family |
| /tr/timeline | … 1905. Just over a year later, 48-year-old Roosevelt became the first American to win the [[Nobel Peace Prize]], announced on December 10, 1906. Roosevelt was not able to collect the prize himself and … | /tr/presidency/nobel-peace-prize |
| /tr/presidency-timeline | …ssia and Japan, the Russo-Japanese War ended in September 1905. Roosevelt was awarded the [[Nobel Peace Prize]] for his successful negotiations. He was not able to accept the prize in person. Instead, … | /tr/presidency/nobel-peace-prize |
| /tr/presidency/foreign-policy | …ility to intervene in world affairs became mainstream American thinking. The assertion of [[executive power]] in foreign policy—the president's ability to act boldly without waiting for Congressional… | /tr/presidency/executive-power |
| /tr/people/henry-cabot-lodge | …f Roosevelt's military service during the Spanish-American War. When Roosevelt charged up [[San Juan Hill]] as a Rough Rider colonel and returned as a national hero in 1898, Lodge immediately recog… | /tr/rise-to-power/san-juan-hill |
| /tr/people/leonard-wood | Officers of the 1st U.S. Volunteer Cavalry — the [[Rough Riders]] — that Colonel Wood raised and led with Lieutenant Colonel Roosevelt, Tampa, 1898. (Libra… | /tr/rise-to-power/san-juan-hill |
| /tr/homes-and-places/sagamore-hill | … Roosevelt family at Sagamore Hill in 1903: Theodore and Edith with their children Alice, [[Ted Jr]]., Kermit, Ethel, Archie and Quentin. (Harvard College Library) | /tr/people/ted-jr |
| /tr/speeches/first-annual-message | Roosevelt used the [[bully pulpit]] to carry his vision to the public and build support for his agenda. He speaks here to a l… | /tr/presidency/bully-pulpit |
| /tr/family/family-tree | [[Kermit Roosevelt]] (1889–1943), Theodore's second son and perhaps his closest companion in adventure. Kermit… | /tr/people/kermit |
| /tr/homes-and-places/sagamore-hill | Roosevelt purchased the [[Sagamore Hill]] property in 1880, when he and his first wife, ⁣ , were planning a home together. By the t… | /tr/rise-to-power/sagamore-hill |
| /tr/teddy-nickname | How much do you know about [[Theodore Roosevelt's early life]]? | /tr/early-life |
| /tr | Edith and the children, John Muir and [[Booker T. Washington]] — the family, friends, and rivals who shaped his life. | /tr/people/booker-t-washington |
| /tr/early-life/family-travels | …amid at Giza, photographed by Felix Bonfils in the 1870s, the kind of ancient wonders the [[Roosevelt family]] beheld in Egypt. (Museo Egizio, Turin) | /tr/family |
| /tr/quotes/family | The [[Roosevelt family]] gathered at Sagamore Hill in Oyster Bay, New York, in August 1907 (Library of Congress). | /tr/family |
| /tr/timeline | Theodore and [[Edith Roosevelt]]’s first child, Theodore Jr. “Ted,” was born at the family home at Sagamore Hill in Oyster… | /tr/rise-to-power/edith-roosevelt |
| /tr/tr-importance | …to organize a volunteer cavalry regiment. He was second-in-command, serving under Colonel [[Leonard Wood]]. Officially known as the 1st U.S. Volunteer Cavalry, the unit became famous under a more … | /tr/people/leonard-wood |
| /tr | Six — Alice, [[Ted Jr]]., Kermit, Ethel, Archie, Quentin | /tr/people/ted-jr |
| /tr/family/children | The Roosevelt Family of [[Sagamore Hill]] by Hermann Hagedorn (1954) | /tr/rise-to-power/sagamore-hill |
| /visit/exhibits/main | …lry unlike any the Army had seen — and the press quickly gave them a name that stuck: the [[Rough Riders]] . | /tr/rise-to-power/san-juan-hill |

### Pages nothing links to
| Page | Title | Impr. |
|---|---|---|
| /tr/tr-importance | WHY IS THEODORE ROOSEVELT IMPORTANT? | 39777 |
| /tr/pre-presidency-political-accomplishments | WHAT WERE THEODORE ROOSEVELT’S FIVE SIGNIFICANT ACCOMPLISHMENTS PRIOR TO BECOMING PRESIDENT? | 30203 |
| /tr/10-myths-teddy-bear | TOP 10 MYTHS ABOUT THEODORE ROOSEVELT + THE INVENTION OF THE TEDDY BEAR | 15135 |
| /tr/fake-quotes | DID TR REALLY SAY THAT? | 9415 |
| /programs | Programs | 7302 |
| /research/books-by-roosevelt | TR's Published Books | 6740 |
| /join-us | Join Us | 5256 |
| /tr/5-big-adventures | TR’S FIVE BIG POST-PRESIDENTIAL ADVENTURES | 4390 |
| /tr/tr-save-the-bison | DID THEODORE ROOSEVELT SAVE THE BISON? | 3960 |
| /research/archives | Archives | 2207 |
| /visit/medora/history | History of Medora | 2196 |
| /research/family-tree | Theodore Roosevelt Family Tree / Theodore Roosevelt Presidential Library | 2076 |
| /visit/groups | Group Reservations | 1554 |
| /visit/teddy-trail | The Teddy Trail | 813 |
| /visit/exhibits/artificial-intelligence | Artificial Intelligence and Responsible Stewardship | 477 |
| /tr/badlands/timeline | The Badlands Years: 1883–1887 Timeline | 438 |
| /visit/weather | Weather | 383 |
| /events/teddycon | Theodore Roosevelt Convention (#TeddyCon) | 365 |
| /vote | Step Into the Arena | 312 |
| /digital-guide | Free Digital Guide | 290 |
| /research/network | Roosevelt Network / Theodore Roosevelt Presidential Library | 200 |
| /next-250 | To the Next 250 | 162 |
| /alexander-hamilton-speaks | Alexander Hamilton Speaks | 153 |
| /support/heritage-society | The TRPL HERITAGE SOCIETY | 118 |
| /impact |  | 66 |

### Same topic, two pages
| Topic | Pages |
|---|---|
| mount rushmore | /tr/tr-mount-rushmore, /tr/legacy/mount-rushmore |
| rough riders | /tr/rise-to-power/san-juan-hill, /tr/rise-to-power/rough-riders |
| sagamore hill | /tr/rise-to-power/sagamore-hill, /tr/homes-and-places/sagamore-hill |
| common misquotes | /tr/quotes/misquotes, /tr/myths/misquotes |
| booker t washington | /tr/people/booker-t-washington, /tr/presidency/booker-t-washington |
| alice roosevelt longworth | /tr/people/alice-longworth, /tr/people/alice-longworth/complex-legacy |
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
| https://www.theodorerooseveltcenter.org/digital-library/resource-type/diary | 404 | /tr/new-york-politics/double-tragedy, /tr/people/bill-sewall | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/foreign-policy | 404 | /tr/complex-legacy/imperialism, /tr/presidency/panama-canal | False |
| https://abcnews.go.com/US/wireStory/reconstructed-road-opens-grand-views-theodore-roosevelt-national-127851476 | 404 | /press/clips | False |
| https://abcnews.go.com/US/wireStory/theodore-roosevelt-library-opening-visitors-pack-bag-north-126510433 | 404 | /press/clips | False |
| https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Ftedxfargo.us7.list-manage.com%2Ftrack%2Fclick%3Fu%3D42126281e0ac794ca800574d6%26id%3Df7ebdfb4ff%26e%3D1462c24ed9&data=05%7C02%7C%7C35bcbf6698764ab622a208dcb6cfbeee%7Cc3f9fd833dac4d1ea4c3573c4fcf9600%7C0%7C0%7C638586250598216425%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=nXcwCuy9%2FDCyUR0Q0K6LYfUovy2c365RPeUeFVqxr8c%3D&reserved=0 | 404 | /node/30 | False |
| https://nationaltoday.com/us/nd/medora-nd/news/2026/04/01/theodore-roosevelt-presidential-library-nears-completion/ | 404 | /press/clips | False |
| https://speccoll.library.arizona.edu/collections | – | /research/archives | False |
| https://www.am1100theflag.com/show-episodes/74671-the-steve-hallstrom-show-episode-174-trump-is-selling-bibles-but-should-he-be | 404 | /press/clips | False |
| https://www.argusleader.com/story/news/2025/07/09/theodore-roosevelt-presidential-library-expected-to-open-in-july-2026/84505352007/ | 402 | /press/clips | False |
| https://www.fargomoorhead.org/teddy-roosevelt-trail/ | 404 | /visit/teddy-trail | False |
| https://www.kvrr.com/2024/08/14/gov-burgum-marks-a-significant-milestone-for-theodore-roosevelt-presidential-library/ | 404 | /press/clips | False |
| https://www.kvrr.com/2026/06/21/america250-president-trump-to-visit-medora-for-theodore-roosevelt-presidential-library-dedication/ | 404 | /press/clips | False |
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
| https://www.theodorerooseveltcenter.org/encyclopedia/americas/panama | 404 | /tr/presidency/panama-canal | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/capitalism-and-labor/interstate-commerce | 404 | /tr/presidency/railroad-regulation | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/capitalism-and-labor/pure-food-drug-act | 404 | /tr/presidency/food-and-drug | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/culture-and-society/the-strenuous-life | 404 | /tr/presidency/strenuous-life-in-office | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/locations/badlands | 404 | /tr/post-presidency/final-visit-medora | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/locations/medora | 404 | /tr/post-presidency/final-visit-medora | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/people/harvey-wiley | 404 | /tr/presidency/food-and-drug | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/personal-life/family-and-friends/kermit | 404 | /tr/post-presidency/man-in-the-arena | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/politics-and-government/citizenship-in-a-republic | 404 | /tr/post-presidency/man-in-the-arena | False |
| https://www.theodorerooseveltcenter.org/media/Images/Blog/2019/Roosevelt_submarine-1024x854-2.jpg | 404 | /tr/presidency-timeline | False |

## Structured data (schema.org) for search engines and AI tools
780 of 917 content pages carry their own markup (85%); 9 sitewide issues (1 high). llms.txt on trlibrary.com: yes (draft: https://seo.labs.trlibrary.com/data/site-llms.txt).

Most fixes are one change to a Drupal template per content type (ask FiveJars); the JSON-LD examples are built from a real page. Values starting 'TODO:' must be filled from the page's own fields, never guessed.

### Sitewide issues
| Severity | Issue | Fix |
|---|---|---|
| high | Sitewide markup doesn't link to the Library's Wikipedia entry | Add these to sameAs in the sitewide schema. |
| medium | Restaurant and store hours are listed as the museum's hours | Keep only museum hours on the Library entity. Give the restaurant and the store their own entities (Restaurant, Store) with their hours, linked with containsPlace. |
| medium | No admission information in the markup | Add admission offers (and isAccessibleForFree: false) to the Library entity. |
| medium | 35 unaliased /node/ URLs are in the sitemap | Ask FiveJars to leave unaliased /node/ URLs out of the XML sitemap. |
| medium | The Theodore Roosevelt entity has 2 values to fix | Edit the meta tags of the “Who was TR” hub page (Schema.org Person). The values are set once there and FiveJars' code prints them on every /tr page. Check names and dates against the Historical Accuracy Standard before saving. |
| low | 279 pages have dates without a colon in the time zone | In the Drupal schema templates, format dateModified, datePublished, endDate, startDate with the PHP date format “c” (e.g. 2020-10-27T06:00:00-06:00). |
| low | The live llms.txt has drifted from the site: 26 pages to add | Edit the sections at /admin/content/llms-txt/sections: add the new pages under their heading and remove or repoint the links that left the sitemap. The draft has the wording for each new line. |
| low | 256 articles use the site logo as their Article image | Map the Article image to the page's share image (og:image), falling back to the logo only when a page has none. |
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
| TR history section pages | Article / CollectionPage | 56 | 55 | 0 | Add CollectionPage JSON-LD to the /tr section landing template. |
| Calendar events | Event | 32 | 32 | 1 | Add Event JSON-LD to the Event content type template, filled from the event's date, time, price and ticket fields. One template change covers every event. |
| Staff profiles | Person / ProfilePage | 43 | 43 | 0 | Add ProfilePage + Person JSON-LD to the staff member template (name, job title, photo). |
| TR history articles | Article | 168 | 168 | 0 | Add Article JSON-LD to the /tr article template with about = Theodore Roosevelt (the sitewide #theodore-roosevelt entity) and dateModified from the node's changed date. |
| TR history: people | Article | 27 | 27 | 0 | Add Article JSON-LD to the /tr people template, with an 'about' Person; a field for the person's Wikidata link makes it precise. |
| TR history: speeches | Article | 6 | 6 | 0 | Add Article JSON-LD with an 'about' CreativeWork (the speech, author: Theodore Roosevelt). |
| Video pages | VideoObject | 418 | 418 | 0 | Add VideoObject JSON-LD to the video view template from the stored YouTube data (title, description, thumbnail, publish date, duration). |

## Ticket checkout (GA4, rates only)
Checkout completion – (prior –); store visitors who buy 12% (prior 12%); ticket page to store 29%. Steps the store doesn't report: view_item, add_to_cart, begin_checkout, add_payment_info.

Store frustration signals (last 3 days, Clarity): dead clicks 5.0% of sessions, rage clicks 0.1%, quick backs 7.0%, scroll depth 37.6%.

| Store page | Dead % | Rage % | Quick back % | Scroll % |
|---|---|---|---|---|
| visit/national-park | 0 | 0 | 0 | 13 |
| search | 0 | 0 | 0 | 100 |
| tickets | 0 | 0 | 0 | 6 |
| private-events/inquiry | 0 | 0 | 0 | 32 |
| visit/itineraries/presidential-libraries | 0 | 0 | 0 | 7 |
| visit/itineraries/north-on-29 | 0 | 0 | 0 | 8 |
| orders/tickets | 0 | 0 | 0 | 91.5 |
| visit/itineraries/roosevelt-triangle | 0 | 0 | 0 | 29 |
| membership/profile | 0 | 0 | 50 | 99.5 |
| project/living-building-challenge | 0 | 0 | 0 | 89 |
| visit/itineraries/3-days-medora | 0 | 0 | 0 | 10 |
| / | 0 | 0 | 0 | 68 |
| membership/join | 0 | 0 | 0 | 100 |
| checkout/process | 33.4 | 0 | 0 | 99.6 |
| calendar/special-event/america-beautiful-film-screening | 0 | 0 | 0 | 21 |
| video/view/qrwdZmqFO5A | 0 | 0 | 100 | 54 |
| tr/rise-to-power/spanish-american-war | 0 | 0 | 0 | 75.7 |
| visit/directions | 12.5 | 0 | 12.5 | 21.1 |
| visit | 0 | 0 | 0 | 8 |
| calendar/special-event/butchery-workshop | 0 | 0 | 14.3 | 52.9 |
| orders/calendar | 0 | 0 | 100 | 100 |
| visit/itineraries/chicago-badlands | 0 | 0 | 0 | 3 |
| tr/badlands/where-to-see | 0 | 0 | 0 | 20 |
| tr/fake-quotes | 0 | 0 | 0 | 64.5 |
| calendar/special-event/cowboy-christmas-eats-streets-and-ornament-decorating | 0 | 0 | 0 | 58 |
| checkout/confirm | 0 | 0 | 0 | 100 |
| visit/biking | 0 | 0 | 0 | 2 |
| membership/detail | 6.7 | 0 | 0 | 99.9 |
| visit/exhibits | 0 | 0 | 7.7 | 64.9 |
| tr/people/leonard-wood | 0 | 0 | 50 | 42.8 |
| tr/tr-mount-rushmore | 0 | 0 | 0 | 27 |
| tr/people/edith-roosevelt/white-house-renovation | 100 | 0 | 0 | 93 |
| tr/presidency/roosevelt-corollary | 0 | 0 | 0 | 93 |
| next-250 | 0 | 0 | 0 | 47.7 |
| tr/family/children | 0 | 0 | 0 | 64 |
| events/detail | 0 | 0 | 0 | 100 |
| tr/homes-and-places/pine-knot | 100 | 0 | 0 | 96 |
| calendar/daily-activity/free-final-hour | 0 | 0 | 0 | 25 |
| visit/itineraries/13-day-denver-wyoming | 0 | 0 | 0 | 4 |
| video/view/sUIbk8egtC0 | 0 | 0 | 0 | 16 |
| about/press/press-releases/theodore-roosevelt-presidential-library-opening-celebrations-july-4-2026 | 0 | 0 | 0 | 45 |
| visit/scenic-drives | 0 | 0 | 0 | 8 |
| visit/one-medora | 0 | 0 | 0 | 52.5 |
| visit/medora | 0 | 0 | 0 | 100 |
| calendar | 0 | 0 | 0 | 23 |
| visit/tickets/plan-ahead | 0 | 0 | 0 | 82 |
| visit/maps | 0 | 0 | 0 | 77.5 |
| visit/faq/tickets | 0 | 0 | 0 | 90 |
| about/community-giving | 0 | 0 | 0 | 91 |
| video/view/1nogFWdneOw | 100 | 0 | 0 | 100 |
| quiz/presidency | 0 | 0 | 0 | 100 |
| video/view/lPnE-bKve_U | 0 | 0 | 0 | 26 |
| tr/presidency | 25 | 0 | 25 | 52.2 |
| visit/planner | 0 | 0 | 0 | 99 |
| auth/members | 50 | 0 | 25 | 95.4 |
| tr/complex-legacy/equestrian-statue | 0 | 0 | 0 | 23 |
| visit/maps/print | 33.3 | 0 | 0 | 97.3 |
| tr/rise-to-power/sagamore-hill | 100 | 0 | 0 | 80 |
| research | 0 | 0 | 0 | 100 |
| contact | 12.5 | 0 | 0 | 61.6 |
| research/archives | 0 | 0 | 0 | 100 |
| calendar/daily-activity/family-crafting-time | 0 | 0 | 0 | 55 |
| visit/hunting-fishing | 0 | 0 | 0 | 43 |
| tr/quotes/citizenship | 25 | 0 | 0 | 55.5 |
| about/press/press-releases/equestrian-statue-heading-trpl | 0 | 0 | 0 | 88 |
| visit/exhibits/artificial-intelligence | 0 | 0 | 0 | 100 |
| staff-members/addison-olson | 0 | 0 | 0 | 43 |
| tr/family/fdr-connection | 0 | 0 | 0 | 8 |
| quiz/rough-riders-family | 100 | 100 | 0 | 75 |
| tr/speeches/strenuous-life | 0 | 0 | 0 | 50.5 |
| calendar/special-event | 0 | 0 | 0 | 99 |
| visit/stargazing | 0 | 0 | 0 | 6 |
| visit/tours | 16.7 | 0 | 0 | 79 |
| about/trustees | 0 | 0 | 50 | 50.5 |
| staff-members/susan-sarna | 0 | 0 | 0 | 85 |
| video/view/yEEsRy7sdng | 100 | 0 | 100 | 55 |
| tr/speeches/man-in-the-arena | 0 | 0 | 0 | 64 |
| tr/quotes/strenuous-life | 25 | 0 | 0 | 20.5 |
| project/sustainability | 16.7 | 0 | 0 | 79.6 |
| tr/new-york-politics/alice-lee | 50 | 0 | 0 | 68.7 |
| visit/eat | 0 | 0 | 28.6 | 28 |
| tr/conservation | 0 | 0 | 0 | 82.5 |
| podcast/good-citizen/susannah-cahalan | 0 | 0 | 0 | 50 |
| legal/terms | 0 | 0 | 0 | 56 |
| calendar/specialty-tour/theodore-roosevelt-and-american-empire-tour | 0 | 0 | 0 | 100 |
| membership/neighbor | 100 | 0 | 0 | 100 |
| tr/presidency/brownsville | 0 | 0 | 0 | 8 |
| staff-members | 0 | 0 | 80 | 67.6 |
| visit/outdoors | 0 | 0 | 0 | 18 |
| about/trustees/victoria-chambers | 0 | 0 | 0 | 92.5 |
| about | 0 | 0 | 0 | 45 |
| visit/itineraries/dinosaurs | 100 | 0 | 0 | 100 |
| podcast/good-citizen/george-packer-patriotism-democratic-values-and-turning-fiction | 0 | 0 | 0 | 29.5 |
| video/view/a_UiXan-AX0 | 0 | 0 | 0 | 53 |
| visit/gateway-trails | 0 | 0 | 0 | 46 |
| tr/timeline | 0 | 0 | 0 | 100 |
| video/view/W9sq8PuGQVo | 0 | 0 | 0 | 56 |
| digital-guide | 0 | 0 | 0 | 88.5 |
| visit/exhibits/main | 0 | 0 | 0 | 68 |
| quiz | 0 | 0 | 0 | 13 |
| tr/legacy | 0 | 0 | 0 | 61 |
| visit/lodging/availability | 0 | 0 | 0 | 83 |
| tr/tr-shot | 0 | 0 | 0 | 58 |
| tr | 0 | 0 | 0 | 71 |
| tr/speeches/confession-of-faith | 0 | 0 | 0 | 56 |
| tr/rise-to-power/rough-riders | 0 | 0 | 0 | 1 |
| visit/itineraries/weekend-drives | 0 | 0 | 0 | 14 |
| video/view/7ukgEW1WoTM | 0 | 0 | 0 | 38 |
| tr/people/booker-t-washington | 0 | 0 | 0 | 16.5 |
| tickets/terms | 0 | 0 | 0 | 54.3 |
| join-us | 0 | 0 | 0 | 65 |
| visit/faq/getting-here | 0 | 0 | 0 | 50 |
| visit/hiking | 0 | 0 | 0 | 16.7 |
| about/trustees/doris-kearns-goodwin | 0 | 0 | 0 | 97 |
| tr/early-life/childhood-illness | 0 | 0 | 0 | 100 |
| calendar/specialty-tour | 0 | 0 | 100 | 96 |
| tr/presidency/panama-canal | 0 | 0 | 0 | 98 |
| visit/itineraries/7-day-bismarck-rapid-city | 0 | 0 | 0 | 99 |
| visit/lodging | 0 | 0 | 0 | 27 |
| support | 0 | 0 | 0 | 9 |
| tr/presidency/white-house-family/pets | 100 | 0 | 0 | 17 |
| tr/rise-to-power | 0 | 0 | 0 | 12 |
| calendar/special-event/cowboy-christmas-sugar-cookie-decorating | 0 | 0 | 0 | 59 |
| tr/complex-legacy | 0 | 0 | 0 | 63 |
| tr/presidency/executive-actions/story | 33.3 | 0 | 0 | 72 |
| visit/exhibits/kennerly | 0 | 0 | 0 | 22 |
| calendar/special-event/cowboy-christmas-storytelling | 0 | 0 | 0 | 58 |
| calendar/special-event/elkhorn-evenings | 0 | 0 | 0 | 51 |
| staff-members/blakely-page | 0 | 0 | 0 | 92.5 |
| about/trustees/theodore-roosevelt-v | 0 | 0 | 0 | 86 |
| staff-members/sigrid-letcher | – | – | – | 79 |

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
