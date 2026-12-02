# Features and practices for group/club tastings (wine, whisky, rum, beer, cigars) and supporting tools, 2026

Method note: built from web search results (December 2026). Full-page fetches were blocked by the session network for several hosts (whisky-app-nine.vercel.app, mwm.ai, wineberserkers.com, blindbarrels.com), so the details below for those sources come from search snippets and App Store listing text, not full pages. App feature claims are the developers' own marketing and have not been verified hands-on.

## Blind tasting workflows: hidden identities, reveal, guessing games, scoring of guesses

### Takeaway
Group blind-tasting apps consistently use the same loop: the host hides the bottles and enters them, players join with a code, everyone locks in a rating/guess on their own phone, results stay hidden until all have submitted, then a reveal. The guessing-game layer is usually type/region + ABV + age, with partial credit for close numeric guesses. Price is usually kept hidden and revealed last, because it is the main bias.

### Cited Findings
- TastingBro (iOS, first release Nov 22, 2025) has two blind modes: a "matching" mode where players guess which pour matches which bottle, and a "rating" mode where pours are scored blind before the reveal. Bottle identities stay hidden and results lock until everyone submits; the listing says it works with nearby friends without codes — [TastingBro listing via search](https://mwm.ai/apps/tasting-bro/6755163999)
- The Blend Whiskey offers blind tastings joined by code, plus "bottle shares" where each person's pours go to their own history — [App Store](https://apps.apple.com/app/id6777570366)
- Pour Decision: Scotch Tasting builds blind matchups from bottles you already own: pour, rank, then see how reviewers scored each whisky — [App Store](https://apps.apple.com/app/id6778013467)
- WineGame: host enters wine by label scan or search, the app creates a code to share; multiple-choice guesses on grape, country, region and label with a scoreboard; players rate the wine before the reveal — [App Store](https://apps.apple.com/app/id1242415946); [The Drinks Business](https://www.thedrinksbusiness.com/2018/06/new-app-turns-any-wine-bottle-into-blind-tasting-quiz/); [BusinessWorld](https://www.bworldonline.com/?p=168335)
- Tasting Notebook covers blind tastings for beer, wine and sparkling drinks with answers revealed at the end — [App Store](https://apps.apple.com/app/id6762618963)
- BlindVine is tied to purchased tasting kits; players answer questions about the wines simultaneously — [App Store](https://apps.apple.com/us/app/blindvine/id6464542865)
- WineTrivia has a "Guess the Wine" blind format for 2–50 players on any device — [App Store](https://apps.apple.com/app/id6761717654)
- A developer on Wine Berserkers built a free blind-tasting app where the host adds wines, players guess on phones and scores are tracked automatically; a later update added a "blind host mode" for bagged bottles (so the host can play too) — [Wine Berserkers thread](https://www.wineberserkers.com/t/built-a-blind-tasting-app-want-input-from-serious-tasters/343641)
- Yno Tasting (2019 beta): the host reveals the wines via the app, which ends the event — [Yno blog](https://brainstormwilly.github.io/2019/yno-tasting-event-beta-hosting/)
- Whiskey guessing-game guides: each guest guesses type (bourbon/rye/etc.), proof and age; most points for correct type, partial credit for close proof/age; optional bonus for best notes or funniest wrong answer; no discussion until everyone has locked in notes and a first guess — [Blind Barrels: whiskey tasting game](https://blindbarrels.com/blogs/whiskey-insights/whiskey-tasting-game); [Blind Barrels: blind taste test game](https://blindbarrels.com/blogs/whiskey-insights/blind-taste-test-game)
- Price is the bias to remove: include a cheap bottle to see if someone prefers it to the pricier ones, reveal prices at the end; prepare a reveal handout with name, proof, price, style — [Blind Barrels](https://blindbarrels.com/blogs/whiskey-insights/blind-taste-test-game); [Whisky Advocate: tasting whisky blind](https://whiskyadvocate.com/tasting-whisky-blind)
- Keeping it blind: hide bottles, avoid clues from pour size or glassware, host should not "talk too much"; coloured/black glasses remove colour as a clue — [whisky.com](https://whisky.com/blind-tasting.html); [SMWS Unfiltered](https://smws.com/unfiltered/blind-tastings)
- SMWS home-tasting format: the blind-guessing game passes completed sheets around at the end and points are awarded for correct answers; group picks a "Whisky of the Night" after all are tasted — [SMWS tasting etiquette](https://unfiltered.smws.com/10-2020/tasting-etiquette); [SMWSA blog](https://smwsa.com/blog/june-2017)

### Inferences
- For the club app: a "blind mode" per session where items show only as #1, #2, ...; ratings + guesses (price band, age, ABV, country/style; for cigars: country, wrapper, ring gauge/strength) lock per item; a host-triggered "reveal" step; points for guesses with partial credit by distance (e.g. ABV within 1% = full, within 3% = half). A "match the bottle to the pour" mode (TastingBro) is cheap to build and fun when the lineup is known but order is hidden.
- "Host plays too" (Wine Berserkers blind host mode) matters in a 7-person club: one member bags/pours, the app shuffles the order so even the host doesn't know which is which (e.g. random letter assignment shown only to a non-tasting helper, or self-shuffling bag numbering).
- A "price vs. score" reveal (value-for-money chart, "cheapest bottle beat X") is a natural extension of the existing stats and share card.

### Gaps
- No source gave a standard numeric scoring scheme for guesses; the partial-credit numbers above are a design suggestion, not sourced.
- Found no cigar-specific blind tasting app; cigar blind tastings (banded/de-banded) were not covered by sources.

## Live event features: TV/projector leaderboard, real-time reveal, host controls, flight ordering, timers

### Takeaway
Kahoot-style "host screen + phones" is the dominant pattern: host controls pace, players answer on phones, a shared leaderboard updates. Few tasting apps explicitly market a projector/TV mode; one indie project (Sommelier Arena) and one whisky web app (WhiskyChilled) come closest. Flight-ordering conventions are well established (light to heavy, max ~6).

### Cited Findings
- Sommelier Arena: Kahoot-style blind wine quiz; players join from phones with a 4-digit code, the host controls the pace, live leaderboard; five questions per wine (colour, country, grape, vintage, name); max 10 players. Looks like an independent pages.dev project — [Sommelier Arena docs](https://sommelier-arena-docs.pages.dev/); [Sommelier Arena](https://sommelier-arena-765.pages.dev/)
- WhiskyChilled (web app, vendor page): scores appear on the leaderboard the moment they are submitted (WebSockets), blind tasting mode, live leaderboard with group averages, per-whisky flavour radar charts — [WhiskyChilled features](https://whisky-app-nine.vercel.app/features) (page not fetchable; claims from search snippet)
- WhiskyCircle (iOS): expert-led live tastings where you taste along in real time, score each dram and compare with the group — [App Store](https://apps.apple.com/us/app/whiskycircle/id6761849257)
- Kahoot free tier allows up to 10 players per game; Kahoot!+ up to 800; no wine-specific mode, questions must be built manually — [Kahoot social gathering](https://kahoot.com/home/social-gathering/); [Kahoot support](https://support.kahoot.com/hc/en-us/articles/42383149107091)
- Flight order: start with a representative middle-of-the-road whisky; generally lightest to heaviest so a dominant whisky does not swamp the rest; ~6 whiskies maximum to prevent sensory overload; a rich/complex whisky works better as the finale — [Whisky Advocate: flight plan](https://whiskyadvocate.com/whisky-flight-plan/); [Whisky Advocate: group tasting](https://whiskyadvocate.com/do-whisky-tasting/)
- Palate reset: water, plain crackers/bread, short breaks between pours — [Stranahan's](https://stranahans.com/news/essential-steps-for-whiskey-tasting-preparation/); [Whisky Advocate](https://whiskyadvocate.com/do-whisky-tasting/)
- Score sheets / tasting mats: a score sheet guides guests and lets results be compared at the end; printed mat with numbered glasses keeps order; notes split into nose, palate, finish — [Whisky Advocate](https://whiskyadvocate.com/do-whisky-tasting/); [SMWS etiquette](https://unfiltered.smws.com/10-2020/tasting-etiquette)
- Judging tip: set your scoring scale before you start, because an unusual first sample can skew the rest of the flight — [Master of Malt trade: dos and don'ts of spirits judging](https://trade.masterofmalt.com/blog/post/the-dos-and-donts-of-spirits-competition-judging/)
- SMWS: group decides tasting order at the start of the evening — [SMWSA blog](https://smwsa.com/blog/june-2017)

### Inferences
- "TV mode" for the club PWA: a read-only big-screen route (cast/AirPlay a browser tab) showing current item, who has submitted (ticks, not scores), then a dramatic reveal: identity, group mean, spread, best/worst scorer, guess-game points, running leaderboard. Live sync already exists, so this is mostly a view.
- Host controls worth adding: start/next item, lock submissions, reveal, reorder flight (drag), skip/flag a bottle (e.g. corked/off cigar), "everyone submitted" indicator, nudge stragglers.
- Timers: optional per-item rest/rating timer (e.g. water break, "let it open 5 min"); for cigars, thirds (first/second/final third) as checkpoints with a prompt to rate each third, since cigar evenings run ~1–2 hours. (Cigar-thirds timer is my design suggestion, not sourced from an app.)
- Flight-order assistant: auto-suggest order by ABV/age/peat/strength from item metadata (light to heavy, cap at ~6).
- "Calibration pour": a known reference first to anchor scales, following the set-your-scale-first advice.

### Gaps
- Could not confirm any mainstream tasting app with an explicit projector/TV leaderboard mode; WhiskyChilled and Sommelier Arena pages could only be seen via snippets/indie hosting.

## Apps/tools used by tasting groups (existence check)

### Takeaway
There is a crowded 2024–2026 crop of small iOS blind-tasting/whisky-club apps, but nothing dominant; big platforms (RumX, Untappd, CellarTracker) are personal/social logbooks or business tools rather than private-club live-tasting tools. "Vinoteqa" and "Tasting Grid" could not be found and should not be cited as real.

### Cited Findings
- RumX (rum): 280,000+ ratings, 25,000+ rums, 50,000+ users (App Store); guided tasting assistant, journal, collection, follow friends with a feed, buyer's guide, marketplace of 50+ EU shops, offline; Pro ~$3.99/month or $39.90/year. No group/club tasting feature found — [App Store](https://apps.apple.com/app/id1438963909); [rumx.com app page](https://rumx.com/en/app/)
- RumX community forum has an organised bottle-split culture (see club admin section) — [RumX: Bottle splits how-to](https://community.rumx.com/t/bottle-splits-how-to/12)
- Untappd for Business: menus, digital signage, analytics and an Events Manager to create/publish events — aimed at venues, not private clubs — [UTFB](https://utfb.untappd.com/); [Untappd Lounge guide](https://lounge.untappd.com/what-is-untappd-for-business-a-complete-guide/)
- Whisky apps for clubs/logging: The Dram Club, Whisky Guru, Abov, Dramfly (journal aimed at club members tracking tastings together), myWhiskies, Savour Tasting, Whisky Rating — mostly tracking/community, no live leaderboard found in listings — [The Dram Club](https://apps.apple.com/kh/app/the-dram-club/id1543445199); [Dramfly](https://apps.apple.com/gr/app/dramfly/id6761209288); [Whisky Guru](https://apps.apple.com/app/id6743997800); [Savour Tasting](https://apps.apple.com/us/app/savour-tasting/id1616738858)
- Wine: Somm Says (1,400+ games from 200+ pros, friend leaderboards), WineTaster 3 (share notes with fellow tasters at the end), Vinote (radar chart comparing your notes with reference and community averages), WSET tasting-note app (blind mode) — [Somm Says](https://apps.apple.com/us/app/somm-says/id1573836172); [WineTaster 3](https://apps.apple.com/us/app/winetaster-3/id1491063699); [Vinote](https://mwm.ai/apps/vinote-wine-tasting/6780144623); [WSET app](https://apps.apple.com/app/id1530652043)
- Cigars: Seegar (log, rate, share notes with friends), Leaf Enthusiasts (check-ins, reviews, humidor management), Cigar Dojo Dojoverse check-ins (4,000+ cigars), Tap That Ash and The Rock Cigar Club (member apps: events, member directory, group chat, digital membership card). No app combining club + live group tasting found — [Seegar](https://apps.apple.com/us/app/seegar/id6746808317); [Leaf Enthusiasts](https://apps.apple.com/us/app/-/id6757314729); [Tap That Ash](https://apps.apple.com/us/app/id6474761371); [The Rock Cigar Club](https://apps.apple.com/us/app/-/id6745633701); [Cigar Dojo](https://cigardojo.com/tag/cigar-dojo-community)
- "Vinoteqa" and "Tasting Grid": no search result names either; closest are Vinoted, Vinote — [search result listing: Vinoted](https://apps.apple.com/eg/app/vinoted/id1557024754)

### Inferences
- The club app's niche (private, 7 people, rum + cigars, ledger + attendance + live scoring) is not served by any single product found; worth borrowing specific mechanics rather than competing.
- Flavour radar charts (WhiskyChilled, Vinote) comparing a member's profile to the group average are a recurring "wow" feature.
- Linking items to RumX entries (URL/ID) could provide reference data and community ratings for comparison ("club vs. RumX community score").

### Gaps
- CellarTracker group features: no results returned; unverified.
- Google Forms tasting templates: not searched due to tool-call budget.
- Reddit communities (r/rum, r/whisky) not directly returned by search.

## Statistical scoring practices: normalisation, harsh vs lenient raters, consensus vs controversy, pairwise/Elo

### Takeaway
Per-taster z-score standardisation (then rescale back to the familiar scale) is the standard academic fix for harsh/lenient and narrow/wide raters; quantile normalisation is an alternative. Agreement is measured with Kendall's W (rankings) or per-item SD (controversy). Pairwise "which do you prefer" with Bradley–Terry/Elo yields a ranking even when items were never directly compared.

### Cited Findings
- Z-score per judge (zero mean, unit variance) corrects scaling differences while preserving each judge's rank order; second step rescales to the competition's overall mean/SD; reduces score variance and stabilises medal allocation — [AEA 2026 paper](https://www.aeaweb.org/conference/2026/program/paper/6zaDk3KG); [AEA 2026 slides](https://www.aeaweb.org/conference/2026/program/powerpoint/GKbbrTH8)
- Leniency/severity shift a judge's average; central-tendency and extreme-scoring errors change spread — [MoreBeer: common BJCP judging errors](https://morebeer.com/blogs/articles/how-common-judging-errors-creep-into-organized-beer-evaluations)
- Alternative: convert each expert's ratings to quantiles of their own distribution before aggregating (Gergaud, Ginsburgh, Moreno 2020) — [ULB working paper](https://dipot.ulb.ac.be/dspace/bitstream/2013/312520/3/2020-38-GERGAUD_GINSBURGH_MORENO-wine.pdf)
- Variance in ratings depends on both wine and judge; noise and bias remain even in blind ratings — [Cambridge JWE: stochastic error and biases in blind wine ratings](https://www.cambridge.org/core/product/109315A5B58D3218AA5FDA4BDF00EE3D/core-reader)
- Judge consistency study ("Rate the raters") — [Cambridge JWE](https://cambridge.org/core/services/aop-cambridge-core/content/view/56FF800573AAB7D9B2BC3CB4E5856018/S1931436120000309a.pdf/rate-the-raters-a-note-on-wine-judge-consistency.pdf)
- Quandt (2006) introduced Kendall's W coefficient of concordance to measure agreement among tasters in blind tastings and tests whether identifications are significant — [RePEc: Quandt 2006](https://ideas.repec.org/a/cup/jwecon/v1y2006i01p7-30_00.html)
- Reliability and consensus are on average substantially lower in wine judging than in other expert fields, with large variability across judges — [JWE: reliability and consensus of experienced wine judges](https://resolve.cambridge.org/core/journals/journal-of-wine-economics/article/reliability-and-consensus-of-experienced-wine-judges-expertise-within-and-between/B7BAFAB594A095C6EEE1D01C4EEA958E)
- Combining three expert tasters improved results; small panels justified (Gawel & Godden) — [UC Davis research summary](https://wineserver.ucdavis.edu/industry-info/research-summaries/evaluating-wine-tasters)
- Bodington (2025): summed scores can be unreliable guides to merit and consensus; judges sometimes unanimous (e.g. clearly flawed wine) so consistency varies by wine — [Cambridge JWE: Wine stars and bars](https://www.cambridge.org/core/product/119F268627A881DB908BE6ED32865FC1/core-reader)
- Elo is a special case of Bradley–Terry (scale 400, base 10); BT derives a full ranking from pairwise comparisons and can estimate preference between pairs never directly compared; wine tasting cited as an application; Crowd-BT weights judges by reliability — [Wikipedia: Bradley–Terry model](https://en.wikipedia.org/wiki/Bradley%E2%80%93Terry_model); [arXiv 2026 survey](https://arxiv.org/html/2601.14727v2)

### Inferences
- Club app: add a "normalised score" toggle on rankings (per-member z-score over that member's full history, rescaled to club mean/SD). With 7 members and many sessions the per-member history is large enough; within a single 4–6-item evening it is too small (the AEA caveat about small flights), so use all-time history.
- Member profile badges: "harshest/most lenient" (mean offset), "widest/narrowest range" (SD), "most contrarian" (correlation with leave-one-out group mean) — fits the existing agreement stats.
- Per-item "controversy" = SD of member scores (or range); show "most divisive bottle" and "consensus pick" on reveal and year-end recap.
- Kendall's W per session as a single "how aligned were we tonight" number.
- Pairwise mode: "which of these two did you prefer?" across rums tasted on different nights, feeding a Bradley–Terry/Elo all-time ranking — solves the problem that scores drift between evenings.

### Gaps
- No source on minimum sample sizes for stable per-taster z-scores in very small groups; the 7-member guidance above is inference.
- Oberfeld et al. (2009) wine-tasting BT study not checked directly.

## Club administration: cost splitting, contributions, bottle shares, voting, reminders

### Takeaway
Hobbyist bottle splits follow a clear protocol (terms up front, sign-up, close/cancel, include sample bottles and postage in cost); general expense apps contribute patterns like uneven splits, settle-up suggestions, recurring dues and payment reminders. No sourced app combines purchase voting with cost splitting for tasting clubs.

### Cited Findings
- RumX bottle splits: organiser posts price, shared quantity and sample sizes; participants reply with amount wanted; organiser closes with "CLOSED" when full or "CANCEL" if demand is too low; members advise including full cost of sample bottles and shipping; disclose if bottle was already open; a five-bottle split stretched one organiser's tracking to the limit — [RumX bottle splits how-to](https://community.rumx.com/t/bottle-splits-how-to/12); [RumX blog: bottle splits](https://community.rumx.com/t/blog-bottle-splits-in-the-rumx-community/6042)
- Splitwise: recurring expenses on free tier; settle-up via Splitwise Pay/Venmo/PayPal (US); daily expense limit on free tier criticised; currency conversion and search are Pro — [IONOS guide](https://www.ionos.com/digitalguide/online-marketing/web-analytics/best-bill-splitting-apps/); [Android Central 2026](https://www.androidcentral.com/apps-software/the-app-splitwise-is-the-best-hack-to-split-group-trip-expenses-in-2026)
- Tricount: uneven splits, direct payment requests, photo/receipt uploads, offline mode; one user review reports ads returned and some features removed (anecdotal) — [App Store](https://apps.apple.com/us/app/tricount/id349866256); [IONOS](https://www.ionos.com/digitalguide/online-marketing/web-analytics/best-bill-splitting-apps/)
- Settle Up premium: recurring/future payments, payment reminders, Excel export, graphs, categories — [IONOS](https://www.ionos.com/digitalguide/online-marketing/web-analytics/best-bill-splitting-apps/)
- Whisky clubs store shared bottles and track inventory (fill levels etc.) — [Whisky Advocate: storing your whisky club's bottles](https://whiskyadvocate.com/best-practices-storing-whisky-bottles/); [Whisky Advocate: inventory](https://whiskyadvocate.com/inventory-whisky-collection/)
- Cigar member apps include event registration, member directory, group chat, digital membership card — [The Rock Cigar Club](https://apps.apple.com/us/app/-/id6745633701); [Tap That Ash](https://apps.apple.com/us/app/id6474761371)

### Inferences
- Per-session cost split: cost of a bottle/cigar box allocated by attendance (from the existing attendance record) or by pours actually taken; cigars as per-unit cost. Write the result to the existing ledger and show "who owes whom" minimal-transfer settlement.
- Bottle inventory: fill level per open bottle (e.g. 70 cl → pours left), "bottle kill" event, cost-per-pour, "value score" (club score ÷ price per pour).
- Purchase pipeline: wishlist → vote (approval or ranked; budget cap) → pledge share → "buy" converts to ledger entry and new bottle. Mirrors the RumX split protocol (terms, sign-up, close/cancel threshold).
- Recurring dues and reminders: monthly fee auto-posting, reminder push when balance negative, "you're up to host/bring" rota, RSVP deadline reminders via Web Push (PWA).
- Club life extras: year-end "Wrapped"-style recap (most tasted origin, best value, most divisive, each member's taste profile), hosting rotation, member taste-twin matching.

### Gaps
- No source found for a tasting-club app with built-in purchase voting; Reddit r/whisky/r/rum split threads were not returned.
- Web Push behaviour on iOS PWAs not researched here.
