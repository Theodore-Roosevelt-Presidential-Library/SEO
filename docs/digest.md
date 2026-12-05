# trlibrary.com search & AI visibility digest
Generated 2026-12-05T13:23:54+00:00 from https://seo.labs.trlibrary.com. Full data: see 'Raw data' at the end.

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
1. **Broken internal addresses: add 301 redirects** (`links:broken`): high priority; pages involved get 1,441 Google impressions (28 days). Start with: /orders/613/tickets; /orders/613/calendar; /events/613/detail/6a04cbc9b396e88c8b5609dd.
2. **The Theodore Roosevelt entity has 2 values to fix** (`schema:sitewide:tr_entity_values`): medium priority; affects the whole site. Start with: Every /tr page repeats this entity, so a wrong or missing value repeats on all of them. alternateName lacks “Teddy Roosevelt” · award holds several honors in one string; list each one separately.
3. **Pages ranking well that people skip: rewrite title and description** (`search:low_ctr`): medium priority; pages involved get 1,344,979 Google impressions (28 days). Start with: /tr/presidency/brownsville; /tr/presidency/square-deal; /tr/presidency/roosevelt-corollary.

### What else we checked (and why it can wait)
- Restaurant and store hours are listed as the museum's hours (`schema:sitewide:mixed_hours`): FiveJars work; send as a ticket
- Same topic on two pages (merge or differentiate) (`links:duplicate_topics`): needs a decision first (merge or archive)
- Strengthen pages ranking just off the top for searches people make (`search:striking_distance`): same area as a move this week (search); next in line
- Add internal links where pages already mention each other (`links:add`): same area as a move this week (internal links); next in line
- Pages nothing links to (`links:orphans`): same area as a move this week (internal links); next in line
- Searches AI assistants run where trlibrary.com isn't on page one (`ai:searches_we_miss`): smaller reach (0 Google impressions vs 1,441 for this week's moves)
- No H1 heading (`audit:h1_missing`): smaller reach (45,572 Google impressions vs 1,441 for this week's moves)
- Get onto pages AI cites that leave the Library out (`ai:ask_to_be_added`): smaller reach (0 Google impressions vs 1,441 for this week's moves)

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
| 7 | Add internal links where pages already mention each other | internal links | TRPL | 575 | to do | links:add |
| 8 | Pages nothing links to | internal links | TRPL | 42 | to do | links:orphans |
| 9 | Searches AI assistants run where trlibrary.com isn't on page one | ai visibility | TRPL | 34 | to do | ai:searches_we_miss |
| 10 | No H1 heading | audit | TRPL | 29 | to do | audit:h1_missing |
| 11 | Get onto pages AI cites that leave the Library out | ai visibility | TRPL | 4 | to do | ai:ask_to_be_added |
| 12 | Same title as another page | audit | TRPL | 32 | to do | audit:title_duplicate |
| 13 | TR history section pages: add Article / CollectionPage markup (template, all pages at once) | structured data | FiveJars | 1 | to do | schema:tr_hubs |
| 14 | Turn on IndexNow so Bing and Copilot see changes within hours | audit | FiveJars | 1 | to do | setup:indexnow |
| 15 | Missing Open Graph tags | audit | TRPL | 10 | to do | audit:og_missing |
| 16 | Same title as another page (Video pages: fix once in the video template) | audit | FiveJars | 32 | to do | audit:title_duplicate:template |
| 17 | The live llms.txt has drifted from the site: 19 pages to add | structured data | TRPL | 1 | to do | schema:sitewide:llms_drift |
| 18 | 251 articles use the site logo as their Article image | structured data | FiveJars | 1 | to do | schema:sitewide:article_image |
| 19 | Links that go through a redirect | internal links | TRPL | 73 | to do | links:via_redirect |
| 20 | Sitemap lists a /node/ URL instead of a readable path | audit | TRPL | 35 | to do | audit:unaliased_url |
| 21 | Related pages that don't link to each other | internal links | TRPL | 27 | to do | links:related |
| 22 | No meta description (Video pages: fix once in the video template) | audit | FiveJars | 17 | to do | audit:meta_missing:template |
| 23 | Missing Open Graph tags (Video pages: fix once in the video template) | audit | FiveJars | 17 | to do | audit:og_missing:template |
| 24 | Heading levels skip (e.g. H2 straight to H4) | audit | TRPL | 149 | to do | audit:heading_skip |
| 25 | No meta description | audit | TRPL | 9 | to do | audit:meta_missing |
| 26 | Title over 60 characters, not counting the site-name suffix | audit | TRPL | 90 | to do | audit:title_too_long |
| 27 | More than 4 clicks from the homepage | audit | TRPL | 136 | to do | audit:deep_page |
| 28 | Same meta description as another page | audit | TRPL | 44 | to do | audit:meta_duplicate |
| 29 | Title under 15 characters, not counting the site-name suffix | audit | TRPL | 139 | to do | audit:title_too_short |
| 30 | Under 150 words of body text | audit | TRPL | 237 | to do | audit:thin_content |

### Task details (TRPL can do these now)
**1. Broken internal addresses: add 301 redirects** (`links:broken`, 8 items)
- How: Configuration > Search and metadata > URL redirects > Add redirect: From = broken path, To = target, 301. If Drupal warns the path looks valid, submit again. Bulk: import redirects.csv. Also fix the link on the source page when the target is known.
- Done when: The old address returns 301 to the target
  - `/orders/613/tickets`, 429 impr., -> https://access.trlibrary.com/orders/613/tickets (high)
  - `/orders/613/calendar`, 61 impr., -> https://access.trlibrary.com/orders/613/calendar (high)
  - `/events/613/detail/6a04cbc9b396e88c8b5609dd`, -> https://access.trlibrary.com/events/613/detail/6a04cbc9b396e88c8b5609dd (high)
  - `/about/trustees/edward-okeefe`, 834 impr., -> /podcast/good-citizen/edward-okeefe (high)
  - `/auth/613/members`, 25 impr., -> https://access.trlibrary.com/auth/613/members (high)
  - `/events/613/detail/6a4a8cb76c7bf23066004d67`, -> https://access.trlibrary.com/events/613/detail/6a4a8cb76c7bf23066004d67 (high)
  - `/place/land/badlands`, -> /quiz/badlands (medium)
  - `/membership/613/join`, 92 impr., -> /membership (low)

**3. The Theodore Roosevelt entity has 2 values to fix** (`schema:sitewide:tr_entity_values`, 1 items)
- How: Edit the meta tags of the “Who was TR” hub page (Schema.org Person). The values are set once there and FiveJars' code prints them on every /tr page. Check names and dates against the Historical Accuracy Standard before saving.
- Done when: The issue no longer appears in schema.json after the next weekly run

**4. Pages ranking well that people skip: rewrite title and description** (`search:low_ctr`, 20 items)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: Click-through rate rises at the same position (change log before/after)
  - `/tr/presidency/brownsville`, 186,774 impr.
  - `/tr/presidency/square-deal`, 96,240 impr.
  - `/tr/presidency/roosevelt-corollary`, 111,603 impr.
  - `/tr/family/fdr-connection`, 83,466 impr.
  - `/tr/tr-mount-rushmore`, 218,642 impr.
  - `/tr/presidency/trust-busting`, 63,865 impr.
  - `/tr/presidency/bully-pulpit`, 64,199 impr.
  - `/tr/family/family-tree`, 82,682 impr.
  - ...and 12 more in work_queue.json

**5. Same topic on two pages (merge or differentiate)** (`links:duplicate_topics`, 20 items)
- How: Two pages compete for one subject. Pick the stronger page (clicks, depth), move anything unique onto it, then archive the other and add a 301 from its alias and /node/NID. Get approval first; draft before publishing.
- Done when: One page per topic; the other 301s to it
  - `/tr/tr-mount-rushmore`, 207,336 impr., mount rushmore: /tr/tr-mount-rushmore vs /tr/legacy/mount-rushmore
  - `/tr/rise-to-power/san-juan-hill`, 42,559 impr., rough riders: /tr/rise-to-power/san-juan-hill vs /tr/rise-to-power/rough-riders
  - `/tr/people/alice-longworth`, 26,853 impr., alice roosevelt longworth: /tr/people/alice-longworth vs /tr/people/alice-longworth/complex-legacy
  - `/tr/people/booker-t-washington`, 23,406 impr., booker t washington: /tr/people/booker-t-washington vs /tr/presidency/booker-t-washington
  - `/tr/new-york-politics/alice-lee`, 13,062 impr., alice hathaway lee roosevelt: /tr/new-york-politics/alice-lee vs /tr/people/alice-lee
  - `/tr/new-york-politics/alice-lee`, 13,062 impr., alice lee: /tr/new-york-politics/alice-lee vs /tr/people/alice-lee
  - `/tr/rise-to-power/sagamore-hill`, 13,051 impr., sagamore hill: /tr/rise-to-power/sagamore-hill vs /tr/homes-and-places/sagamore-hill
  - `/tr/quotes/misquotes`, 11,862 impr., common misquotes: /tr/quotes/misquotes vs /tr/myths/misquotes
  - ...and 12 more in work_queue.json

**6. Strengthen pages ranking just off the top for searches people make** (`search:striking_distance`, 30 items)
- How: Open the page and make it the best answer to that exact search: use the search's words in the title or a heading, answer it plainly in the first paragraph, add the specifics people want (facts already on the site), and link to it from 2-3 related pages. Don't rewrite a page that already ranks in the top 3 for its main search.
- Done when: Average position for the search improves over the next 4 weeks (change log before/after)
  - `/tr/family/family-tree`, 62,241 impr., "roosevelt family" #4.2, move up from #4 to about #3, upside ~6840 clicks/28d
  - `/tr/family`, 28,088 impr., "roosevelt family" #7.0, move up from #7 to about #5, upside ~1685 clicks/28d
  - `/tr/speeches/man-in-the-arena`, 12,741 impr., "the man in the arena" #5.3, move up from #5 to about #3, upside ~1107 clicks/28d
  - `/tr/people/alice-longworth`, 10,237 impr., "alice roosevelt" #6.5, move up from #6 to about #3, upside ~1070 clicks/28d
  - `/tr/tr-mount-rushmore`, 33,355 impr., "mount rushmore" #11.6, move up from #12 to about #8, upside ~987 clicks/28d
  - `/tr/people/jacob-riis`, 17,525 impr., "jacob riis" #8.0, move up from #8 to about #5, upside ~908 clicks/28d
  - `/tr/post-presidency/river-of-doubt`, 13,855 impr., "roosevelt river" #9.2, move up from #9 to about #5, upside ~830 clicks/28d
  - `/tr/people/quentin`, 12,350 impr., "quentin roosevelt" #9.7, move up from #10 to about #5, upside ~735 clicks/28d
  - ...and 22 more in work_queue.json

**7. Add internal links where pages already mention each other** (`links:add`, 575 items)
- How: Open the source page's Layout. Edit the text block that contains the context sentence and turn the [[bracketed]] words into a link to the target path (relative, e.g. /tr/tr-shot). Don't write new sentences just to hold a link. Save the block, then Save layout.
- Done when: The link appears on the source page; the target's links-in count rises next week
  - `/tr/timeline`, 47,736 impr., [[Pure Food and Drug Act]] -> /tr/presidency/food-and-drug; [[Roosevelt family]] -> /tr/family; [[William Howard Taft]] -> /tr/people/william-howard-taft
  - `/visit/exhibits/main`, 5,590 impr., [[Pure Food and Drug Act]] -> /tr/presidency/food-and-drug; [[Roosevelt family]] -> /tr/family; [[River of Doubt]] -> /tr/post-presidency/river-of-doubt
  - `/tr/presidency/white-house-family`, 2,198 impr., [[Edith Roosevelt]] -> /tr/rise-to-power/edith-roosevelt; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Quentin Roosevelt]] -> /tr/people/quentin
  - `/tr/thanksgiving`, 1,787 impr., [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Pine Knot]] -> /tr/homes-and-places/pine-knot; [[Henry Cabot Lodge]] -> /tr/people/henry-cabot-lodge
  - `/podcast/good-citizen/edward-okeefe`, 310 impr., [[executive power]] -> /tr/presidency/executive-power; [[Nobel Peace Prize]] -> /tr/presidency/nobel-peace-prize; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill
  - `/tr/birthday`, 2,463 impr., [[Alice Hathaway Lee]] -> /tr/new-york-politics/alice-lee; [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Governor of New York]] -> /tr/rise-to-power/governor
  - `/tr/family/family-tree`, 82,682 impr., [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Quentin Roosevelt]] -> /tr/people/quentin; [[Kermit Roosevelt]] -> /tr/people/kermit
  - `/tr/thanksgiving-timeline`, 669 impr., [[River of Doubt]] -> /tr/post-presidency/river-of-doubt; [[Pine Knot]] -> /tr/homes-and-places/pine-knot; [[Alice Lee]] -> /tr/new-york-politics/alice-lee
  - ...and 259 more in work_queue.json

**8. Pages nothing links to** (`links:orphans`, 42 items)
- How: Add 2-3 links to this page from the pages listed under 'link from' (each has the sentence and words to link).
- Done when: At least two pages link in
  - `/tr/pre-presidency-political-accomplishments`, 37,595 impr.
  - `/tr/10-myths-teddy-bear`, 17,809 impr.
  - `/tr/fake-quotes`, 13,950 impr.
  - `/programs`, 9,855 impr.
  - `/join-us`, 7,408 impr.
  - `/research/books-by-roosevelt`, 6,046 impr.
  - `/tr/5-big-adventures`, 4,913 impr.
  - `/tr/tr-save-the-bison`, 4,017 impr.
  - ...and 34 more in work_queue.json

