# Transferable features from wine, beer and coffee tasting apps for a small rum & cigar club PWA (state as of Dec 2026)

Scope note: the app already has a catalog with photos, per-member multi-criteria scores, stats (best of year, taste similarity, price/quality scatter), a wishlist, a club ledger, date polling, attendance, a share-image card and Excel/JSON export. These notes cover only features it does **not** have yet. Stack: vanilla JS + Firebase Firestore, GitHub Pages, no backend server.
Method caveat: direct fetches of vivino.com and some blogs were blocked in this research session, so several findings rely on search-result summaries of App Store listings, vendor blogs and help pages. Treat review quotes as anecdotal (self-selected reviewers).

## 1. Which features do reviews and articles cite as most loved or most requested (Vivino, Untappd, CellarTracker, Beanconqueror, Delectable, rum/cigar apps)?

### Takeaway
The features users love most are: (1) **snap-a-label identification** (Vivino, Delectable, the new cigar-band scanners), (2) a **personal "match" prediction** built from your own ratings (Vivino), (3) **gamification**: badges and a yearly recap (Untappd), (4) **drink-window and inventory reminders** (CellarTracker), and (5) **repeatable, parameterised session logs with stats** (Beanconqueror). Most complaints are about notification spam, needing a strong connection, and scanner reliability, which are exactly the areas where a tiny private app can do better.

### Cited Findings
**Vivino**
- Label scanning is the headline feature. A label photo unlocks average price, reviews and food pairings. Reviewers call the scanner a "game-changer" and say they check community tasting notes before every purchase — [Vivino App Store listing/reviews](https://apps.apple.com/us/app/-/id414461255)
- Counterpoint: some reviews say label scanning has become unreliable (scanned pictures fail to load, and loading a saved photo "has never worked") — [Vivino App Store reviews](https://apps.apple.com/gb/app/id414461255)
- Newer listing features: "Quick Compare" (scan several labels in seconds) and a recommendation engine based on scanning and rating behaviour — [Vivino App Store](https://apps.apple.com/au/app/id414461255)
- Jancis Robinson rated Vivino's label recognition "by far the best on the market" (2016) and in a 2020 update still "the most popular and most useful overall" — [JancisRobinson.com](https://www.jancisrobinson.com/articles/label-scanner-apps-which-is-best)
- "Match for You": the score starts working once you have rated at least 5 wines. It expresses how likely you are to rate the wine 4 stars or higher. Bands: 70–100 % great match, 40–70 % average, 0–40 % low. Vivino says no quiz is needed, because the score is derived from your ratings, reviews and taste-profile preferences — [Vivino: Introducing Match for You](https://www.vivino.com/wine-news/introducing-match-for-you)
- Vivino also has a visualised "taste profile" of styles, regions and taste characteristics. I could not fetch the article for details — [Vivino: Your Unique Taste Visualized](https://www.vivino.com/wine-news/your-unique-taste-visualized)
- Accuracy caveat: an App Store reviewer complained that a "good match" wine tasted bad — [Vivino App Store](https://apps.apple.com/ph/app/id414461255)

**Untappd**
- Badges: categories are local, beer, venue and special badges — [Wikipedia: Untappd](https://en.wikipedia.org/wiki/Untappd)
- How badges work: they are evaluated at check-in time from structured fields (drink, producer, place, style, serving style). Editing a check-in later neither awards nor removes badges. Example: the Nitro badge requires selecting "Nitro" as the serving style, and having "Nitro" in the beer's name is not enough — [Untappd Help: How come I didn't receive a badge](https://help.untappd.com/hc/en-us/articles/360040658052-How-Come-I-Didn-t-Receive-A-Badge)
- Time-limited event badges: "Badgevent Week" in December 2025 released new badges every day (e.g. "check in any beer on Thursday 11 Dec 2025") — [Untappd blog](https://untappd.com/blog/new-badge-untappd-badgevent-week-day-4/1861)
- Year-in-review: the former "Year in Beer" is reported as renamed "Recappd" for 2025 (recappd.untappd.com) and as free for all users. This comes from a third-party guide. A user profile shows a badge named "Recappd – December 28, 2025", and the Untappd blog has a "Recappd check-in 2026" badge post — [AxeeTech guide](https://axeetech.com/untappd-year-in-beer-uncappd/); [Untappd blog: Recappd check-in 2026](https://untappd.com/blog/new-badge-recappd-check-in-2026/1935)
- Badge fatigue: a 2025 reviewer asked "how many IPA/stout badges do we need?" while praising holiday badges — [Untappd App Store reviews](https://apps.apple.com/gb/app/id449141888)
- Complaints: ad and promotional push notifications that cannot be disabled; an app that "doesn't work at all unless you have very strong cellular or WiFi" (May 2025); losing your place after leaving the app — [Kimola analysis of Google Play reviews](https://kimola.com/reports/untappd-app-review-analysis-insights-for-improvement-google-play-156015); [Untappd App Store](https://apps.apple.com/ca/app/id449141888)
- Historic most-requested feature: dark mode ("by far the most frequent request", 4.0 release) — [Untappd blog](https://untappd.com/blog/introducing-dark-mode-and-more-with-the-release-of-untappd-4-0/1319)
- Older Paste review: the only criticism was the lack of bottle barcode scanning — [Paste Magazine](https://www.pastemagazine.com/article/untappd-app-review)

**CellarTracker**
- Users value drinking-window reminders. One reviewer: "the programme reminds you if a wine is in its drinking window or needs drinking up" — [CellarTracker App Store](https://apps.apple.com/us/app/cellartracker-1-wine-tracker/id6446102275)
- The redesigned wine pages added drinking-window guidance and visualisation. Users requested a "peak window" plus a graphical optimal window, and complained when the window disappeared from the cellar list view. Non-vintage items get "complete nonsense" windows — [CellarTracker feedback board](https://feedback.cellartracker.com/b/dvdklpm9/feature-ideas); [feedback: bring back drinking window](https://feedback.cellartracker.com/b/dvdklpm9/feature-ideas/bring-back-drinking-window-to-my-cellar-list-screen)
- Tracked dimensions include inventory, purchases, consumption, storage locations and notes — [CellarTracker support: what can be tracked](https://support.cellartracker.com/article/32-what-can-be-tracked)

**Beanconqueror (open source, free)**
- Feature list: custom brew methods with only the parameters you want; logging grind, dose, time, first drip and images; a flexible step order; brew rating, **SCA cupping and cupping by aromatics/flavours**; archiving of old beans and gear; adding beans by scan or roaster import; **running stock with low-stock tracking**; a water-recipe section; Bluetooth scales with live brew graphs; **daily/weekly/monthly/all-time statistics**; optional **GPS location saving**; screen wake lock — [Beanconqueror README (GitHub)](https://github.com/graphefruit/Beanconqueror)
- Reviewers value repeating a brew while changing one variable (e.g. grind) and exporting to Excel — [Beanconqueror App Store](https://apps.apple.com/gb/app/beanconqueror/id1445297158)
- A reviewer asked for a simple "dial-in" prompt (sour/bitter, weak/strong) — [Beanconqueror App Store](https://apps.apple.com/au/app/beanconqueror/id1445297158)

**Delectable**
- Label scan → community reviews and tasting notes. Premium ($5.99/month) adds Vinous critic reviews and "priority transcription" (human-assisted matching) for labels the scanner fails on — [Delectable App Store](https://apps.apple.com/US/app/id512106648)

**Domain-specific: rum and cigar apps (closest analogues)**
- RumX: 280,000+ ratings, 25,000+ rums, 50,000+ users; collection management, a **tasting assistant**, following friends and reviewers, a marketplace; 4.8/5 (40 ratings) — [RumX App Store](https://apps.apple.com/app/id1438963909); [rum-x.com/app](https://rum-x.com/app)
- RumRatings (older): 38,000 reviews and 4,200 rums from 67 countries, plus a personal "rum cabinet". Last updated June 2021 and reported unstable — [RumRatings App Store](https://apps.apple.com/us/app/id823214004)
- Cigar apps with band scanning in 2025–26: Cedar ("scan the band, skip the typing"), Ember (AI image recognition "even from partial or worn labels"), Cigarbase (scans band or box; $9.99/month for unlimited scans), Arturo Sommelier (band scan → pairing suggestion), Humidor: Cigar Tracker (band scan, humidity reminders, **smoke-session timers**) — [Cedar](https://www.appbrain.com/appstore/cedar-cigar-scanner-tracker/ios-6775632277); [Ember](https://apps.apple.com/app/id6761503587); [Cigarbase](https://cigarbase-web.pages.dev/); [Arturo Sommelier](https://appshunter.io/ios/app/arturo-sommelier/id6758866471); [Humidor: Cigar Tracker](https://mwm.ai/apps/humidor-cigar-tracker/6782221804)
- Cigar Scanner (Cigar Lab): virtual humidors, humidity/temperature alerts and "humidor opened" alerts via separately sold sensor hardware — [AppAdvice](https://appadvice.com/app/cigar-scanner/1022032215)

### Inferences
- **Candidates for the club app that are absent today** (ranked by value-to-effort for 7 friends):
  1. **Badges/achievements** computed client-side from existing Firestore data (e.g. "10 rums from Jamaica", "first agricole", "smoked 5 Cuban cigars", "attended every meeting in Q1", "rated all bottles at a session"). Untappd shows that rules must be based on *structured fields* (country, style, cask, wrapper, vitola), which argues for normalising those fields. Purely client-side, no backend.
  2. **Year-in-review "Wrapped" story** (Untappd Recappd style): top 3 rums/cigars per member, most-tasted country, "club taste twin", most generous bottle donor (from the ledger), attendance streak, total ml/cigars. It can reuse the existing share-image card. Purely client-side.
  3. **"Match for you" prediction** for unrated or wishlist items (see section 3). Client-side.
  4. **Club inventory/"bar cabinet" with running stock** (Beanconqueror low-stock, CellarTracker inventory): fill level of open bottles, cigars left in the humidor, with an "open bottle oxidising / drink soon" flag analogous to drinking windows. Client-side.
  5. **Structured tasting assistant / flavour tags** (RumX tasting assistant, Beanconqueror aromatics cupping): a pick-list of descriptors (vanilla, banana, funk/esters, tobacco, cedar, leather, pepper...) instead of free text, which enables radar charts and similarity on flavours, not only scores.
  6. **Cigar-specific: smoking-session timer and per-third notes** (Humidor app timers). Third-by-third scoring fits cigar tasting culture. Client-side, with Wake Lock (Beanconqueror uses screen wake lock).
  7. **Blind-tasting mode**: hide names and prices until all members have scored, then reveal. This is my inference (not found as a cited feature in these apps), but it builds on the Vivino price/rating context and is cheap to do with Firestore.
  8. **Repeatable "pairing" log** (Arturo Sommelier suggests cigar ↔ drink pairings): record which rum went with which cigar and rate the pairing itself. A unique angle for a rum & cigar club.
- Lessons from the complaints: no promotional notifications, a working offline mode, and a good manual fallback when scanning fails (Delectable's "priority transcription" is effectively a human fallback).

### Gaps
- Could not fetch Vivino's own taste-profile article or official Untappd Recappd stat list, so the exact recap sections are unconfirmed.
- No quantitative "most requested feature" ranking (e.g. from feedback-board vote counts) was found for 2024–2026. BeerAdvocate was not researched in depth because it has no notable distinctive app features in the sources found.

## 2. Label/photo recognition: free or cheap options for a client-side PWA

### Takeaway
Barcode scanning is realistic with a WebAssembly ZXing polyfill (the native BarcodeDetector API is **not** enabled by default in iOS Safari, as of iOS 26/27). However, rum barcodes need your own lookup table, and cigars have no per-stick barcodes. Tesseract.js OCR runs fully in the browser but is weak on curved, stylised labels. The practical "magic" option is an LLM vision API (e.g. Gemini, which has a free tier), but calling it from a static site raises a key-exposure problem.

### Cited Findings
- **BarcodeDetector API**: supported in Chrome for Android and Samsung Internet (13+). Not supported in Firefox for Android. In iOS Safari it is "disabled by default" (behind the Shape Detection flag) in 17.0–26.3, and a newer snapshot shows 27.0 still disabled. A second caniuse page lists it as "not supported" in iOS 26.x, so the two pages categorise Safari differently, but either way it does not work out of the box — [caniuse: BarcodeDetector](https://caniuse.com/mdn-api_barcodedetector); [caniuse: Barcode detector](https://caniuse.com/wf-barcode)
- MDN: Safari added it in version 17 behind a flag. An Apple forum thread reports the flagged version broke after the iOS 18 update — [MDN Barcode Detection API](https://developer.mozilla.org/docs/Web/API/Barcode_Detection_API); [Apple Developer Forums](https://developer.apple.com/forums/thread/767761)
- Workaround: the `barcode-detector` npm polyfill uses ZXing compiled to WebAssembly and activates only when the native API is missing — [DEV: Barcode scanning on iOS, a WebAssembly solution](https://dev.to/ilhannegis/barcode-scanning-on-ios-the-missing-web-api-and-a-webassembly-solution-2in2)
- **Tesseract.js**: OCR via WebAssembly in the browser, so no server round-trip, but slower than native. Accuracy degrades on skewed, low-resolution or multi-column images, and the project does not modify the Tesseract model, so gains come from preprocessing — [Dynamsoft web OCR tutorial](https://www.dynamsoft.com/codepool/free-web-ocr-image-pdf.html); [Tesseract.js README](https://raw.githubusercontent.com/naptha/tesseract.js/master/README.md); [Transloadit devtips](https://transloadit.com/devtips/integrating-ocr-in-the-browser-with-tesseract-js/)
- The OpenWines WineOCR project uses Tesseract on wine labels and reports page-segmentation mode 3 as a good default — [OpenWinesOCR (GitHub)](https://github.com/OpenWines/OpenWinesOCR)
- No benchmark of Tesseract.js on wine or spirits labels was found — (search result absence; see Gaps)
- **LLM vision (Gemini)**: Google's pricing page lists a free tier ("lower rate limits for testing purposes") under which some models accept text/image/video input free of charge (paid example: $0.10 per 1M input tokens). Other models show "Not available" on the free tier. Exact free RPM/RPD limits are shown per project in AI Studio rather than in a fixed public table — [Gemini API pricing](https://ai.google.dev/pricing); [Gemini rate limits](https://ai.google.dev/gemini-api/docs/rate-limits); [third-party summary, Oct 2026](https://neuraplus-ai.github.io/blog/gemini-api-free-tier.html)
- Commercial apps solve recognition with proprietary algorithms ("patented cigar recognition algorithm" in Cigar Scanner) or AI image recognition (Ember), often behind paid tiers (Cigarbase $9.99/month for unlimited scans) — [AppAdvice: Cigar Scanner](https://appadvice.com/app/cigar-scanner/1022032215); [Cigarbase](https://cigarbase-web.pages.dev/)

### Inferences
- **Realistic tiers for this app:**
  - *Tier A, purely client-side and free:* scan the EAN barcode on rum bottles (ZXing WASM polyfill + `getUserMedia`) and look it up in the club's **own** Firestore catalog ("have we tasted this already? who rated it?"). There is no free comprehensive spirits barcode DB in the sources, so the value is de-duplication and quick lookup, not identification of unknown bottles. Open Food Facts might contain some spirits barcodes (not verified here). Cigars generally have no per-stick barcode, only box codes.
  - *Tier B, client-side:* Tesseract.js OCR of the label to prefill the name/distillery/ABV fields, then fuzzy-match against the catalog. Expect mediocre results on curved bottles; preprocess (crop, contrast).
  - *Tier C, best UX:* send the photo to an LLM vision model and ask it for JSON (brand, name, age, ABV, country, cask; for cigars: brand, line, vitola from the band). A raw API key embedded in a public GitHub Pages bundle is exposed to anyone. Mitigations without your own server: (a) each member pastes their own free API key into local settings (stored in localStorage), which is simplest for 7 friends; (b) Firebase's client SDK for Gemini ("Firebase AI Logic", formerly Vertex AI in Firebase) with App Check. That is from my prior knowledge, not verified in this session, and its free-plan eligibility should be checked; (c) a tiny serverless proxy (Cloudflare Worker), which technically is a backend.
- The existing photo feature plus Tier C would give a "snap to add" flow similar to Vivino/Delectable/Cedar at near-zero cost for a group this size.

### Gaps
- Current exact Gemini free-tier image-input quotas (RPM/RPD) could not be confirmed. Check AI Studio.
- No accuracy data for any approach on rum labels or cigar bands.
- Firebase AI Logic availability on the free Spark plan was not verified in this session.

## 3. Personal taste profile, recommendations ("match score"), year-in-review summaries, origin maps, collection completion

### Takeaway
All of these are achievable purely client-side for 7 users and a few hundred items. Vivino's model (predict P(rating ≥ threshold) from your own ratings once you have 5 or more) can be approximated with simple attribute averaging or neighbour-based collaborative filtering. The app already computes member taste similarity, which is the main ingredient. Untappd-style recaps and badges are just aggregations plus a share image.

### Cited Findings
- Vivino Match for You: a minimum of 5 ratings, output as % likelihood of rating ≥ 4 stars, with three bands (70–100 great, 40–70 average, 0–40 low), and inputs from your ratings, reviews and taste-profile preferences, with no quiz — [Vivino: Introducing Match for You](https://www.vivino.com/wine-news/introducing-match-for-you)
- Vivino's taste profile matches users "to styles, regions, and specific wines" — [Vivino App Store](https://apps.apple.com/za/app/id414461255)
- The Untappd year-end recap (Recappd) is accessible without an Insider subscription, according to a third-party guide, and is tied to recap badges and check-in challenges in the event window — [AxeeTech guide](https://axeetech.com/untappd-year-in-beer-uncappd/); [Untappd blog: Recappd check-in 2026 badge](https://untappd.com/blog/new-badge-recappd-check-in-2026/1935)
- Untappd publishes aggregate "Top 10 styles of the year" posts, i.e. community-level recaps as well as personal ones — [Untappd blog: Top 10 styles of 2021](https://untappd.com/blog/the-top-10-styles-of-2021/1390)
- Beanconqueror: daily/weekly/monthly/all-time stats views and optional GPS location saving per entry — [Beanconqueror README](https://github.com/graphefruit/Beanconqueror)
- RumRatings frames its database by origin ("4200 rums from 67 countries"), and origin breadth is a core motivation in this domain — [RumRatings App Store](https://apps.apple.com/us/app/id823214004)

### Inferences
- **Match score implementation (client-side):** for member *m* and item *i*, predict the score as a similarity-weighted average of the other members' scores for *i* (user-based CF using the existing similarity matrix). If nobody has rated *i* (e.g. a wishlist item), fall back to *m*'s average score for items sharing its attributes (country, raw material, cask, age band; for cigars wrapper, country, strength). Show it as a % like Vivino, and require 5 or more ratings before showing it, as Vivino does. With 7 members this is milliseconds of JS.
- **"Taste profile" card per member:** preferred countries/styles (mean score by attribute), average ABV/price of top-rated items, and a flavour-descriptor radar (needs structured flavour tags, see section 1).
- **Collection completion ("passport"):** progress bars such as "rum-producing countries tasted: 14/~40", "Caribbean islands 9/…", "Cuban cigar marques 6/27", "vitolas tried". Gamified completion is the same psychology as Untappd badges. Requires a static reference list in a JSON file.
- **Origin map:** a choropleth of countries tasted (coloured by count or average score), drawn with an inline world SVG/TopoJSON and D3, or Leaflet with free OSM tiles. Fully client-side. Distillery pins only if coordinates are stored. Beanconqueror's GPS-per-entry suggests an optional "where we tasted it" field.
- **Year-in-review:** generate a sequence of story-style cards (canvas → PNG) per member and for the club, and share them via Web Share API Level 2 (files) where `navigator.canShare({files})` is true, otherwise fall back to download.

### Gaps
- No public description of Vivino's actual model internals beyond the user-facing rules above.
- No verified free reference dataset of all rum-producing countries/distilleries or cigar marques was researched.

## 4. Offline-first, push notifications and reminders in PWAs on iOS and Android in 2026

### Takeaway
Offline reading and writing are solved by Firestore's persistent IndexedDB cache plus a service worker for the app shell. Web Push works on iOS 16.4+ **only for Home-Screen-installed web apps** (and not in the EU, where Apple removed standalone PWAs in iOS 17.4, per a vendor blog). On Android it works broadly. However, **sending** a push requires something server-side: Firebase Cloud Functions needs the paid Blaze plan, so a "no backend" app can't do true scheduled push without adding a small serverless piece. Local scheduled notifications (Notification Triggers) never shipped, and Periodic Background Sync is Chromium-only.

### Cited Findings
- **iOS web push** works for sites saved to the Home Screen, not for pages open in Safari. It was added in iOS 16.4, and permission must be requested from a user gesture — [WebKit blog](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados); [Monterail](https://www.monterail.com/blog/pwa-for-apple-ios)
- Safari 18.4 added **Declarative Web Push**. iOS 26 opens Home Screen sites as web apps by default. iOS web notifications show no images or action buttons, but **app icon badges work**. One vendor reports no new Home-Screen web app features in iOS 27 (Sept 2026), but it is a secondary source — [MobiLoud](https://www.mobiloud.com/blog/progressive-web-apps-ios)
- In the EU, Apple removed standalone PWA support in iOS 17.4, so no push there. Note that Apple later reversed this decision in March 2024 (see Gaps), so this vendor claim is likely outdated — [MagicBell](https://www.magicbell.com/blog/pwa-ios-limitations-safari-support-complete-guide)
- iOS subscriptions can "randomly disappear" (an unresolved issue per a developer guide). Re-adding the PWA to the Home Screen fixed notifications for some users — [Webscraft 2026](https://webscraft.org/blog/pwa-pushspovischennya-na-ios-u-2026-scho-realno-pratsyuye?lang=en); [Discourse Meta](https://meta.discourse.org/t/-/394149/1)
- **Sending push:** the Firebase codelab states Cloud Functions for Firebase requires the Blaze plan. FCM web uses VAPID keys, and FCM supports the standard Web Push protocol, so any server holding VAPID keys can send — [Firebase codelab](https://firebase.google.com/codelabs/firebase-cloud-functions); [Chrome blog: Web Push interop wins](https://developer.chrome.com/blog/web-push-interop-wins)
- **Notification Triggers API** (local time-based notifications): origin trial completed, launch "not started", design feedback ongoing — [Chrome docs: Notification Triggers](https://developer.chrome.com/docs/web-platform/notification-triggers)
- **Periodic Background Sync**: Chrome 80+ desktop/Android only, requires an installed app, experimental and not Baseline per MDN — [web.dev](https://web.dev/articles/web-apps/periodic-background-sync); [MDN](https://developer.mozilla.org/docs/Web/API/Web_Periodic_Background_Synchronization_API)
- **Firestore offline (web)**: persistence is off by default. Enable it with `persistentLocalCache({tabManager: persistentMultipleTabManager()})` (single-tab if no manager is given). There is a cache size threshold with LRU cleanup, or `CACHE_SIZE_UNLIMITED`. Docs advise considering trusted devices for sensitive data — [Firebase docs: Access data offline](https://firebase.google.com/docs/firestore/manage-data/enable-offline)
- A January 2025 GitHub issue reports the multi-tab cache sometimes not firing `onSnapshot` (single report) — [firebase-js-sdk #8696](https://github.com/firebase/firebase-js-sdk/issues/8696)

### Inferences
- **Offline-first:** enabling Firestore persistent cache plus a service worker that caches the app shell and photos (Cache API) is a small change and directly addresses the top Untappd complaint (needs a strong connection), which matters at tasting venues and cigar lounges with bad signal. Writes made offline sync automatically when the connection returns.
- **Reminders without a backend (ranked):**
  1. **Calendar export (.ics)** of the voted meeting date: a purely client-side Blob download. Phones then remind natively. Most reliable and works on every OS. Recommended.
  2. **In-app reminders/badges** on open (e.g. "You haven't rated last Friday's 3 rums", "Poll closes tomorrow"), plus the `navigator.setAppBadge()` app icon badge (iOS supports badges for installed web apps per MobiLoud). Client-side.
  3. **True web push**: needs a sender. Options: a free-tier serverless function (Cloudflare Worker, or a GitHub Actions scheduled workflow running `web-push` with VAPID keys stored as repo secrets, which reads Firestore via a service account). This is "almost no backend" but adds secrets management. Firebase Cloud Functions requires Blaze (pay-as-you-go, likely $0 at this scale but needs a card).
  4. Group-chat deep links (WhatsApp/Signal share via the Web Share API) as a social reminder channel. Client-side.

### Gaps
- Exact status of Apple's EU PWA removal: Apple announced removal for iOS 17.4 in Feb 2024 and reversed it in March 2024 (from my prior knowledge, not verified in this session). Treat the MagicBell claim as likely outdated and verify before relying on it.
- Whether the free Firebase Spark plan alone can send FCM messages without any server (no authoritative source found).
- Current exact caniuse numbers for `setAppBadge` were not verified.

## 5. Data visualisation ideas (flavour radar, heatmaps, maps)

### Takeaway
The apps visualise taste as profiles and windows (Vivino taste profile, CellarTracker drinking-window graphics, Beanconqueror live graphs and period stats). For the club, the high-value additions are a flavour/score radar per item and per member, a members × items heatmap, a calendar heatmap of sessions, an origin choropleth, and a "peak window" style chart for open-bottle oxidation or cigar ageing. All are doable with lightweight client-side libraries.

### Cited Findings
- Chart.js radar charts: a single radial scale under `scales.r`, labels per axis, multiple datasets overlayable (e.g. member vs club average) — [Chart.js radar docs](https://www.chartjs.org/docs/latest/charts/radar.html); [Chart.js radial axis](https://www.chartjs.org/docs/latest/axes/radial/)
- CellarTracker added drinking-window visualisation, and users asked for a graphical "optimal/peak window" — [CellarTracker feedback board](https://feedback.cellartracker.com/b/dvdklpm9/feature-ideas)
- Vivino visualises each user's "unique taste" profile — [Vivino: Your Unique Taste Visualized](https://www.vivino.com/wine-news/your-unique-taste-visualized)
- Beanconqueror: live brew graphs with time-slider overlays and daily/weekly/monthly/all-time statistics — [Beanconqueror README](https://github.com/graphefruit/Beanconqueror)
- Untappd's community "Top styles of the year" rankings — [Untappd blog](https://untappd.com/blog/the-top-10-styles-of-2021/1390)

### Inferences
- **Concrete charts for the club app (not present yet):**
  - *Per-item radar*: the existing multi-criteria scores (aroma, taste, finish...) as axes, each member as a translucent polygon. It shows agreement or disagreement at a glance. For cigars: per-third radar.
  - *Member taste radar*: average score by style/country/flavour tag vs the club average.
  - *Members × items heatmap*: a grid coloured by score that reveals the "contrarian" and the "easy rater". Pairs with z-score normalisation per member (a fairer "best of year").
  - *Rating-distribution / rater-bias chart*: each member's score histogram (some members score high, some low). Normalised rankings are a common request in group tastings (inference).
  - *Calendar heatmap* (GitHub-style) of tasting sessions and attendance streaks.
  - *Origin choropleth / bubble map*: countries by count and average score (D3 + world TopoJSON, or Leaflet).
  - *"Drink-soon" timeline*: open bottles with fill level and days since opening, analogous to CellarTracker windows. For cigars, humidor ageing time.
  - *Price-per-point leaderboard*: an extension of the existing scatter showing best value per 10 points.
- Library choice: Chart.js (radar, bar, bubble) is small and works without a build step via CDN. D3 only for the map, or a pre-rendered SVG world map coloured via CSS to avoid heavy dependencies.

### Gaps
- Could not view Vivino's actual taste-visualisation design. No 2024–2026 review data on which chart types users prefer.