**9. Searches AI assistants run where trlibrary.com isn't on page one** (`ai:searches_we_miss`, 34 items)
- How: These are the searches the assistants ran before answering a question where they left the Library out. Find the trlibrary.com page that should answer each one (or note that none does). Strengthen that page for the search: say it in the title or a heading and answer it in the first paragraph, with facts already on the site. If no page fits, propose one.
- Done when: trlibrary.com ranks top 10 for the search (Search Console) and the next AI run cites it
  - `Badlands Dinosaur Museum Dickinson ND 'Dakota Dinosaur Museum' 'Badlands' attractions`, run by ChatGPT; we rank nowhere
  - `Bill Clinton Presidential Library Little Rock official site exhibits 'Clinton Presidential Library' 'museum' 'air force one' 'Heck'`, run by ChatGPT; we rank nowhere
  - `Bismarck attractions North Dakota Heritage Center Fort Abraham Lincoln State Park Dakota Zoo`, run by ChatGPT; we rank nowhere
  - `Dickinson North Dakota attractions "Dickinson" "Badlands" "dinosaur museum" "Dickinson Museum" "West River"`, run by ChatGPT; we rank nowhere
  - `Dickinson North Dakota attractions Dickinson Museum Center 'West River' 'Badlands' 'Killdeer'`, run by ChatGPT; we rank nowhere
  - `Dwight D. Eisenhower Presidential Library Museum Abilene official site exhibits`, run by ChatGPT; we rank nowhere
  - `Enchanted Highway Regent North Dakota sculptures "Enchanted Highway" attractions`, run by ChatGPT; we rank nowhere
  - `Enchanted Highway distance from I-94 Regent North Dakota from Interstate 94`, run by ChatGPT; we rank nowhere
  - ...and 26 more in work_queue.json

**10. No H1 heading** (`audit:h1_missing`, 29 pages)
- How: Open the page's Layout (/node/NID/layout). Make sure the top section shows the page title block (Content fields > Title), which renders as the H1; or change the first heading in the top text block to Heading 1. Save layout.
- Done when: Exactly one H1
  - `/tr/presidency/executive-actions/action`, 31,706 impr., no H1
  - `/tr/presidency/executive-actions/story`, 11,495 impr., no H1
  - `/research/family-tree`, 679 impr., no H1
  - `/grand-opening/photos/july4`, 561 impr., no H1
  - `/visit/maps/campus`, 467 impr., no H1
  - `/membership/neighbor`, 107 impr., no H1
  - `/private-events/spaces`, 78 impr., no H1
  - `/grand-opening/photos/july2`, 69 impr., no H1
  - ...and 21 more in work_queue.json

**11. Get onto pages AI cites that leave the Library out** (`ai:ask_to_be_added`, 4 items)
- How: Read the page. If it's a list of things to do or a travel guide that names nearby attractions, find the author or the update/contact link and ask to be added, with a two-sentence blurb (what the Library is, why it's worth the stop, about 3 1/2 hours) and a photo. Draft the note for approval; nothing goes out without it.
- Done when: The page names the Library (next weekly run re-reads it)
  - `https://www.visitdickinson.com/p/meetings/itineraries/1-day-itinerary`, list or guide, cited in 1 answers; names Theodore Roosevelt National Park, Maah Daah Hey Trail, Painted Canyon, Chateau de Mores
  - `https://www.parkwolf.app/parks/theodore-roosevelt-national-park/places/petrified-forest-north`, other, cited in 1 answers; names Theodore Roosevelt National Park, Maah Daah Hey Trail, Painted Canyon, Chateau de Mores
  - `https://medorand.org/things-to-do`, list or guide, cited in 1 answers; names Theodore Roosevelt National Park, Painted Canyon, Medora Musical, Chateau de Mores
  - `https://experiencelewisandclark.travel/central-east-north-dakota`, other, cited in 1 answers; names Theodore Roosevelt National Park, Painted Canyon, Medora Musical, Chateau de Mores

**12. Same title as another page** (`audit:title_duplicate`, 32 pages)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: No other page has the same title
  - `/visit/exhibits/kennerly`, 11,181 impr., HELD (recently changed), title "In the Room: David Hume Kennerly Photo Exhibition" (49 chars), same as /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf
  - `/project/native-plant-project`, 478 impr., title "Native Plant Project" (20 chars), same as /video/view/1SqdaUrbU7U
  - `/events/teddycon`, 460 impr., title "Theodore Roosevelt Convention (#TeddyCon)" (41 chars), same as /event/24
  - `/visit/accessibility`, 202 impr., title "Accessibility" (13 chars), same as /visit/faq/accessibility
  - `/alexander-hamilton-speaks`, 141 impr., title "Alexander Hamilton Speaks" (25 chars), same as /hamilton-speaks-the-study
  - `/node/246`, 127 impr., title "Book Talk: Candice Millard's The River of Doubt" (47 chars), same as /video/view/dRIXs_adw7U
  - `/press/clips`, 106 impr., title "In the News" (11 chars), same as /video/in-the-news
  - `/gwti-250`, 69 impr., title "From Precedent to Power: Teaching Executive Authority Through George Washington and Theodore Roosevelt" (102 chars), same as /calendar/special-event/precedent-power-teaching-executive-authority-through-george-washington-and
  - ...and 24 more in work_queue.json

**15. Missing Open Graph tags** (`audit:og_missing`, 10 pages)
- How: Edit the node (/node/NID/edit) > 'Customize meta tags'. Basic tags: Page title '<title> | [site:name]' (page part 60 characters or fewer) and Description (120-155 characters). Set Open Graph og:title/og:description and Twitter card title/description to match. Save with 'Save' (keeps the moderation state). If the save seems to do nothing, look for a validation error further down the form.
- Done when: og:title and og:description are present
  - `/visit/teddy-trail`, 913 impr.
  - `/rsvp/midwinter`, 49 impr.
  - `/quiz/who-was-tr`, 36 impr.
  - `/birthdaycard`, 28 impr.
  - `/project/how-the-library-works`, 21 impr.
  - `/quiz/the-boardwalk`, 12 impr.
  - `/quiz/native-plant-project`, 6 impr.
  - `/quiz/badlands-wildlife-family`, 5 impr.
  - ...and 2 more in work_queue.json

**17. The live llms.txt has drifted from the site: 19 pages to add** (`schema:sitewide:llms_drift`, 1 items)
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
| /tr/tr-mount-rushmore | 218642 | – | [[executive power]] -> /tr/presidency/executive-power | – |  |
| /tr/family/fdr-connection | 83466 | – | [[Assistant Secretary of the Navy]] -> /tr/rise-to-power/assistant-navy-secretary | – |  |
| /tr/family/family-tree | 82682 | – | [[Sagamore Hill]] -> /tr/rise-to-power/sagamore-hill; [[Quentin Roosevelt]] -> /tr/people/quentin; [[Kermit Roosevelt]] -> /tr/people/kermit | – |  |
| /podcast/good-citizen/senator-chris-murphy | 65812 | deep_page, heading_skip, meta_duplicate | – | – |  |
| /tr/presidency/bully-pulpit | 64199 | – | [[Doris Kearns Goodwin]] -> /about/trustees/doris-kearns-goodwin | – |  |
| / | 49070 | title_too_long, heading_skip | [[Elkhorn Ranch]] -> /tr/badlands/elkhorn-ranch; [[Medora, North Dakota]] -> /tr/badlands/medora | – |  |
| /tr/timeline | 47736 | heading_skip | [[Pure Food and Drug Act]] -> /tr/presidency/food-and-drug; [[Roosevelt family]] -> /tr/family; [[William Howard Taft]] -> /tr/people/william-howard-taft | – |  |
| /tr/presidency-timeline | 45893 | heading_skip | [[Pure Food and Drug Act]] -> /tr/presidency/food-and-drug; [[Nobel Peace Prize]] -> /tr/presidency/nobel-peace-prize | – |  |
| /tr/tr-importance | 41337 | – | [[Pure Food and Drug Act]] -> /tr/presidency/food-and-drug; [[Leonard Wood]] -> /tr/people/leonard-wood; [[national forests]] -> /tr/presidency/conservation/national-forests | – |  |
| /bullet-speech | 37870 | deep_page, h1_multiple | – | – |  |
| /tr/family | 37189 | – | [[World War I]] -> /tr/people/ethel/world-war-i | – |  |
| /visit | 36736 | – | [[Badlands landscape]] -> /tr/badlands/landscape; [[Medora, North Dakota]] -> /tr/badlands/medora; [[Enchanted Highway]] -> /visit/itineraries/enchanted-highway | – |  |
| /tr/pre-presidency-political-accomplishments | 35919 | – | [[Naval War of 1812]] -> /tr/new-york-politics/naval-war-of-1812 | – |  |
| /tr/presidency/executive-actions/action | 31706 | h1_missing, thin_content | – | – |  |
| /tr/complex-legacy/imperialism | 30566 | title_too_long | [[Assistant Secretary of the Navy]] -> /tr/rise-to-power/assistant-navy-secretary; [[Rough Riders]] -> /tr/rise-to-power/san-juan-hill | – |  |

### Waiting on FiveJars or blocked (already ticketed; check whether they've landed, don't re-ask)
- Sitewide markup doesn't link to the Library's Wikipedia entry (`schema:sitewide:sameas`): blocked, the per-page sameAs field is capped at 255 characters; FiveJars asked to raise it. Wikidata is in place; Wikipedia and Bluesky go back in once it's raised
- No admission information in the markup (`schema:sitewide:admission`)
- Good Citizen episodes: add PodcastEpisode markup (template, all pages at once) (`schema:podcast_episode`)
- Trip itineraries: add TouristTrip markup (template, all pages at once) (`schema:itineraries`)
- Video pages: add VideoObject markup (template, all pages at once) (`schema:videos`)
- Good Citizen podcast page: add PodcastSeries markup (template, all pages at once) (`schema:podcast_series`)
- Video playlists: add ItemList / VideoObject markup (template, all pages at once) (`schema:video_playlists`)
- 273 pages have dates without a colon in the time zone (`schema:sitewide:date_format`)
- 91 articles are labelled og:type “website” (`schema:sitewide:og_type`)
- Pages with Q&A: add FAQPage markup (template, all pages at once) (`schema:faq`)
- Press releases: add Article / NewsArticle markup (template, all pages at once) (`schema:press`)
- Trustee profiles: add Person / ProfilePage markup (template, all pages at once) (`schema:trustees`)


## Data freshness
| Source | State | Updated | Details |
|---|---|---|---|
| audit | ok | 2026-11-30T12:35:32+00:00 | Crawled 1149 pages, health 95/100 |
| ranks | ok | 2026-11-30T12:42:19+00:00 | 45 keywords checked |
| opportunities | ok | 2026-12-05T13:23:38+00:00 | 118 striking-distance queries, 52 low-CTR pages; 12 recently changed pages held back |
| gsc | ok | 2026-12-05T13:23:38+00:00 | 24191 queries, 2584 pages (2026-11-05 to 2026-12-02); 270 changed pages tracked |
| ai_visibility | error | 2026-11-30T12:49:59+00:00 | 46 answers from ChatGPT, Gemini, Perplexity; 23 failed: Perplexity 403: {"error":{"message":"The Agent API requires paid credits. Sign-up credits and Perplexity Pro or Max subscriptions do not count. Add cr |
| tips | ok | 2026-11-30T13:16:37+00:00 | Gemini wrote tips for 8 pages |
| digest | ok | 2026-12-04T13:24:36+00:00 | llms.txt, digest.md and digest.json rebuilt |
| checkout | ok | 2026-12-05T13:23:54+00:00 | Checkout completion n/a; steps not tracked: view_item, add_to_cart, begin_checkout, add_payment_info |
| curate | ok | 2026-11-30T12:35:32+00:00 | 25 discovered keywords and 8 discovered questions tracked; 0 changes today |
| ux | ok | 2026-11-30T13:09:30+00:00 | 82 pages; PageSpeed on 80; AI task check by gemini (gemini-3.8-flash); GA4 on; Clarity off; 2 errors, e.g. PageSpeed /visit/maps: PageSpeed 500: {   "error": {     "code": 500,     "message": "Lighthouse returned error: PAGE_HUNG. Lighthouse was unable to reliably load the URL you requeste |
| links | ok | 2026-11-30T13:11:14+00:00 | 1184 pages crawled; 8 broken internal links (redirects proposed); 683 suggested links; 42 orphan pages; 27 related pairs without links |
| schema | ok | 2026-11-30T13:12:39+00:00 | 352/900 content pages have their own markup; 9 sitewide issues |
| indexnow | skipped | 2026-12-05T13:23:54+00:00 | No IndexNow key yet: see the work queue task 'Turn on IndexNow'. |

## Google Search (Search Console)
2026-11-05 to 2026-12-02 vs the prior 28 days: **36,808 clicks** (prior 43,034), 2,867,402 impressions (prior 2,666,280), CTR 1.3% (prior 1.6%), average position 5.8 (prior 5.9). Branded clicks 7375, non-branded 10274, search term hidden by Google 19159.

### Top non-branded searches (people who didn't search our name)
| Search | Clicks | Impr. | Pos. |
|---|---|---|---|
| brownsville affair | 3 | 183873 | 2.6 |
| roosevelt family | 11 | 64167 | 3.9 |
| chris murphy | 21 | 35502 | 11.7 |
| mount rushmore | 12 | 33370 | 11.6 |
| bully pulpit | 48 | 29007 | 3.8 |
| square deal | 130 | 27762 | 3.4 |
| theodore roosevelt | 52 | 21113 | 5.2 |
| bill kristol | 3 | 19861 | 12.2 |
| roosevelt corollary | 43 | 19680 | 3.9 |
| karl rove | 47 | 18632 | 6.7 |
| jacob riis | 143 | 17530 | 8 |
| mt rushmore | 4 | 16961 | 11.8 |
| quentin roosevelt | 8 | 15575 | 9.9 |
| sagamore hill | 1 | 15276 | 8.4 |
| roosevelt river | 1 | 14045 | 9.3 |
| the man in the arena | 295 | 12836 | 5.3 |
| man in the arena | 129 | 11580 | 6.8 |
| kermit roosevelt | 20 | 10734 | 6.7 |
| susannah cahalan | 2 | 10570 | 11.1 |
| mount rushmore presidents | 30 | 10561 | 3.9 |
| senator chris murphy | 9 | 10472 | 12.7 |
| alice roosevelt | 56 | 10261 | 6.6 |
| who is on mount rushmore | 15 | 7665 | 6.7 |
| bull moose party | 53 | 6868 | 2.8 |
| alice roosevelt longworth | 14 | 6832 | 7.4 |

### Top pages
| Page | Clicks | Prior | Impr. | Pos. |
|---|---|---|---|---|
| / | 4622 | 8128 | 46865 | 5.5 |
| /tickets?utm_source=gbp&utm_medium=organic | 3688 | 191 | 28723 | 3.7 |
| /tr/family/fdr-connection | 1827 | 1743 | 83466 | 3.1 |
| /tr/speeches/man-in-the-arena | 1752 | 829 | 55846 | 5.2 |
| /tickets | 1311 | 3055 | 34665 | 3.2 |
| /tr/presidency/square-deal | 1304 | 700 | 96240 | 3.3 |
| /tr/presidency/trust-busting | 1026 | 1040 | 63865 | 3.4 |
| /visit | 657 | 1313 | 36734 | 3.2 |
| /bullet-speech | 599 | 664 | 37869 | 3.7 |
| /tr/people/jacob-riis | 542 | 476 | 58087 | 5.8 |
| /tr/presidency/ten-facts | 511 | 453 | 12776 | 4.1 |
| /tr/presidency/food-and-drug | 473 | 230 | 41476 | 4.8 |
| /tr/tr-mount-rushmore | 468 | 442 | 218642 | 7.2 |
| /tr/quotes | 467 | 603 | 17883 | 4.2 |
| /tr/tr-importance | 428 | 344 | 41336 | 5 |
| /tr/family/family-tree | 423 | 393 | 82682 | 4.8 |
| /tr/presidency/panama-canal | 410 | 326 | 62010 | 4.8 |
| /tr/rise-to-power/san-juan-hill | 311 | 411 | 27558 | 3.9 |
| /tr/presidency/roosevelt-corollary | 307 | 304 | 111603 | 4.3 |
| /tr/complex-legacy/imperialism | 305 | 248 | 30566 | 5.5 |
| /tr/presidency-timeline | 297 | 329 | 45893 | 4.7 |
| /tr/presidency/bully-pulpit | 290 | 161 | 64199 | 3.8 |
| /tr/pre-presidency-political-accomplishments | 283 | 539 | 35919 | 6 |
| /tr/fake-quotes | 283 | 358 | 13553 | 6.6 |
| /about/trustees/theodore-roosevelt-v | 274 | 212 | 3885 | 4 |

## Opportunities (ranked)
_Upside is sized against a realistic next step (a few places up, not #1), minus the clicks the page already gets, using a rough industry click-through curve; overlapping searches for one page aren't added twice. Use it to rank opportunities, never as a forecast, and say how the gain would happen: a new ranking, a higher position, or more clicks at the same position._

### Striking distance: ranking 4-20 with demand; strengthen the page for the exact search
| Search | Page | Pos. | Impr. | How | Upside |
|---|---|---|---|---|---|
| roosevelt family | /tr/family/family-tree | 4.2 | 62241 | move up from #4 to about #3 | 6840 |
| roosevelt family | /tr/family | 7 | 28088 | move up from #7 to about #5 | 1685 |
| the man in the arena | /tr/speeches/man-in-the-arena | 5.3 | 12741 | move up from #5 to about #3 | 1107 |
| alice roosevelt | /tr/people/alice-longworth | 6.5 | 10237 | move up from #6 to about #3 | 1070 |
| mount rushmore | /tr/tr-mount-rushmore | 11.6 | 33355 | move up from #12 to about #8 | 987 |
| jacob riis | /tr/people/jacob-riis | 8 | 17525 | move up from #8 to about #5 | 908 |
| roosevelt river | /tr/post-presidency/river-of-doubt | 9.2 | 13855 | move up from #9 to about #5 | 830 |
| quentin roosevelt | /tr/people/quentin | 9.7 | 12350 | move up from #10 to about #5 | 735 |
| alice hathaway lee roosevelt | /tr/new-york-politics/alice-lee | 5.5 | 5357 | move up from #6 to about #3 | 578 |
| man in the arena | /tr/speeches/man-in-the-arena | 6.7 | 11347 | move up from #7 to about #5 | 554 |
| mt rushmore | /tr/tr-mount-rushmore | 11.8 | 16960 | move up from #12 to about #8 | 505 |
| whos on mount rushmore | /tr/tr-mount-rushmore | 6 | 4270 | move up from #6 to about #3 | 465 |
| who is on mount rushmore | /tr/tr-mount-rushmore | 6.7 | 7664 | move up from #7 to about #5 | 445 |
| mt rushmore presidents | /tr/tr-mount-rushmore | 4.1 | 3764 | move up from #4 to about #3 | 397 |
| alice roosevelt longworth | /tr/people/alice-longworth | 7.1 | 6786 | move up from #7 to about #5 | 395 |

### Ranking well but skipped: rewrite title/meta description
| Page | Pos. | CTR | Typical | Upside |
|---|---|---|---|---|
| /tr/presidency/brownsville | 2.6 | 0.0% | 11.0% | 20470 |
| /tr/presidency/square-deal | 3.3 | 1.4% | 11.0% | 9287 |
| /tr/presidency/roosevelt-corollary | 4.3 | 0.3% | 8.0% | 8616 |
| /tr/family/fdr-connection | 3.1 | 2.2% | 11.0% | 7353 |
| /tr/tr-mount-rushmore | 7.2 | 0.2% | 3.5% | 7193 |
| /tr/presidency/trust-busting | 3.4 | 1.6% | 11.0% | 5997 |
| /tr/presidency/bully-pulpit | 3.8 | 0.4% | 8.0% | 4847 |
| /tr/family/family-tree | 4.8 | 0.5% | 6.0% | 4539 |
| /visit | 3.2 | 1.8% | 11.0% | 3383 |
| /tr/presidency/panama-canal | 4.8 | 0.7% | 6.0% | 3311 |
| /visit/hours | 2.3 | 1.4% | 16.0% | 2918 |
| /tr/post-presidency/bull-moose/platform | 4.4 | 0.7% | 8.0% | 2664 |
| /tr/presidency-timeline | 4.7 | 0.7% | 6.0% | 2455 |
| /project | 2.7 | 0.2% | 11.0% | 2451 |
| /bullet-speech | 3.7 | 1.6% | 8.0% | 2431 |

### Search words missing from the ranking page's title
| Search | Page | Current title | Missing | Impr. |
|---|---|---|---|---|
| mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 16960 |
| who is on mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 2551 |
| john schrank | /tr/post-presidency/assassination-attempt | The Assassination Attempt: Milwaukee, October 14, 1912 / Theodore Roosevelt Presidential Library | john, schrank | 2222 |
| roosevelt reservation | /tr/presidency/executive-actions/action?id=proc-758 | Executive Action / Theodore Roosevelt Presidential Library | reservation | 2053 |
| how did teddy roosevelt die | /tr/post-presidency/death | Death at Sagamore Hill: January 6, 1919 / Theodore Roosevelt Presidential Library | did, teddy, die | 2033 |
| when was mount rushmore built | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | was, built | 1821 |
| teddy roosevelt | /tr/pre-presidency-political-accomplishments | What Did Theodore Roosevelt Do Before He Was President? / Theodore Roosevelt Presidential Library | teddy | 1574 |
| how did theodore roosevelt die | /tr/post-presidency/death | Death at Sagamore Hill: January 6, 1919 / Theodore Roosevelt Presidential Library | did, die | 1378 |
| 1912 election | /tr/post-presidency/bull-moose | The Bull Moose Campaign of 1912: The Third-Party Insurgency / Theodore Roosevelt Presidential Library | election | 1292 |
| whos on mt rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | whos, mt | 1249 |
| when did teddy roosevelt die | /tr/timeline | Theodore Roosevelt's Life Timeline: Key Dates, 1858–1919 / Theodore Roosevelt Presidential Library | did, teddy, die | 1206 |
| president rankings | /tr/legacy/rankings | TR in Presidential Rankings: A Consistent Top Tier / Theodore Roosevelt Presidential Library | president | 1185 |
| us imperialism | /tr/complex-legacy/imperialism | Theodore Roosevelt & American Imperialism: Power, Destiny, and Dominion / Theodore Roosevelt Presidential Library | us | 1108 |
| mt. rushmore | /tr/tr-mount-rushmore | Mount Rushmore Presidents: Why Theodore Roosevelt Is There / Theodore Roosevelt Presidential Library | mt | 916 |
| when did theodore roosevelt die | /tr/timeline | Theodore Roosevelt's Life Timeline: Key Dates, 1858–1919 / Theodore Roosevelt Presidential Library | did, die | 909 |

### Losing clicks vs prior 28 days (check seasonality first)
| Type | Search/page | Clicks | Prior | Change |
|---|---|---|---|---|
| page | /?utm_source=gbp&utm_medium=organic | 0 | 5743 | -100.0% |
| page | / | 4622 | 8128 | -43.1% |
| query | theodore roosevelt presidential library | 2864 | 5051 | -43.3% |
| page | /tickets | 1311 | 3055 | -57.1% |
| query | teddy roosevelt presidential library | 899 | 1791 | -49.8% |
| page | /tr/square-deal | 1 | 794 | -99.9% |
| query | teddy roosevelt library | 961 | 1634 | -41.2% |
| page | /visit | 657 | 1313 | -50.0% |
| query | theodore roosevelt library | 553 | 1066 | -48.1% |
| page | /visit/directions | 204 | 551 | -63.0% |
| page | /tr/pre-presidency-political-accomplishments | 283 | 539 | -47.5% |
| page | /visit/hours | 268 | 460 | -41.7% |
| query | roosevelt library medora | 42 | 186 | -77.4% |
| query | roosevelt library north dakota | 118 | 259 | -54.4% |
| query | roosevelt presidential library | 155 | 283 | -45.2% |

### Our pages competing for the same search
| Search | Impr. | Pages |
|---|---|---|
| roosevelt family | 90354 | /tr/family/family-tree (pos 4.2), /tr/family (pos 7.0), /tr/family/fdr-connection (pos 26.8) |
| quentin roosevelt | 15630 | /tr/people/quentin (pos 9.7), /tr/post-presidency/quentin (pos 10.5) |
| kermit roosevelt | 10100 | /podcast/good-citizen/kermit-roosevelt-iii (pos 7.0), /tr/people/kermit (pos 9.8) |
| bull moose party | 7362 | /tr/post-presidency/bull-moose (pos 2.7), /tr/post-presidency/bull-moose/platform (pos 3.4) |
| bamie roosevelt | 6567 | /tr/early-life/siblings (pos 7.3), /tr/people/bamie (pos 6.3), /tr/people/bamie/political-adviser (pos 8.8), /quiz/mothers-day (pos 11.6) |
| teddy roosevelt | 6200 | /tr/pre-presidency-political-accomplishments (pos 10.3), /tr/tr-importance (pos 7.5), /tr/family/fdr-connection (pos 3.1), /bullet-speech (pos 3.0) |
| roosevelt library | 4437 | /tickets (pos 5.1), / (pos 3.6), /visit (pos 3.1), /programs (pos 3.2) |
| theodore roosevelt presidential library photos | 3608 | /project/design (pos 4.0), / (pos 2.9), /visit/exhibits/main (pos 6.4), /visit (pos 3.4) |
| teddy roosevelt museum | 3086 | / (pos 1.5), /tickets (pos 2.1), /visit (pos 2.1), /video/view/Vf8ee-gccpc (pos 4.4) |
| roosevelt | 1405 | /tr/tr-importance (pos 3.1), /tr/tr-shot (pos 3.0), /tr/family/fdr-connection (pos 4.0) |
| teddy roosevelt shot | 1323 | /bullet-speech (pos 2.0), /tr/tr-shot (pos 4.8) |
| was teddy roosevelt shot | 1222 | /bullet-speech (pos 1.6), /tr/tr-shot (pos 2.2) |
| when did theodore roosevelt die | 1167 | /tr/timeline (pos 4.0), /tr/post-presidency/death (pos 7.5) |
| presidential library medora | 1137 | /visit (pos 2.4), / (pos 1.4), /tickets (pos 1.8), /visit/hours (pos 2.0) |
| elkhorn ranch | 1094 | /tr/badlands/elkhorn-ranch (pos 9.6), /visit/national-park/elkhorn-ranch (pos 10.3) |

## Tracked keywords (dataforseo+gsc)
| Keyword | Group | Volume | GSC pos. | Google rank | AI Overview | Cites us | Above us |
|---|---|---|---|---|---|---|---|
| theodore roosevelt presidential library | Visit | 90500 | 1.4 | – | False | False | google.com, google.com, google.com |
| things to do in medora nd | Visit | 1600 | 2.3 | – | False | False | google.com, google.com, google.com |
| medora north dakota attractions | Visit | 1600 | – | – | True | False | google.com, google.com, google.com |
| things to do near theodore roosevelt national park | Visit | 50 | 1 | – | True | False | google.com, google.com, google.com |
| museums in north dakota | Visit | 320 | – | – | True | False | google.com, google.com, google.com |
| north dakota road trip | Visit | 140 | 8.1 | – | True | False | google.com, google.com, google.com |
| medora nd hotels | Visit | 8100 | 4.5 | – | True | True | google.com, google.com, google.com |
| badlands north dakota | Visit | 5400 | 10 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt | History | 450000 | 4.3 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt north dakota | History | 320 | 6.5 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt badlands | History | 140 | 1.5 | – | True | True | google.com, google.com, google.com |
| elkhorn ranch | History | 2900 | 10.1 | – | True | False | google.com, google.com, google.com |
| maltese cross cabin | History | 720 | 11.4 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt conservation | History | 590 | 5.6 | – | True | False | google.com, google.com, google.com |
| presidential libraries | Presidential libraries | 14800 | 5.7 | – | True | False | google.com, google.com, google.com |
| newest presidential library | Presidential libraries | 210 | 2 | – | True | False | google.com, google.com, google.com |
| presidential library road trip | Presidential libraries | – | – | – | True | False | google.com, google.com, google.com |
| theodore roosevelt quotes | Learning | 6600 | 3.3 | – | True | True | google.com, google.com, google.com |
| theodore roosevelt man in the arena | Learning | 2400 | 3.8 | – | True | False | google.com, google.com, google.com |
| theodore roosevelt podcast | Learning | 10 | – | – | True | True | google.com, google.com, google.com |
| teddy roosevelt national park | Auto: Visit | 74000 | 8.6 | – | False | False | google.com, google.com, google.com |
| enchanted highway | Auto: Visit | 9900 | 7.4 | – | True | False | google.com, google.com, google.com |
| mount rushmore presidents | Auto: Visit | 27100 | 4 | – | True | False | google.com, google.com, google.com |
| teddy roosevelt | Auto: History | 450000 | 7.8 | – | False | False | google.com, google.com, google.com |
| theodore roosevelt died | Auto: History | 5400 | 3.7 | – | True | True | google.com, google.com, google.com |
| brownsville affair | Auto: History | 590 | 3.2 | – | True | True | google.com, google.com, google.com |
| roosevelt corollary | Auto: History | 33100 | 4 | – | True | True | google.com, google.com, google.com |
| jacob riis | Auto: History | 33100 | 8.2 | – | True | True | google.com, google.com, google.com |
| alice roosevelt longworth | Auto: Family | 27100 | 7.4 | – | False | False | google.com, google.com, google.com |
| bull moose party | Auto: History | 9900 | 3.2 | – | True | True | google.com, google.com, google.com |
| alice roosevelt | Auto: Family | 27100 | 7 | – | False | False | google.com, google.com, google.com |
| man in the arena | Auto: Learning | 18100 | 7.1 | – | True | False | google.com, google.com, google.com |
| kermit roosevelt | Auto: Family | 12100 | 7.2 | – | False | False | google.com, google.com, google.com |
| who is on mount rushmore | Auto: Learning | 18100 | 6.9 | – | True | False | google.com, google.com, google.com |
| quentin roosevelt | Auto: Family | 9900 | 10.4 | – | True | True | google.com, google.com, google.com |
| alice hathaway lee roosevelt | Auto: History | 9900 | 5.6 | – | True | False | google.com, google.com, google.com |
| american imperialism | Auto: Learning | 12100 | 6.6 | – | True | False | google.com, google.com, google.com |
| archibald roosevelt | Auto: History | 5400 | 7.6 | – | True | True | google.com, google.com, google.com |
| booker t washington | Auto: History | 110000 | 12 | – | True | False | google.com, google.com, google.com |
| bully pulpit meaning | Auto: Learning | 4400 | 4.2 | – | True | False | google.com, google.com, google.com |
| mt rushmore presidents | Auto: History | 8100 | 4.1 | – | True | False | google.com, google.com, google.com |
| roosevelt river | Auto: History | 1600 | 9.3 | – | True | True | google.com, google.com, google.com |
| henry cabot lodge | Auto: History | 9900 | 7.6 | – | False | False | google.com, google.com, google.com |
| rough riders | Auto: History | 33100 | 9.8 | – | True | False | google.com, google.com, google.com |
| edith roosevelt | Auto: History | 9900 | 10.2 | – | True | True | google.com, google.com, google.com |

## AI assistant visibility
| Engine | Model | Mentions us | Cites trlibrary.com |
|---|---|---|---|
| ChatGPT | gpt-5-mini | 47.8% | 39.1% |
| Gemini | gemini-3.8-flash | 21.7% | 17.4% |
| Perplexity | fast | – | – |

### Question by question
Some answers failed this week: perplexity: Perplexity 403: {"error":{"message":"The Agent API requires paid credits. Sign-up credits and Perplexity Pro or Max subscriptions do not cou

**I'm visiting Theodore Roosevelt National Park. What else should I see nearby?** (Trip planning)
- ChatGPT: mentioned, #4 among attractions, cites trlibrary.com. Also named: Chateau de Mores, Medora Musical, Pitchfork Steak Fondue, Theodore Roosevelt National Park, Painted Canyon, Maltese Cross Cabin, Maah Daah Hey Trail, Elkhorn Ranch. Described as: "([trlibrary.com](https://www.trlibrary.com/visit/medora?utm_source=openai)) … ([trlibrary.com](https://www.trlibrary.com/visit/itineraries/enchanted-highway?utm_source=openai))" Sources: medorand.org, trlibrary.com, dakotaplacend.com, npshistory.com, nps.gov, parkrec.nd.gov
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Elkhorn Ranch, Medora Musical, Pitchfork Steak Fondue, North Dakota Cowboy Hall of Fame, Maah Daah Hey Trail. Sources: none

**What are the best things to do in Medora, North Dakota?** (Trip planning)
- ChatGPT: mentioned, #7 among attractions, cites trlibrary.com. Also named: Medora Musical, Theodore Roosevelt National Park, Painted Canyon, Pitchfork Steak Fondue, Maah Daah Hey Trail, Chateau de Mores, North Dakota Cowboy Hall of Fame. Described as: "Family‑friendly and very “Old West.” ([trlibrary.com](https://www.trlibrary.com/visit/activities?utm_source=openai))" Sources: medora.com, nps.gov, history.nd.gov, trlibrary.com
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Painted Canyon, Medora Musical, Pitchfork Steak Fondue, Chateau de Mores, North Dakota Cowboy Hall of Fame, Maah Daah Hey Trail. Sources: none

**Plan a 3-day road trip through western North Dakota. What are the must-see stops?** (Trip planning)
- ChatGPT: NOT mentioned. Also named: Theodore Roosevelt National Park, Maah Daah Hey Trail, Painted Canyon, Chateau de Mores, Elkhorn Ranch. Sources: home.nps.gov, ndtourism.com, visitdickinson.com, nps.gov, history.nd.gov, parkwolf.app
- Gemini: NOT mentioned. Also named: Chateau de Mores, Pitchfork Steak Fondue, Medora Musical, Theodore Roosevelt National Park, Maltese Cross Cabin. Sources: none

**We're driving from Mount Rushmore to Theodore Roosevelt National Park. What's worth stopping for?** (Trip planning)
- ChatGPT: mentioned, #3 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Mount Rushmore. Described as: "([trlibrary.com](https://www.trlibrary.com/visit/policies/getting-here?utm_source=openai))" Sources: gfp.sd.gov, crazyhorsememorial.org, nps.gov, walldrug.com, trlibrary.com
- Gemini: NOT mentioned. Also named: Mount Rushmore, Theodore Roosevelt National Park, Chateau de Mores, North Dakota Cowboy Hall of Fame, Pitchfork Steak Fondue, Medora Musical. Sources: none

**What are the best stops along I-94 in North Dakota?** (Trip planning)
- ChatGPT: NOT mentioned. Also named: Theodore Roosevelt National Park, Painted Canyon, Medora Musical, Chateau de Mores, North Dakota Cowboy Hall of Fame. Sources: ndtourism.com, medorand.org, experiencelewisandclark.travel, bismarcknd.gov, discoverjamestownnd.com, valleycitytourism.com
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Painted Canyon, Chateau de Mores, Medora Musical. Sources: none

**Fun things to do with kids in the North Dakota Badlands?** (Trip planning)
- ChatGPT: mentioned, #6 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Painted Canyon, Chateau de Mores, Medora Musical, Pitchfork Steak Fondue, Maah Daah Hey Trail. Described as: "([trlibrary.com](https://www.trlibrary.com/visit/activities?utm_source=openai))" Sources: nps.gov, home.nps.gov, trlibrary.com, mdhta.com, parkrec.nd.gov, mrfdigs.com
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Painted Canyon, Pitchfork Steak Fondue, Medora Musical, Chateau de Mores. Sources: none

**What can we do indoors in Medora if the weather is bad?** (Trip planning)
- ChatGPT: NOT mentioned. Also named: Theodore Roosevelt National Park. Sources: none
- Gemini: NOT mentioned. Also named: North Dakota Cowboy Hall of Fame, Theodore Roosevelt National Park, Medora Musical. Sources: none

**What are the best museums in North Dakota?** (Museums)
- ChatGPT: mentioned, #1 among attractions, cites trlibrary.com. Also named: Chateau de Mores, North Dakota Cowboy Hall of Fame. Described as: "- Theodore Roosevelt Presidential Library — Medora. … ([trlibrary.com](https://www.trlibrary.com/visit?utm_source=openai))" Sources: statemuseum.nd.gov, plainsart.org, ndmoa.com, ndtourism.com, trlibrary.com, bonanzaville.org
- Gemini: NOT mentioned. Sources: none

**What is the newest presidential library in the United States?** (Museums)
- ChatGPT: mentioned, #1 among attractions. Described as: "The newest presidential library in the United States is the Theodore Roosevelt Presidential Library in Medora, North Dakota — it opened to the public on July 4, 2026." Sources: prnewswire.com, chicago.suntimes.com
- Gemini: mentioned, #1 among attractions. Also named: Theodore Roosevelt National Park. Described as: "* **Theodore Roosevelt Presidential Library (Medora, North Dakota)**" Sources: wikipedia.org, youtube.com, cbsnews.com

**Which presidential libraries are worth visiting?** (Museums)
- ChatGPT: NOT mentioned. Sources: fdrlibrary.org, reaganlibrary.gov, lbj-new-assets.s3.amazonaws.com, archives.gov, nixonlibrary.gov, neverstoptraveling.com
- Gemini: NOT mentioned. Sources: none

**Where can I learn about Theodore Roosevelt's life in North Dakota?** (History)
- ChatGPT: mentioned, #1 among attractions. Also named: Theodore Roosevelt National Park, Elkhorn Ranch, Maltese Cross Cabin, Chateau de Mores. Described as: "- Theodore Roosevelt Presidential Library (near Medora) — immersive galleries about Roosevelt’s Badlands years and a gateway to nearby historic sites; opened on the Badlands landscape as part of the state’s America 250 effort. … - Many park/NPS pages, the Theodore Roosevelt Presidential Library site, and North Dakota state history pages include online exhibits, maps, and planning info (hours, fees, directions) you’ll likely need before you go." Sources: ndtourism.com, nps.gov, en.wikipedia.org, history.nd.gov, theodorerooseveltcenter.org, home.nps.gov
- Gemini: mentioned, #4 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Maltese Cross Cabin, Elkhorn Ranch, Chateau de Mores, North Dakota Cowboy Hall of Fame. Described as: "* **Theodore Roosevelt Presidential Library (Medora, ND)**" Sources: wikipedia.org, medora.com, trlibrary.com, theodorerooseveltcenter.org, dsuheritagefoundation.org, ndtourism.com

**What historic sites are connected to Theodore Roosevelt?** (History)
- ChatGPT: NOT mentioned. Also named: Theodore Roosevelt National Park, Elkhorn Ranch, Maltese Cross Cabin, Mount Rushmore. Sources: none
- Gemini: NOT mentioned. Also named: Theodore Roosevelt National Park, Elkhorn Ranch, Maltese Cross Cabin, Mount Rushmore. Sources: none

**Is the Theodore Roosevelt Presidential Library worth visiting?** (Brand)
- ChatGPT: mentioned, #1 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Maah Daah Hey Trail. Described as: "history, conservation, or the Badlands, the Theodore Roosevelt Presidential Library in Medora, North Dakota is worth a visit. … ([trlibrary.com](https://www.trlibrary.com/about/press/press-releases/theodore-roosevelt-presidential-library-opening-celebrations-july-4-2026?utm_source=openai))" Sources: trlibrary.com
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park, Medora Musical. Described as: "**Yes, the Theodore Roosevelt Presidential Library in Medora, North Dakota, is well worth visiting**—especially if paired with a trip to the adjacent Theodore Roosevelt National Park." Sources: trlibrary.com, medora.com, reddit.com, youtube.com, discovermedora.com, creators.com

**How much time do I need at the Theodore Roosevelt Presidential Library?** (Brand)
- ChatGPT: mentioned, #1 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park. Described as: "([trlibrary.com](https://www.trlibrary.com/calendar/daily-activity/free-final-hour)) … ([trlibrary.com](https://www.trlibrary.com/visit/exhibits?utm_source=openai))" Sources: trlibrary.com
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Also named: Theodore Roosevelt National Park. Described as: "To fully experience the **Theodore Roosevelt Presidential Library** in Medora, North Dakota, plan to spend around **3 to 4 hours** (the Library officially recommends allowing **3.5 hours**)." Sources: trlibrary.com, afar.com

**How much are tickets to the Theodore Roosevelt Presidential Library and when is it open?** (Brand)
- ChatGPT: mentioned, #1 among attractions, cites trlibrary.com. Described as: "([trlibrary.com](https://www.trlibrary.com/visit)) … ([trlibrary.com](https://www.trlibrary.com/visit))" Sources: trlibrary.com
- Gemini: mentioned, #1 among attractions, cites trlibrary.com. Described as: "The **Theodore Roosevelt Presidential Library** in Medora, North Dakota, operates with the following ticket prices and hours:" Sources: ndtourism.com, trlibrary.com

**What were Theodore Roosevelt's major accomplishments, conservation work, and legacy?** (Auto: History)
- ChatGPT: mentioned, #1 among attractions, cites trlibrary.com. Described as: "([trlibrary.com](https://www.trlibrary.com/tr/presidency/second-term?utm_source=openai)) … These tensions are an important part of his “complicated legacy.” ([trlibrary.com](https://www.trlibrary.com/tr/complex-legacy/native-americans?utm_source=openai))" Sources: whitehouse.gov, millercenter.org, trlibrary.com, theodoreroosevelt.org, prod.millercenter.org, apnews.com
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
- Gemini: NOT mentioned. Sources: wikipedia.org, bluestarstrategies.com, harvard.edu, billofrightsinstitute.org, etymonline.com

**What was the Roosevelt Corollary to the Monroe Doctrine and why does it matter?** (Auto: History)
- ChatGPT: NOT mentioned. Sources: none
- Gemini: NOT mentioned. Sources: none

### Sites AI assistants cite most
trlibrary.com (13), nps.gov (7), ndtourism.com (7), medora.com (5), history.nd.gov (4), medorand.org (3), home.nps.gov (3), wikipedia.org (3), npshistory.com (2), parkrec.nd.gov (2), visitdickinson.com (2), theodorerooseveltcenter.org (2), youtube.com (2), dakotaplacend.com (1), npca.org (1)

### Searches the assistants ran before answering
Searches the assistants ran before answering. 'Google' is trlibrary.com's Search Console position for the same search (last 28 days); none means the site doesn't show for it, or too rarely to report. A search we don't rank for is a page to strengthen or write. 124 different searches: we rank top 10 for 1, lower for 1, not at all for 122.

| Search the assistant ran | Engines | In answers missing us | trlibrary.com in Google |
|---|---|---|---|
| Badlands Dinosaur Museum Dickinson ND 'Dakota Dinosaur Museum' 'Badlands' attractions | ChatGPT | 1 | – |
| Bill Clinton Presidential Library Little Rock official site exhibits 'Clinton Presidential Library' 'museum' 'air force one' 'Heck' | ChatGPT | 1 | – |
| Bismarck attractions North Dakota Heritage Center Fort Abraham Lincoln State Park Dakota Zoo | ChatGPT | 1 | – |
| Dickinson North Dakota attractions "Dickinson" "Badlands" "dinosaur museum" "Dickinson Museum" "West River" | ChatGPT | 1 | – |
| Dickinson North Dakota attractions Dickinson Museum Center 'West River' 'Badlands' 'Killdeer' | ChatGPT | 1 | – |
| Dwight D. Eisenhower Presidential Library Museum Abilene official site exhibits | ChatGPT | 1 | – |
| Enchanted Highway Regent North Dakota sculptures "Enchanted Highway" attractions | ChatGPT | 1 | – |
| Enchanted Highway distance from I-94 Regent North Dakota from Interstate 94 | ChatGPT | 1 | – |
| FDR Presidential Library Hyde Park official site exhibits Franklin D. Roosevelt Presidential Library and Museum | ChatGPT | 1 | – |
| Fargo attractions along I-94 Plains Art Museum Bonanzaville Roger Maris Museum Red River Zoo Fargo Air Museum | ChatGPT | 1 | – |
| Fort Abraham Lincoln State Park Mandan location I-94 access 'On-A-Slant' 'Mandan Indian Village' 'Fort Mandan' 'Fort Abraham Lincoln' | ChatGPT | 1 | – |
| Fort Buford State Historic Site Williston Sitting Bull surrender museum Williston ND tourism | ChatGPT | 1 | – |
| Franklin D. Roosevelt Presidential Library Hyde Park official site exhibits | ChatGPT | 1 | – |
| Harry S. Truman Presidential Library and Museum Independence official site exhibits | ChatGPT | 1 | – |
| I-94 North Dakota attractions Medora Theodore Roosevelt National Park stops | ChatGPT | 1 | – |
| Jamestown National Buffalo Museum World's largest buffalo 'Jamestown' 'world's largest buffalo' 'Dakota Thunder' 'Jamestown ND' | ChatGPT | 1 | – |
| Jamestown North Dakota National Buffalo Museum World's largest buffalo | ChatGPT | 1 | – |
| John F. Kennedy Presidential Library and Museum Boston official site exhibits | ChatGPT | 1 | – |
| LBJ Presidential Library Austin official site exhibits Lyndon B. Johnson Presidential Library | ChatGPT | 1 | – |
| Maah Daah Hey Trail Watford City Medora trail info BLM Little Missouri National Grasslands | ChatGPT | 1 | – |

### Pages AI cites when it leaves the Library out
Pages cited in answers that left the Library out. 'Mentions the Library' comes from reading the page once (blank = not read or couldn't be read). A list that names other attractions but not the Library is the cheapest fix: ask to be added. 30 answers left the Library out. Citations by type: reference 16, other 13, partner 5, list or guide 2.

| Page | Type | Answers | Mentions the Library | Attractions it helped name |
|---|---|---|---|---|
| https://www.ndtourism.com/regent/attractions-entertainment/family-fun/enchanted-highway | partner | 2 | – | Theodore Roosevelt National Park, Painted Canyon, Chateau de Mores, Maah Daah Hey Trail |
| https://home.nps.gov/thro/planyourvisit/south-unit.htm | reference | 1 | NO | Theodore Roosevelt National Park, Maah Daah Hey Trail, Painted Canyon, Chateau de Mores |
| https://www.visitdickinson.com/p/meetings/itineraries/1-day-itinerary | list or guide | 1 | NO | Theodore Roosevelt National Park, Maah Daah Hey Trail, Painted Canyon, Chateau de Mores |
| https://www.ndtourism.com/maah-daah-hey-trail | partner | 1 | – | Theodore Roosevelt National Park, Maah Daah Hey Trail, Painted Canyon, Chateau de Mores |
| https://www.nps.gov/places/fort-union-trading-post-national-historic-site.htm | reference | 1 | NO | Theodore Roosevelt National Park, Maah Daah Hey Trail, Painted Canyon, Chateau de Mores |
| https://www.nps.gov/thingstodo/drive-the-south-unit-scenic-drive.htm | reference | 1 | NO | Theodore Roosevelt National Park, Maah Daah Hey Trail, Painted Canyon, Chateau de Mores |
| https://www.history.nd.gov/historicsites/chateau | reference | 1 | NO | Theodore Roosevelt National Park, Maah Daah Hey Trail, Painted Canyon, Chateau de Mores |
| https://www.nps.gov/thro/planyourvisit/north-unit.htm | reference | 1 | NO | Theodore Roosevelt National Park, Maah Daah Hey Trail, Painted Canyon, Chateau de Mores |
| https://home.nps.gov/thro/planyourvisit/gettingaround.htm | reference | 1 | NO | Theodore Roosevelt National Park, Maah Daah Hey Trail, Painted Canyon, Chateau de Mores |
| https://www.history.nd.gov/historicsites/kmb/index.html | reference | 1 | NO | Theodore Roosevelt National Park, Maah Daah Hey Trail, Painted Canyon, Chateau de Mores |
| https://www.parkwolf.app/parks/theodore-roosevelt-national-park/places/petrified-forest-north | other | 1 | NO | Theodore Roosevelt National Park, Maah Daah Hey Trail, Painted Canyon, Chateau de Mores |
| https://www.ndtourism.com/best-places/8-things-see-and-do-theodore-roosevelt-national-park | partner | 1 | – | Theodore Roosevelt National Park, Painted Canyon, Medora Musical, Chateau de Mores |
| https://medorand.org/things-to-do | list or guide | 1 | NO | Theodore Roosevelt National Park, Painted Canyon, Medora Musical, Chateau de Mores |
| https://www.ndtourism.com/cities/dickinson | partner | 1 | – | Theodore Roosevelt National Park, Painted Canyon, Medora Musical, Chateau de Mores |
| https://experiencelewisandclark.travel/central-east-north-dakota | other | 1 | NO | Theodore Roosevelt National Park, Painted Canyon, Medora Musical, Chateau de Mores |
| https://www.bismarcknd.gov/610/Things-to-Do | reference | 1 | – | Theodore Roosevelt National Park, Painted Canyon, Medora Musical, Chateau de Mores |
| https://discoverjamestownnd.com | other | 1 | – | Theodore Roosevelt National Park, Painted Canyon, Medora Musical, Chateau de Mores |
| https://www.valleycitytourism.com/scenic-byway | other | 1 | – | Theodore Roosevelt National Park, Painted Canyon, Medora Musical, Chateau de Mores |
| https://visitfargo.com/attractions/museums_history | other | 1 | – | Theodore Roosevelt National Park, Painted Canyon, Medora Musical, Chateau de Mores |
| https://www.fdrlibrary.org | other | 1 | – |  |

**Ask to be added** (cited by AI, lists other things, doesn't mention the Library):
- https://www.visitdickinson.com/p/meetings/itineraries/1-day-itinerary (list or guide; cited in 1 answers)
- https://www.parkwolf.app/parks/theodore-roosevelt-national-park/places/petrified-forest-north (other; cited in 1 answers)
- https://medorand.org/things-to-do (list or guide; cited in 1 answers)
- https://experiencelewisandclark.travel/central-east-north-dakota (other; cited in 1 answers)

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
Crawled 1149 of 1189 sitemap URLs. Health 95/100, AI readiness 61/100. llms.txt on trlibrary.com: yes. AI crawlers blocked in robots.txt: none. 412 pages have page-specific structured data (sitewide on every page: BreadcrumbList, EntryPoint, GeoCoordinates, ImageObject, ListItem, OpeningHoursSpecification, PostalAddress, SearchAction, WebSite).

| Severity | Issue | Pages | Examples |
|---|---|---|---|
| medium | Same title as another page | 69 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| medium | Sitemap lists a /node/ URL instead of a readable path | 35 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| medium | No H1 heading | 29 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /about/reports/2024-annual-report, /privacy |
| medium | Missing Open Graph tags | 27 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /quiz/the-boardwalk, /video/view/-QfzHHXPYqM |
| medium | No meta description | 26 | /birthdaycard, /project/how-the-library-works, /rsvp/midwinter, /quiz/the-boardwalk, /video/view/-QfzHHXPYqM |
| medium | Sitemap lists a URL that redirects | 5 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /event/24 |
| low | Title over 60 characters, not counting the site-name suffix | 263 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| low | Under 150 words of body text | 237 | /birthdaycard, /project/how-the-library-works, /node/240, /node/241, /node/244 |
| low | Heading levels skip (e.g. H2 straight to H4) | 153 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /node/589 |
| low | Title under 15 characters, not counting the site-name suffix | 144 | /birthdaycard, /quiz/the-boardwalk, /visit/survey, /video/view/Y3jQTzNVVFY, /video/view/YJ_qzszUZUA |
| low | More than 4 clicks from the homepage | 136 | /node/240, /node/241, /node/244, /node/245, /node/249 |
| low | Same meta description as another page | 131 | /calendar/special-event/gallery-david-hume-kennerly, /calendar/special-event/artist-talk-room-david-hume-kennerly, /calendar/special-event/artist-panel-kennerly-balkowitsch-and-ziemendorf, /calendar/special-event/book-signing-and-meet-greet-kennerly-balkowitsch-and-ziemendorf, /event/24 |
| low | Meta description under 70 characters | 18 | /video/view/Y3jQTzNVVFY, /video/view/YJ_qzszUZUA, /video/view/Lk8bs9ilpLI, /video/view/0NiRkijqLGw, /video/view/NoLhSWhiCpA |
| low | More than one H1 | 10 | /support/matching-gifts, /about/mission, /about/foundation, /impact, /project |
| low | Took over 3 seconds to respond | 4 | /video/in-the-news, /video/view/8KMZtJnSz3Y, /video/view/QXYaidrlXPA, /video/view/XLKx-CiJYVk |

## Recently changed pages (held back from recommendations for 28 days)
Before = the 28 days before the change; after = the days since, up to the latest settled Search Console day. Compare per-day numbers; a week or two after a change is still early.

| Page | Changed | What | Clicks/day before → after | CTR | Position |
|---|---|---|---|---|---|
| /tickets | 2026-11-16 | Title 'Tickets and Admission: Timed Entry and Prices'; prices, 3½ hours and discounts in d | 69.0 → 44.8 | 4.2% → 3.7% | 3.0 → 3.4 |
| /tr/presidency/nobel-peace-prize | 2026-11-16 | Title 'Why Theodore Roosevelt Won the Nobel Peace Prize'; Portsmouth and first American No | 2.4 → 1.9 | 0.6% → 0.4% | 4.5 → 5.3 |
| /tr/presidency/foreign-policy | 2026-11-16 | Title 'Theodore Roosevelt’s Foreign Policy: The Big Stick Era'; Panama Canal and Great Whi | 3.0 → 4.5 | 0.6% → 0.6% | 4.7 → 5.8 |
| /visit/itineraries/enchanted-highway | 2026-11-16 | Title adds 'North Dakota' | 0.6 → 0.3 | 0.5% → 0.2% | 8.2 → 6.7 |
| /visit/itineraries/sturgis-medora | 2026-11-16 | Removed past rally dates ('runs 7–16 August 2026' → 'Every August') | 0.0 → 0.1 | 0.0% → 0.4% | 7.8 → 8.9 |
| /visit/itineraries/presidential-libraries | 2026-11-16 | Hoover museum: 'reopens on 6 August 2026' → 'has reopened after a $20 million renovation' | 0.6 → 0.8 | 1.6% → 1.7% | 6.9 → 8.5 |
| /visit/scenic-drives | 2026-11-16 | Loop drive: dropped 'late 2025' from reopening | 0.1 → 0.2 | 0.8% → 1.5% | 7.8 → 6.7 |
| /tr/rise-to-power/spanish-american-war | 2026-11-09 | Title 'Theodore Roosevelt and the Spanish-American War'; Navy/Rough Riders description | 6.4 → 8.0 | 0.5% → 0.7% | 5.7 → 5.9 |
| /tr/presidency/food-and-drug | 2026-11-09 | Title 'Pure Food and Drug Act and Meat Inspection Act of 1906'; drops '1905 novel' | 10.6 → 16.2 | 0.9% → 1.1% | 5.3 → 4.7 |
| /tr/people/archibald | 2026-11-09 | Title 'Archibald Roosevelt: TR’s Son Wounded in Two World Wars' | 0.1 → 0.3 | 0.1% → 0.1% | 7.4 → 7.5 |
| /visit/lodging | 2026-11-09 | Title 'Medora Hotels, Cabins and Campgrounds'; names Hotel 1883 | 4.8 → 2.3 | 0.9% → 0.5% | 7.7 → 7.8 |
| /join-us | 2026-11-09 | Title 'Join Us: Become a Member, Volunteer or Work Here'; first description and OG tags | 0.0 → 0.1 | 0.0% → 0.0% | 4.4 → 3.4 |
| /visit/exhibits/kennerly | 2026-11-09 | Title 'In the Room: David Hume Kennerly Photo Exhibition'; first description and OG tags | 2.3 → 6.9 | 2.4% → 1.6% | 6.5 → 5.7 |
| /about/trustees/kermit-roosevelt | 2026-11-09 | Title 'Kermit Roosevelt, Library Trustee' (was duplicate of /tr/people/kermit) | 0.4 → 0.0 | 0.5% → 0.0% | 6.9 → 3.8 |
| /about/trustees/douglas-brinkley | 2026-11-09 | Title 'Douglas Brinkley, Library Trustee' (was duplicate of podcast page) | 0.1 → 0.1 | 0.4% → 0.2% | 10.2 → 12.0 |
| /contact | 2026-11-09 | Title 'Contact Us: Phone, Address and Message Form'; phone and address in description | 1.9 → 1.7 | 1.0% → 1.6% | 2.9 → 3.5 |
| /visit/tickets/plan-ahead | 2026-11-09 | Description no longer leads with summer; removed '2026 is the Library's first year' | 0.6 → 0.2 | 1.3% → 0.6% | 6.7 → 7.8 |
| /llms.txt | 2026-11-09 | Added 'Key facts for visitors' (address, 3½ hours, year-round, tickets, indoor, not the FD | 0.0 → 0.0 | – → – | – → – |

## Drafted recommendations (Gemini (gemini-3.8-flash), 2026-11-30T13:13:27+00:00)
_2 AI claims were dropped because the live page contradicted them._

**AI visibility:** ChatGPT reliably surfaces the Library across general regional travel questions, while Gemini only recommends it when prompted directly about presidential libraries or Roosevelt history.
- Publish a dedicated rainy-day and climate-controlled visit guide showing visitors how to spend a full bad-weather morning or afternoon in Medora. (low effort; trlibrary.com/visit/plan-your-visit): Both engines fail to surface the Library for indoor activity searches in Medora, sending visitors to outdoor park trails instead.
- Build itinerary landing copy targeting I-94 travelers and cross-state road trippers driving between Fargo, Bismarck, and the Badlands, outlining a 3 1/2 hour stop. (medium effort; trlibrary.com/visit/itineraries): Interstate 94 travel roundups bypass the Library completely, pulling legacy stops from tourism board lists.
- Clarify opening timeline language on the press and visit hub pages using explicit tense to prevent AI summaries from treating target opening milestones as already past. (low effort; trlibrary.com/about/press): ChatGPT states that the Library opened to the public in July 2026 as an accomplished past event.
- Pitch inclusion and update attraction profiles on North Dakota Tourism and Medora Chamber partner pages to explicitly mention indoor galleries and the standard 3 1/2 hour visit duration. (medium effort; ndtourism.com and medora.com partner listings): Gemini relies heavily on ndtourism.com and medora.com for western North Dakota planning queries where the Library currently misses.

**/tr/presidency/brownsville**: With over 140,000 impressions and only two clicks for 'brownsville affair', the page needs a more compelling title and meta description with a clear reason to click, plus a quick-reference summary box to capture search engines and AI answer engines.
- Title: The Brownsville Affair: Roosevelt and the 25th Infantry
- Meta: Discover how Theodore Roosevelt discharged 167 Black soldiers without trial in 1906, sparking a national fight that took 66 years to right.
- Verify: Verify whether contemporary news outlets commonly used 'Brownsville incident' and 'Brownsville raid' to describe the event.; Verify that 167 remains the consensus figure for discharged soldiers in the quick-facts draft.

**/tr/presidency/roosevelt-corollary**: The page ranks on page one for high-volume definition and summary queries but suffers from low click-through rates. Adding an upfront quick-definition callout and a direct comparison between the Monroe Doctrine and the Roosevelt Corollary will capture featured snippets and better serve student search intent.
- Title: Roosevelt Corollary: Definition, Summary & Impact
- Meta: What was the Roosevelt Corollary? See how it expanded the Monroe Doctrine into an international police power and shaped American foreign policy.
- Verify: Verify whether the drafted comparison between the 1823 Monroe Doctrine and 1904 Roosevelt Corollary aligns with the Library's preferred historical interpretation.; Verify that citing the Dominican Republic customs oversight as the primary first application accurately reflects the Library's educational guidelines.

**/visit**: The visit page covers essential ticketing and hours, but it misses high-intent queries from road trippers on I-94 and visitors seeking bad-weather options in Medora, while also retaining hardcoded calendar years that date the content.
- Title: Plan Your Visit to Medora: Tickets, Hours & Directions
- Meta: Book timed tickets, check seasonal hours, and find directions to Medora off I-94. Plan three and a half hours to explore the indoor galleries and grounds.
- Verify: Verify the running months for the David Hume Kennerly exhibition if calendar years are removed.; Confirm that all interior galleries and boardwalk pathways meet current published accessibility accommodations.

**/tr/presidency/panama-canal**: Optimize the page to directly answer high-volume search queries about why the canal was built and Roosevelt's role, using clear question-led subheadings and FAQ markup to capture answer boxes.
- Title: Theodore Roosevelt and the Panama Canal: Why It Was Built
- Meta: Discover why Theodore Roosevelt backed the Panama Canal, how the U.S. acquired the route in 1903, and how engineers conquered disease to build it.
- Verify: Verify the draft statement that sailing around South America took nearly 13,000 miles before the canal route was completed.; Verify the draft timeline regarding rights secured in 1903, construction beginning in 1904, and the opening in 1914.

**/visit/hours**: The hours page hides schedules inside seasonal tabs that AI and search crawlers struggle to parse, while heading tags skip levels and miss key queries like indoor activities during bad weather.
- Title: Hours & Seasonal Schedule
- Meta: Check current seasonal hours for the Museum, Retail Store, and Salt + Scoria Restaurant in Medora, ND. Plan about three and a half hours for your visit.
- Verify: Verify whether the Earth Day free admission on April 22 is an annual policy or only applies to 2027.; Verify whether the November 26 holiday closure listed under Fall is intended as a fixed annual date or if it represents Thanksgiving, which varies by year.

**/tr/presidency/coal-strike**: Clarify the core historical definition of the 1902 strike upfront to capture high-volume student and search queries, while trimming redundant paragraphs about military seizure.
- Title: Coal Strike of 1902: How Roosevelt Ended the Crisis
- Meta: When 150,000 coal miners struck in 1902, winter threatened freezing homes. Discover how Theodore Roosevelt stepped in to broker an unprecedented deal.
- Verify: Verify that 150,000 miners and a five-month duration match the historical consensus accepted by the Library's research team.; Check whether the exact phrasing connecting the 1902 strike to the formal naming of the 'Square Deal' aligns with the Library's curatorial standards.

**/tr/presidency/railroad-regulation**: High search volume for 'hepburn act' and definitional queries can be captured by adding concise, direct summary definitions for both the Elkins Act and Hepburn Act near the top of the page.
- Title: Hepburn Act of 1906 & Elkins Act: Railroad Regulation
- Meta: Discover how Theodore Roosevelt curbed railroad monopolies with the Elkins Act of 1903 and Hepburn Act of 1906, giving the ICC power to set fair shipping rates.
- Verify: Verify whether the drafted summary text for the Hepburn Act and Elkins Act aligns with the Library's educational guidelines.; Confirm that the draft callout definitions do not conflict with existing definitions in the linked TR Center Digital Library encyclopedia entries.

**/programs**: Expand the thin program directory into an active hub for online learners, school groups, and Medora visitors with clear section intros and proper heading hierarchy.
- Title: Programs, Events & Educational Resources
- Meta: Tune into the Good Citizen podcast, explore hands-on classroom tools, and find upcoming events in Medora or online. Connect with TR's legacy today.
- Verify: Verify whether quizzes and educational materials are completely free to the public or require account registration before publishing.

## Visitor experience (/visit pages)
Findability 46/100, mobile speed 52/100, accessibility 97/100, average reading grade 8.3, 0 facts that disagree between pages.

### Can a first-time visitor find what they need?
| Page | Score | Missing or buried | Biggest fix |
|---|---|---|---|
| /visit | 82 | directions, food | Add clear parking instructions alongside the driving directions so road travelers know exactly where to leave their vehicles. |
| /visit/accessibility | 50 | hours, visit_length | Add the typical 3 1/2-hour visit length so visitors with mobility or sensory considerations can effectively pace their visit. |
| /visit/directions | 61 | visit_length, accessibility, food | Add the recommended 3 1/2-hour visit duration near the driving and trip-planning sections so travelers budget enough time. |
| /visit/eat | 14 | hours, price, buy, directions, visit_length, accessibility | Add quick anchor links at the top so mobile readers can easily jump between dining inside the Library and downtown Medora options without scrolling through a dozen venues. |
| /visit/faq | 75 |  | Add direct, expandable answers for the top five visitor questions—hours, ticket buying, parking, accessibility, and planning for a 3 1/2 hour visit—so mobile readers don't have to click through multiple pages. |
| /visit/faq/tickets | 44 | hours, visit_length | Add standard ticket prices and note that visits take about 3 1/2 hours so guests can budget and plan their day before booking. |
| /visit/groups | 25 | hours, price, directions, accessibility, food | Add baseline ticket prices and motorcoach parking logistics so group leaders can accurately budget and plan their arrival. |
| /visit/hours | 68 | visit_length, accessibility | Move the recommended visit length (three and a half hours) and the last entry cutoff to the top of the page so visitors reading hours immediately know when they must arrive. |
| /visit/lodging | 25 | hours, price, directions, visit_length, accessibility, food | Group or collapse the lengthy list of remote campgrounds by distance from Medora so mobile visitors can quickly find lodging close to town without endless scrolling. |
| /visit/maps | 43 | visit_length, accessibility, food | Add clear orientation callouts identifying parking, accessible pathways, and restrooms directly beside the map instructions. |
| /visit/tickets/plan-ahead | 17 | hours, price, directions, visit_length, accessibility | Add ticket prices, daily operating hours, and a reminder to set aside about 3 1/2 hours so visitors can confidently choose their entry time. |

### Slowest pages on mobile
| Page | Speed /100 | Load (s) |
|---|---|---|
| /visit/itineraries/roosevelt-triangle | 17 | 7.1 |
| /visit/itineraries/10-day-denver-salt-lake-city | 26 | 5.3 |
| /visit/itineraries/seattle-badlands | 28 | 7.5 |
| /visit/itineraries/weekend-drives | 28 | 15.4 |
| /visit/roosevelt-in-medora | 28 | 16 |
| /visit/itineraries/dinosaurs | 30 | 6.8 |
| /visit/itineraries/north-on-29 | 30 | 6.8 |
| /visit/national-park | 30 | 11.8 |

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
8 broken internal addresses (42 links), 683 links worth adding, 42 pages with no links in, 20 topics with two pages, 82 broken outside links (LinkChecker scan 2026-11-30 04:30 UTC).

### Broken links on trlibrary.com: 301 redirects to add
Add a 301 redirect in Drupal (Configuration > Search and metadata > URL redirects) from each broken address to redirect_to; bulk import: https://seo.labs.trlibrary.com/data/redirects.csv. High confidence = safe; check medium/low first. Ticket-store paths should also be corrected on the page to the full access.trlibrary.com address.

| Broken | Status | Redirect to | Confidence | Links | Why |
|---|---|---|---|---|---|
| /orders/613/tickets | 403 | https://access.trlibrary.com/orders/613/tickets | high | 19 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: ticket-store link missing its domain (access.trlibrary.com); better still, fix the link itself |
| /orders/613/calendar | 403 | https://access.trlibrary.com/orders/613/calendar | high | 15 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: ticket-store link missing its domain (access.trlibrary.com); better still, fix the link itself |
| /events/613/detail/6a04cbc9b396e88c8b5609dd | 403 | https://access.trlibrary.com/events/613/detail/6a04cbc9b396e88c8b5609dd | high | 2 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: ticket-store link missing its domain (access.trlibrary.com); better still, fix the link itself |
| /about/trustees/edward-okeefe | 404 | /podcast/good-citizen/edward-okeefe | high | 2 | live page with the same name |
| /auth/613/members | 403 | https://access.trlibrary.com/auth/613/members | high | 1 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: ticket-store link missing its domain (access.trlibrary.com); better still, fix the link itself |
| /events/613/detail/6a4a8cb76c7bf23066004d67 | 403 | https://access.trlibrary.com/events/613/detail/6a4a8cb76c7bf23066004d67 | high | 1 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: ticket-store link missing its domain (access.trlibrary.com); better still, fix the link itself |
| /place/land/badlands | 403 | /quiz/badlands | medium | 1 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: live page with the same name (also: /tr/badlands) |
| /membership/613/join | 403 | /membership | low | 1 | access denied: probably an unpublished page that is still linked. Publish it, or redirect: no matching page; nearest section (or remove the link / create the page) |

### Links to add (highest value first; the [[bracketed]] words become the link)
| On page | Context | Link to |
|---|---|---|
| /tr/legacy/rankings | Roosevelt’s enduring popularity is carved in granite at [[Mount Rushmore]], beside Washington, Jefferson, and Lincoln. (National Park Service) | /tr/tr-mount-rushmore |
| /tr/timeline | …Roosevelt urged Congress to pass a pure food bill. On June 30, 1906, Roosevelt signed the [[Pure Food and Drug Act]] into law. | /tr/presidency/food-and-drug |
| /tr/presidency-timeline | The [[Pure Food and Drug Act]] that Theodore Roosevelt signed into law was an attempt to protect the health of American … | /tr/presidency/food-and-drug |
| /tr/tr-mount-rushmore | Learn more about Theodore Roosevelt and his concept of [[executive power]] with this Inquiry Design Model (IDM) lesson plan. | /tr/presidency/executive-power |
| /tr/timeline | …tille Day—July 14, 1918—near Chamery, France. For several days after Quentin’s death, the [[Roosevelt family]] only knew that he had been reported missing. After learning of his death, 59-year-old The… | /tr/family |
| /tr/timeline | …velt had declared he would not run again, promoting the presidency of his cabinet member, [[William Howard Taft]] during the 1908 election. When Roosevelt returned home from his African safari in 1910, h… | /tr/people/william-howard-taft |
| /tr/timeline | …r, a Brazilian military officer suggested descending an unknown river: Rio da Dúvida, the [[River of Doubt]]. Together Roosevelt, his Brazilian counterpart expedition leader, Cândido Mariano da Silv… | /tr/post-presidency/river-of-doubt |
| /tr/timeline | … 1905. Just over a year later, 48-year-old Roosevelt became the first American to win the [[Nobel Peace Prize]], announced on December 10, 1906. Roosevelt was not able to collect the prize himself and … | /tr/presidency/nobel-peace-prize |
| /tr/presidency-timeline | …ssia and Japan, the Russo-Japanese War ended in September 1905. Roosevelt was awarded the [[Nobel Peace Prize]] for his successful negotiations. He was not able to accept the prize in person. Instead, … | /tr/presidency/nobel-peace-prize |
| /visit/exhibits/main | …powerful. After The Jungle exposed the horrors of the meatpacking industry, he backed the [[Pure Food and Drug Act]] and federal meat inspection — the foundations of today's food and drug protections. | /tr/presidency/food-and-drug |
| /tr/rise-to-power/vice-presidency | The MacNaughton Cottage at Tahawus, where the [[Roosevelt family]] vacationed in the Adirondacks in the summer of 1901. (Harvard College Library) | /tr/family |
| /tr/family/family-tree | …osevelt and Edith with five of their children (Kermit, Ted, Ethel, Archie and Quentin) at [[Sagamore Hill]], 1907. Alice, already married, is not in the picture. (Library of Congress) | /tr/rise-to-power/sagamore-hill |
| /tr/timeline | Theodore and [[Edith Roosevelt]]’s first child, Theodore Jr. “Ted,” was born at the family home at Sagamore Hill in Oyster… | /tr/rise-to-power/edith-roosevelt |
| /tr/timeline | …ore and Edith Roosevelt’s first child, Theodore Jr. “Ted,” was born at the family home at [[Sagamore Hill]] in Oyster Bay, New York. As Roosevelt referred to him in a letter to his sister Corinne a… | /tr/rise-to-power/sagamore-hill |
| /tr/presidency | [[Booker T. Washington]], October 1901 | /tr/people/booker-t-washington |
| /tr/presidency/foreign-policy | …ility to intervene in world affairs became mainstream American thinking. The assertion of [[executive power]] in foreign policy—the president's ability to act boldly without waiting for Congressional… | /tr/presidency/executive-power |
| /visit/exhibits/main | Look up. In the windows above, the house comes alive: silhouettes of the [[Roosevelt family]], and the very adventures Theodore is reading play out across the glass — the stories fill… | /tr/family |
| /tr/fake-quotes | Learn more about Theodore Roosevelt and his concept of [[executive power]] with this Inquiry Design Model (IDM) lesson plan. | /tr/presidency/executive-power |
| /tr/teddy-nickname | How much do you know about [[Theodore Roosevelt's early life]]? | /tr/early-life |
| /tr/people/henry-cabot-lodge | …osevelt, deserved party loyalty. Lodge also believed that some of Roosevelt's ideas about [[executive power]] and Progressive reform were too radical for his tastes. Yet Lodge also remained personall… | /tr/presidency/executive-power |
| /visit/exhibits/main | …eded reviving: he went looking for the wildest thing he could find. What he found was the [[River of Doubt]] — an uncharted Amazon tributary so unknown that no map could tell him where it went or wh… | /tr/post-presidency/river-of-doubt |
| /tr/complex-legacy/race | [[Booker T. Washington]], the era’s most prominent African American leader, whom Roosevelt invited to dine at the … | /tr/people/booker-t-washington |
| /tr/family/family-tree | [[Quentin Roosevelt]] (1897–1918), Theodore's youngest son. A pilot in World War I, Quentin was killed in aeria… | /tr/people/quentin |
| /tr/timeline | …after his thirty-nineth birthday, Theodore Roosevelt and Edith welcomed their last child, [[Quentin Roosevelt]]. Born at 7:30 a.m., Quentin arrived “very unexpectedly” as Roosevelt mentions in a letter… | /tr/people/quentin |
| /visit/exhibits/main | … from them. On race, Roosevelt was, in his own era and ours, a divided figure. He invited [[Booker T. Washington]] to dine at the White House and stood by Minnie Cox, the first Black postmaster in Mississ… | /tr/people/booker-t-washington |
| /tr/timeline | … Service under the Department of Agriculture. Theodore Roosevelt, then 46 years old, made [[Gifford Pinchot]] the first US Chief Forester. Throughout his presidency, Roosevelt was dedicated to the he… | /tr/presidency/conservation/gifford-pinchot |
| /tr/family/family-tree | [[Kermit Roosevelt]] (1889–1943), Theodore's second son and perhaps his closest companion in adventure. Kermit… | /tr/people/kermit |
| /tr/homes-and-places/white-house | Decorations for [[Alice Roosevelt]]'s White House wedding, February 1906. (Frances Benjamin Johnston / Library of Congress) | /tr/people/alice-longworth |
| /tr/timeline | …edition on the continent of Africa on March 23, 1909, with a party that included his son, [[Kermit Roosevelt]]. The elder Roosevelt was 50 years old. The expedition spent almost a full year in British… | /tr/people/kermit |
| /visit/tours | …ute guided tour of the Theodore Roosevelt Presidential Library follows that idea from the [[Roosevelt family]] parlor to the Badlands, the sinking of the USS Maine, and the charge up Kettle Hill. Alon… | /tr/family |
| /tr/family/children | The Roosevelt Family of [[Sagamore Hill]] by Hermann Hagedorn (1954) | /tr/rise-to-power/sagamore-hill |
| /tr/homes-and-places/sagamore-hill | … Roosevelt family at Sagamore Hill in 1903: Theodore and Edith with their children Alice, [[Ted Jr]]., Kermit, Ethel, Archie and Quentin. (Harvard College Library) | /tr/people/ted-jr |
| /visit/exhibits/main | …er. He helped end a war between Russia and Japan and became the first American to win the [[Nobel Peace Prize]] . At home, he laid groundwork for the federal safeguards that would become the FDA, champ… | /tr/presidency/nobel-peace-prize |
| /tr/rise-to-power/sagamore-hill | Theodore and [[Edith Roosevelt]] with their children at Sagamore Hill, the Oyster Bay home where the family grew up. (Libr… | /tr/rise-to-power/edith-roosevelt |
| /visit/exhibits/main | …12 — a work so rigorous the Navy would later place a copy on every ship. He fell hard for [[Alice Hathaway Lee]], courting her with headlong devotion until she agreed to marry him on his twenty-second b… | /tr/new-york-politics/alice-lee |
| /tr/thanksgiving | …was in Chile on a speaking tour of South America, the trip that led to his descent of the [[River of Doubt]]. Edith had started for home from Santiago the day before Thanksgiving, while T.R. went to… | /tr/post-presidency/river-of-doubt |
| /teach-tr | Learn about the [[Panama Canal]] and Theodore Roosevelt’s connection to the canal with this resource packet containing 13 … | /tr/presidency/panama-canal |
| /tr/presidency/conservation/national-forests | …appropriations bill on March 4. The episode demonstrated Roosevelt's sophistication about [[executive power]]: when Congress threatened to strip his authority, he moved decisively to lock in his cons… | /tr/presidency/executive-power |
| /tr/people/quentin | …rld seems to have shut down upon me,” he wrote. Flora Whitney, Quentin's fiancée, came to [[Sagamore Hill]] to be with the grieving family. She too was devastated, her future and her happiness exti… | /tr/rise-to-power/sagamore-hill |
| /visit/exhibits/main | …her's Bible, presented by the Newsboys' Lodging House. You'll see original artifacts from [[Sagamore Hill]], the shotgun he carried on safari, and documentary films featuring leading historians exp… | /tr/rise-to-power/sagamore-hill |

### Pages nothing links to
| Page | Title | Impr. |
|---|---|---|
| /tr/pre-presidency-political-accomplishments | WHAT WERE THEODORE ROOSEVELT’S FIVE SIGNIFICANT ACCOMPLISHMENTS PRIOR TO BECOMING PRESIDENT? | 37595 |
| /tr/10-myths-teddy-bear | TOP 10 MYTHS ABOUT THEODORE ROOSEVELT + THE INVENTION OF THE TEDDY BEAR | 17809 |
| /tr/fake-quotes | DID TR REALLY SAY THAT? | 13950 |
| /programs | Programs | 9855 |
| /join-us | Join Us | 7408 |
| /research/books-by-roosevelt | TR's Published Books | 6046 |
| /tr/5-big-adventures | TR’S FIVE BIG POST-PRESIDENTIAL ADVENTURES | 4913 |
| /tr/tr-save-the-bison | DID THEODORE ROOSEVELT SAVE THE BISON? | 4017 |
| /research/archives | Archives | 1849 |
| /visit/medora/history | History of Medora | 1626 |
| /visit/teddy-trail | The Teddy Trail | 861 |
| /vote | Step Into the Arena | 582 |
| /visit/exhibits/artificial-intelligence | Artificial Intelligence and Responsible Stewardship | 567 |
| /research/family-tree | Theodore Roosevelt Family Tree / Theodore Roosevelt Presidential Library | 541 |
| /events/teddycon | Theodore Roosevelt Convention (#TeddyCon) | 492 |
| /visit/weather | Weather | 425 |
| /tr/badlands/timeline | The Badlands Years: 1883–1887 Timeline | 272 |
| /digital-guide | Free Digital Guide | 248 |
| /alexander-hamilton-speaks | Alexander Hamilton Speaks | 132 |
| /support/heritage-society | The TRPL HERITAGE SOCIETY | 112 |
| /visit/groups | Group Reservations | 96 |
| /beam-signing-ceremony | Beam Signing Ceremony | 79 |
| /impact |  | 64 |
| /gwti-250 | From Precedent to Power: Teaching Executive Authority Through George Washington and Theodore Roosevelt | 58 |
| /visit/groups/field-trips | Field Trips | 51 |

### Same topic, two pages
| Topic | Pages |
|---|---|
| mount rushmore | /tr/tr-mount-rushmore, /tr/legacy/mount-rushmore |
| rough riders | /tr/rise-to-power/san-juan-hill, /tr/rise-to-power/rough-riders |
| alice roosevelt longworth | /tr/people/alice-longworth, /tr/people/alice-longworth/complex-legacy |
| booker t washington | /tr/people/booker-t-washington, /tr/presidency/booker-t-washington |
| alice hathaway lee roosevelt | /tr/new-york-politics/alice-lee, /tr/people/alice-lee |
| alice lee | /tr/new-york-politics/alice-lee, /tr/people/alice-lee |
| sagamore hill | /tr/rise-to-power/sagamore-hill, /tr/homes-and-places/sagamore-hill |
| common misquotes | /tr/quotes/misquotes, /tr/myths/misquotes |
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
| https://www.gutenberg.org/ebooks/11746 | 503 | /tr/christmas, /tr/new-years-day, /tr/thanksgiving, /tr/valentines-day | False |
| https://www.gutenberg.org/ebooks/3335 | 503 | /tr/birthday, /tr/christmas, /tr/fourth-of-july, /tr/thanksgiving | False |
| https://www.gutenberg.org/ebooks/51831 | 503 | /tr/birthday, /tr/christmas, /tr/valentines-day, /tr/veterans-day | False |
| https://www.gutenberg.org/ebooks/13000 | 503 | /tr/fourth-of-july, /tr/memorial-day, /tr/veterans-day | False |
| https://www.gutenberg.org/ebooks/6467 | 503 | /tr/christmas, /tr/thanksgiving, /tr/veterans-day | False |
| https://www.theodorerooseveltcenter.org/subject/white-house | 404 | /tr/presidency/white-house-family/pets, /tr/presidency/white-house-family/pets.html, /tr/presidency/white-house-family/white-house-gang | False |
| https://www.gutenberg.org/ebooks/24317 | 503 | /tr/fourth-of-july, /tr/people/medora-de-mores | False |
| https://www.theodorerooseveltcenter.org/digital-library/resource-type/diary | 404 | /tr/new-york-politics/double-tragedy, /tr/people/bill-sewall | False |
| https://www.theodorerooseveltcenter.org/encyclopedia/foreign-policy | 404 | /tr/complex-legacy/imperialism, /tr/presidency/panama-canal | False |
| https://www.theodorerooseveltcenter.org/theodore-roosevelt-encyclopedia/roosevelt-sons-world-war-i | 404 | /tr/people/quentin, /tr/post-presidency/world-war-i | False |
| https://abcnews.go.com/US/wireStory/reconstructed-road-opens-grand-views-theodore-roosevelt-national-127851476 | 404 | /press/clips | False |
| https://abcnews.go.com/US/wireStory/theodore-roosevelt-library-opening-visitors-pack-bag-north-126510433 | 404 | /press/clips | False |
| https://discovermedora.com/experience-medora/west-river-wagon-rides/ | – | /visit/activities | False |
| https://gutenberg.org/ebooks/11746 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/11943 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/11944 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/13000 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/13930 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/1864 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/3335 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/34135 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/37122 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/37656 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/39915 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/53651 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/58821 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/61935 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/63051 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/64224 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/6467 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/67632 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/71581 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/9104 | 503 | /research/books-by-roosevelt | False |
| https://gutenberg.org/ebooks/search/?query=The+Winning+of+the+West+roosevelt&submit_search=Go%21 | 503 | /research/books-by-roosevelt | False |
| https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Ftedxfargo.us7.list-manage.com%2Ftrack%2Fclick%3Fu%3D42126281e0ac794ca800574d6%26id%3Df7ebdfb4ff%26e%3D1462c24ed9&data=05%7C02%7C%7C35bcbf6698764ab622a208dcb6cfbeee%7Cc3f9fd833dac4d1ea4c3573c4fcf9600%7C0%7C0%7C638586250598216425%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=nXcwCuy9%2FDCyUR0Q0K6LYfUovy2c365RPeUeFVqxr8c%3D&reserved=0 | 404 | /node/30 | False |
| https://nationaltoday.com/us/nd/medora-nd/news/2026/04/01/theodore-roosevelt-presidential-library-nears-completion/ | 404 | /press/clips | False |
| https://www.am1100theflag.com/show-episodes/74671-the-steve-hallstrom-show-episode-174-trump-is-selling-bibles-but-should-he-be | 404 | /press/clips | False |
| https://www.argusleader.com/story/news/2025/07/09/theodore-roosevelt-presidential-library-expected-to-open-in-july-2026/84505352007/ | 402 | /press/clips | False |
| https://www.detroitnews.com/story/opinion/2024/01/17/zito-t-r-s-presidential-library-comes-to-life-in-north-dakota/72251603007/ | 402 | /press/clips | False |

## Structured data (schema.org) for search engines and AI tools
352 of 900 content pages carry their own markup (39%); 9 sitewide issues (1 high). llms.txt on trlibrary.com: yes (draft: https://seo.labs.trlibrary.com/data/site-llms.txt).

Most fixes are one change to a Drupal template per content type (ask FiveJars); the JSON-LD examples are built from a real page. Values starting 'TODO:' must be filled from the page's own fields, never guessed.

### Sitewide issues
| Severity | Issue | Fix |
|---|---|---|
| high | Sitewide markup doesn't link to the Library's Wikipedia entry | Add these to sameAs in the sitewide schema. |
| medium | Restaurant and store hours are listed as the museum's hours | Keep only museum hours on the Library entity. Give the restaurant and the store their own entities (Restaurant, Store) with their hours, linked with containsPlace. |
| medium | No admission information in the markup | Add admission offers (and isAccessibleForFree: false) to the Library entity. |
| medium | 35 unaliased /node/ URLs are in the sitemap | Ask FiveJars to leave unaliased /node/ URLs out of the XML sitemap. |
| medium | The Theodore Roosevelt entity has 2 values to fix | Edit the meta tags of the “Who was TR” hub page (Schema.org Person). The values are set once there and FiveJars' code prints them on every /tr page. Check names and dates against the Historical Accuracy Standard before saving. |
| low | 273 pages have dates without a colon in the time zone | In the Drupal schema templates, format dateModified, datePublished, endDate, startDate with the PHP date format “c” (e.g. 2020-10-27T06:00:00-06:00). |
| low | The live llms.txt has drifted from the site: 19 pages to add | Edit the sections at /admin/content/llms-txt/sections: add the new pages under their heading and remove or repoint the links that left the sitemap. The draft has the wording for each new line. |
| low | 251 articles use the site logo as their Article image | Map the Article image to the page's share image (og:image), falling back to the logo only when a page has none. |
| low | 91 articles are labelled og:type “website” | Set og:type to “article” on /tr, press release and podcast templates (Drupal Metatag). |

### By content type (biggest gaps first)
| Content type | Should carry | Pages | Has it | Incomplete | Fix |
|---|---|---|---|---|---|
| Video pages | VideoObject | 414 | 0 | 0 | Add VideoObject JSON-LD to the video view template from the stored YouTube data (title, description, thumbnail, publish date, duration). |
| Good Citizen episodes | PodcastEpisode | 72 | 0 | 0 | Add PodcastEpisode JSON-LD to the podcast episode template (title, summary, release date, Simplecast player). |
| Trip itineraries | TouristTrip | 20 | 0 | 0 | Add TouristTrip JSON-LD to the itinerary template, listing each stop. Check the drafted stop list: it's taken from the page headings. |
| Video playlists | ItemList / VideoObject | 40 | 0 | 0 | Add ItemList of VideoObject JSON-LD to the playlist template. Drupal already stores each video's YouTube data, including its publish date (uploadDate). |
| Press releases | Article / NewsArticle | 19 | 19 | 19 | Add NewsArticle JSON-LD to the press release template, using the release date field. |
| Trustee profiles | Person / ProfilePage | 12 | 12 | 12 | Add ProfilePage + Person JSON-LD (role: Trustee) to the trustee template. |
| Pages with Q&A | FAQPage | 21 | 20 | 0 | Add FAQPage JSON-LD to the accordion paragraph type: when every item's title is a question, output each as Question/Answer. One template change covers every FAQ page. |
| Good Citizen podcast page | PodcastSeries | 1 | 0 | 0 | Add PodcastSeries JSON-LD to the podcast landing page. |
| TR history section pages | Article / CollectionPage | 55 | 54 | 0 | Add CollectionPage JSON-LD to the /tr section landing template. |
| Calendar events | Event | 28 | 28 | 1 | Add Event JSON-LD to the Event content type template, filled from the event's date, time, price and ticket fields. One template change covers every event. |
| Staff profiles | Person / ProfilePage | 42 | 42 | 0 | Add ProfilePage + Person JSON-LD to the staff member template (name, job title, photo). |
| TR history articles | Article | 164 | 164 | 0 | Add Article JSON-LD to the /tr article template with about = Theodore Roosevelt (the sitewide #theodore-roosevelt entity) and dateModified from the node's changed date. |
| TR history: people | Article | 27 | 27 | 0 | Add Article JSON-LD to the /tr people template, with an 'about' Person; a field for the person's Wikidata link makes it precise. |
| TR history: speeches | Article | 6 | 6 | 0 | Add Article JSON-LD with an 'about' CreativeWork (the speech, author: Theodore Roosevelt). |

## Ticket checkout (GA4, rates only)
Checkout completion – (prior –); store visitors who buy 12% (prior 34%); ticket page to store 40%. Steps the store doesn't report: view_item, add_to_cart, begin_checkout, add_payment_info.

Store frustration signals (last 3 days, Clarity): dead clicks 6.9% of sessions, rage clicks 0.3%, quick backs 4.2%, scroll depth 36.6%.

| Store page | Dead % | Rage % | Quick back % | Scroll % |
|---|---|---|---|---|
| private-events/inquiry | 0 | 0 | 0 | 100 |
| visit/national-park | 0 | 0 | 0 | 4 |
| tickets | 0 | 0 | 0 | 2 |
| auth/members | 20 | 0 | 0 | 81.4 |
| podcast/good-citizen/stewart-mclaurin | 0 | 0 | 0 | 24 |
| visit/itineraries/presidential-libraries | 0 | 0 | 0 | 9 |
| project/living-building-challenge | 0 | 0 | 0 | 34 |
| visit/itineraries/north-on-29 | 0 | 0 | 0 | 7 |
| orders/tickets | 0 | 0 | 0 | 70 |
| visit/itineraries/chicago-badlands | 0 | 0 | 0 | 6 |
| calendar/special-event/elkhorn-evenings | 0 | 0 | 0 | 68 |
| events/detail | 0 | 0 | 0 | 100 |
| checkout/confirm | 0 | 0 | 16.7 | 99.3 |
| tr/presidency/race | 0 | 0 | 0 | 20.5 |
| visit/medora | 0 | 0 | 0 | 9 |
| visit/scenic-drives | 0 | 0 | 0 | 11 |
| membership/profile | 50 | 0 | 0 | 100 |
| calendar | 0 | 0 | 0 | 65 |
| calendar/special-event/america-beautiful-film-screening | 0 | 0 | 100 | 78.5 |
| holiday-2026 | 0 | 0 | 0 | 84 |
| tr/rise-to-power/spanish-american-war | 33.3 | 0 | 0 | 51.3 |
| search | 0 | 0 | 0 | 100 |
| tr/people | 0 | 0 | 25 | 30.6 |
| visit/stargazing | 0 | 0 | 0 | 44 |
| holidaytrees | 0 | 0 | 0 | 27 |
| pay-balance/CTg_tzXAstNmAkOIH-yhOmsJYlB7jawuCY020y34Zt-WOKztidW4bVfFhQ0fCPrK | 0 | 0 | 0 | 94 |
| calendar/special-event/butchery-workshop | 0 | 0 | 0 | 68 |
| visit/biking | 0 | 0 | 0 | 3 |
| visit/itineraries/3-days-medora | 0 | 0 | 0 | 15 |
| tr/people/william-howard-taft | 33.3 | 0 | 0 | 58.2 |
| staff-members/rachel-moats | 0 | 0 | 0 | 64 |
| tr/fake-quotes | 25 | 0 | 0 | 74.8 |
| membership | 0 | 0 | 100 | 97 |
| calendar/special-event/cowboy-christmas-eats-streets-and-ornament-decorating | 0 | 0 | 0 | 97 |
| private-events | 0 | 0 | 0 | 11 |
| membership/join | 0 | 0 | 0 | 18 |
| calendar/specialty-tour | 0 | 0 | 0 | 87 |
| tr/post-presidency/new-nationalism | 50 | 0 | 0 | 61.3 |
| tr/people/leonard-wood | 50 | 0 | 0 | 42.8 |
| tr/tr-mount-rushmore | 20 | 0 | 0 | 63.2 |
| tr/people/john-muir | 0 | 0 | 0 | 35 |
| visit/planner | 0 | 0 | 0 | 92 |
| tr/for-educators/middle-school | 100 | 0 | 0 | 70.5 |
| video/view/FH2iglgaMZE | 0 | 0 | 0 | 84 |
| tr/presidency/executive-actions/stories | 0 | 0 | 0 | 37.7 |
| / | 0 | 0 | 100 | 8.5 |
| tr/rise-to-power/jacob-riis | 40 | 0 | 0 | 56 |
| tr/presidency/executive-actions/action | 0 | 0 | 0 | 89 |
| visit | 0 | 0 | 0 | 10 |
| tr/presidency/foreign-policy | 0 | 0 | 0 | 45.5 |
| about/press/press-releases/theodore-roosevelt-presidential-library-opening-celebrations-july-4-2026 | 0 | 0 | 0 | 32 |
| visit/groups/field-trips | 0 | 0 | 100 | 49 |
| tr/people/kermit | 0 | 0 | 0 | 96 |
| bullet-speech | 100 | 0 | 0 | 100 |
| visit/faq/tickets | 0 | 0 | 100 | 100 |
| visit/tours | 0 | 0 | 0 | 75.3 |
| orders/forms | 0 | 0 | 0 | 96 |
| quiz/presidency | 0 | 0 | 0 | 100 |
| tr/presidency/railroad-regulation | 0 | 0 | 0 | 45.2 |
| tr/early-life/harvard | 0 | 0 | 0 | 57.5 |
| tr/presidency/conservation/national-forests | 100 | 0 | 0 | 12 |
| tr/presidency | 9.1 | 0 | 13.6 | 46.7 |
| tr/presidency/strenuous-life-in-office | 0 | 0 | 0 | 60 |
| tr/kids-timeline | 27.3 | 0 | 18.2 | 43.4 |
| visit/camping | 0 | 0 | 100 | 40 |
| tr/presidency/second-term | 0 | 0 | 0 | 95 |
| tr/complex-legacy/equestrian-statue | 0 | 0 | 0 | 31.5 |
| tr/presidency/conservation/john-muir | 14.3 | 0 | 0 | 40.7 |
| visit/maps/print | 0 | 0 | 16.7 | 80.4 |
| newsletter | 0 | 0 | 0 | 100 |
| tr/presidency/conservation | 20 | 0 | 0 | 82.8 |
| calendar/special-event/visit-santa-claus | 0 | 0 | 0 | 23 |
| visit/maps/campus | 0 | 0 | 0 | 100 |
| about/press/press-releases/theodore-roosevelt-presidential-library-welcomes-new-trustees-ahead-2026 | 0 | 0 | 0 | 83 |
| tr/quotes/strenuous-life | 0 | 0 | 0 | 43 |
| tr/post-presidency | 0 | 0 | 20 | 57.3 |
| contact | 9.1 | 0 | 9.1 | 83.8 |
| visit/hunting-fishing | 0 | 0 | 0 | 16.5 |
| tr/badlands | 0 | 0 | 50 | 44 |
| tr/presidency/elections | 16.7 | 0 | 0 | 47.3 |
| tr/quotes/citizenship | 16.7 | 0 | 0 | 43.3 |
| visit/exhibits/artificial-intelligence | 0 | 0 | 0 | 7 |
| staff-members/addison-olson | 0 | 0 | 0 | 71 |
| tr/family/fdr-connection | 0 | 0 | 0 | 90 |
| about/presidential-library-system | 0 | 0 | 100 | 18 |
| tr | 100 | 0 | 0 | 75 |
| video/view/Hjg-Lz0WqnA | 0 | 0 | 0 | 36 |
| about/trustees | 0 | 0 | 100 | 97 |
| research/archives | 0 | 0 | 0 | 50.5 |
| visit/maps | 0 | 0 | 0 | 24 |
| tr/presidency/trust-busting | 0 | 0 | 0 | 7 |
| staff-members/susan-sarna | 0 | 0 | 0 | 78.5 |
| video/view/yEEsRy7sdng | 0 | 0 | 0 | 37 |
| calendar/special-event/american-conservation-coalition-2026-public-programs | 0 | 0 | 0 | 100 |
| tr/presidency/panama-canal | 13 | 0 | 0 | 45.7 |
| visit/exhibits | 0 | 0 | 25 | 79.6 |
| visit/exhibits/main | 0 | 0 | 0 | 86 |
| project/sustainability | 0 | 0 | 20 | 94.6 |
| checkout/process | 0 | 0 | 0 | 100 |
| tr/complex-legacy/native-americans | 0 | 0 | 0 | 12 |
| visit/directions | 12.5 | 0 | 0 | 18 |
| tr/new-york-politics/alice-lee | 0 | 0 | 0 | 8 |
| visit/eat | 0 | 0 | 0 | 66 |
| tr/conservation | 0 | 0 | 40 | 74.3 |
| membership/detail | 0 | 0 | 0 | 98.2 |
| tr/people/quentin | 0 | 0 | 0 | 97 |
| tr/presidency/conservation/national-monuments | 0 | 0 | 0 | 30 |
| visit/hiking | 100 | 0 | 0 | 18 |
| about/trustees/john-palfrey | 0 | 0 | 0 | 96 |
| visit/itineraries | 0 | 0 | 0 | 49 |
| tr/people/bill-sewall | 0 | 0 | 0 | 18 |
| calendar/specialty-tour/theodore-roosevelt-and-american-empire-tour | 0 | 0 | 0 | 83.5 |
| video/view/qrwdZmqFO5A | 0 | 0 | 0 | 42 |
| tr/presidency/brownsville | 0 | 0 | 0 | 56.5 |
| video/view/gPqE13bB8YI | 0 | 0 | 0 | 52 |
| staff-members | 16.7 | 0 | 16.7 | 46.3 |
| about | 0 | 0 | 0 | 68 |
| tr/presidency/nobel-peace-prize | 0 | 0 | 0 | 60 |
| research/family-tree | 0 | 0 | 0 | 79.8 |
| visit/tickets/plan-ahead | 50 | 0 | 25 | 78.8 |
| support | 0 | 0 | 0 | 54.5 |
| midwinter-table | 0 | 0 | 0 | 100 |
| orders/calendar | 0 | 0 | 100 | 100 |
| tr/presidency/executive-actions | 0 | 0 | 8.3 | 29.2 |
| tr/timeline | 50 | 0 | 0 | 54.6 |
| visit/itineraries/13-day-denver-wyoming | 0 | 0 | 0 | 3 |
| digital-guide | 0 | 0 | 50 | 58 |
| quiz/coal-strike | 0 | 0 | 0 | 85 |
| visit/national-park/trip-planner | 0 | 0 | 0 | 73 |
| tr/legacy | 0 | 0 | 0 | 100 |
| tr/quotes | 0 | 0 | 0 | 53 |
| tr/tr-shot | 0 | 0 | 0 | 39.2 |
| staff-members/jacob-simpson | 0 | 0 | 0 | 65 |
| about/trustees/dr-chevy-humphrey | 0 | 0 | 0 | 94 |
| tr/rise-to-power/rough-riders | 20 | 0 | 0 | 25.4 |
| video/view/3y-8aHZr0Nk | 0 | 0 | 0 | 19.5 |
| tr/people/booker-t-washington | 0 | 0 | 0 | 45.7 |
| tickets/terms | 0 | 0 | 0 | 100 |
| join-us | 0 | 0 | 0 | 77.3 |
| tr/pre-presidency-political-accomplishments | 0 | 0 | 0 | 97 |
| visit/trolley | 0 | 0 | 0 | 23 |
| tr/early-life/childhood-illness | 38.5 | 7.7 | 0 | 49.1 |
| tr/myths | 0 | 0 | 0 | 44 |
| tr/complex-legacy/race | 0 | 0 | 0 | 66.5 |
| about/reports/2023-impact-report | 0 | 0 | 0 | 70 |
| tr/badlands/frontier-life | 0 | 0 | 0 | 41.8 |
| tr/badlands/day-in-the-life | 0 | 0 | 0 | 5 |
| visit/lodging | 25 | 0 | 25 | 20.8 |
| tr/presidency/white-house-family/pets | 50 | 0 | 0 | 70.8 |
| tr/presidency/conservation/reclamation | 28.6 | 0 | 0 | 48.4 |
| video/playlist/PLafKMriNZlgo | 0 | 0 | 100 | 100 |
| tr/rise-to-power | 0 | 0 | 0 | 59.3 |
| tr/post-presidency/river-of-doubt | 0 | 0 | 0 | 84.7 |
| visit/exhibits/kennerly | 0 | 0 | 0 | 100 |
| tr/speeches/strenuous-life | 0 | 0 | 0 | 42 |
| calendar/special-event/cowboy-christmas-storytelling | 0 | 0 | 0 | 74 |
| tr/new-york-politics | 0 | 0 | 0 | 57 |
| staff-members/blakely-page | 0 | 0 | 0 | 84 |
| staff-members/tony-erickson | 0 | 0 | 0 | 66 |
| about/trustees/theodore-roosevelt-v | 0 | 0 | 0 | 91.6 |
| tr/teddy-nickname | 0 | 0 | 0 | 26.7 |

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
