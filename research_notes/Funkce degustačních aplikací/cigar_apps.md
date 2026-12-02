# Cigar apps: humidor management, rating and journaling (status as of Dec 2026)

> Method note: app-store and vendor pages (apps.apple.com, play.google.com, mwm.ai, cigarjournal.io, getcigarai.com, cigarista.app) could not be fetched from this session (DNS blocked). All findings come from web-search result snippets of those pages. Feature claims are mostly vendor marketing, and many "best apps 2026" roundups are written by competing apps (Cigarro, Cigarista, aficio). Nothing below was confirmed by fetching a full page.

## 1. Which apps exist and are active in 2024–2026

### Takeaway
The market in 2025–2026 is fragmented, with many new indie and AI-driven iOS apps (Cedar, My Humidor, Humidor Journal Pro, Puro, ACJ, Ember, Cigarino, Vitola, Cigarista, Cigarro). Older names have changed: Cigar Scanner is still updated, Cigar Dojo became a web PWA, and the Boveda Butler sensor was discontinued and revived as CI Smart Sensor. "Cigar Boss" could not be found.

### Cited Findings
- **Cigar Scanner (The Cigar Lab Co.)**: still active. Google Play listing last updated 9 Oct 2025 and APKPure shows an Oct 2025 build — [similarweb](https://www.similarweb.com/app/google/com.ionicframework.cigarscanner238202); [APKPure](https://apkpure.com/cigar-scanner/com.ionicframework.cigarscanner238202/amp). The AppAdvice iOS snapshot (v30.2.4, May 2020) is stale — [AppAdvice](https://appadvice.com/app/cigar-scanner/1022032215)
- **Cigar Dojo / Dojoverse**: left the app stores and is now a PWA at dojoverse.com, usable on mobile and desktop. It reported 4,000+ (later 6,000+) cigars to check into as of April 2025 — [Cigar Dojo](https://cigardojo.com/2020/09/introducing-cigar-dojo-app-dojoverse/); [cigardojo.com tag](https://cigardojo.com/tag/dojoverse/)
- **Boveda Butler**: discontinued (around 2021). Cigars International took over the app in Feb 2023 and renamed it **CI Smart Sensor**, sold only through CI. Existing sensors keep working — [Cigar Inspector](https://cigarinspector.com/news/boveda-discontinues-its-butler/); [halfwheel](https://halfwheel.com/tag/boveda-butler); [Boveda help](https://help.bovedainc.com/boveda_butler); [App Store CI Smart Sensor](https://apps.apple.com/us/app/id1281682435)
- **"Cigar Journal" naming clash**: cigarjournal.io ("Cigar Journal 2026 — Log Smokes, Rate by Thirds, Track Your Collection") is an app. Cigar Journal (cigarjournal.com) is a magazine — [cigarjournal.io](https://cigarjournal.io/); [cigarjournal.com](https://www.cigarjournal.com/?p=39497). An Android app "Cigar Vault: Journal & Humidor" uses package com.cigarjournal — [Google Play](https://play.google.com/store/apps/details?id=com.cigarjournal&hl=en_US)
- **Cigar Boss**: no app listing was found. It is mentioned only in one 2026 roundup next to "Virtual Humidor" (limited device availability) — [Google Sites roundup](https://sites.google.com/view/topcigartrackingappsforiphone/)
- **Active 2025–2026 apps** seen in listings and roundups:
  - My Humidor – Cigar Journal: 4.8★ from 402 ratings. Reviews mention a limited database and occasional crashes — [appshunter](https://appshunter.io/ios/topics/cigar-journal); [justuseapp](https://justuseapp.com/en/app/6639582700/my-humidor-cigar-journal/reviews)
  - Humidor Journal Pro — [App Store](https://apps.apple.com/us/app/humidor-journal-pro/id6751737114)
  - Humidor Companion (v3.3 added photos to session notes) — [App Store](https://apps.apple.com/app/id6746168210)
  - Ember: AI Cigar Companion ($3.99/month, $39.99/year, $59.99 lifetime) — [App Store](https://apps.apple.com/app/id6761503587)
  - ACJ (Aficionado Cigar Journal) — [App Store](https://apps.apple.com/us/app/acj/id6760037648)
  - Cedar: Cigar Scanner & Tracker ($17.99/year, free tier capped at 20 cigars) — [AppBrain](https://www.appbrain.com/appstore/cedar-cigar-scanner-tracker/ios-6775632277); [psbios roundup](https://psbios.com/top-cigar-tracker-apps-for-iphone-in-2026/)
  - Puro — [App Store](https://apps.apple.com/ca/app/cigar-scanner-tracker-puro/id6760948482)
  - Cigarino (free tier capped at 10 cigars, multiple humidors) — [App Store](https://apps.apple.com/us/app/cigarino-cigar-humidor-log/id6753719901)
  - Vitola: Cigar Finder — [App Store](https://apps.apple.com/us/app/vitola-cigar-finder/id6768809356)
  - Vitolá (social/clubs) — [Google Play](https://play.google.com/store/apps/details?id=com.vitola.app&hl=en_US)
  - Cigarista — [cigarista.app](https://cigarista.app/)
  - Cigarro (web app) — [cigarroapp.com](https://cigarroapp.com/the-best-cigar-apps-in-2026/)
  - Cigar Geeks (Android, syncs with its website) — [Google Play](https://play.google.com/store/apps/details?id=com.cigargeeks.android)
  - Crowned Leaf — [crownedleaf.net](https://crownedleaf.net/)
  - CigarSnap — [cigarsnap.app](https://cigarsnap.app/)
  - Boxpressd — [boxpressd.com](https://boxpressd.com/cigar-journal)
  - iHumidor Pro — [App Store](https://apps.apple.com/gb/app/ihumidor-pro/id1048734997)
  - Cigar Oasis My Smart Humidor (hardware app) — [App Store](https://apps.apple.com/us/app/id1437357033)

### Inferences
- Cigar Dojo running as a PWA is a useful precedent for our own PWA approach.
- Many 2025–2026 entrants are small AI-powered indie apps, so their long-term survival is uncertain.

### Gaps
- Exact last-update dates for most iOS apps could not be verified because the store pages were blocked.
- No Reddit r/cigars threads came up in search, so community consensus is unverified.

## 2. Humidor features (environment logging, sensors, ageing, value, alerts)

### Takeaway
The standard set is: multiple humidors, inventory value and spend, ageing/rest countdown with a "ready date", movement history, and CSV export. Sensor integration exists in two forms. Apps either read third-party Bluetooth hygrometers (Govee in Humidor Journal Pro) or sell their own hardware (Cigar Scanner gateway, CI Smart Sensor, Cigar Oasis). Out-of-range alerts are the main sensor feature.

### Cited Findings
- **Humidor Journal Pro**:
  - Links Govee H5100, H5110 or H5174 sensors to any humidor (up to two per humidor) — [App Store](https://apps.apple.com/us/app/humidor-journal-pro/id6751737114)
  - Tracks brand, blend, size, origin, construction, ageing, costs and URLs. Exports CSV "for spreadsheets or insurance records" — [mwm.ai](https://mwm.ai/apps/humidor-journal-pro/6751737114); [App Store](https://apps.apple.com/us/app/id6751737114)
  - "Ask My Humidor" answers plain-language questions (counts, value, spend, ratings, environment) from on-device data. The AI features need a Gemini or OpenAI key — [App Store](https://apps.apple.com/us/app/humidor-journal-pro/id6751737114)
- **Cigar Scanner**:
  - Unlimited humidors, a stock count, inventory value and a report of "all moves that occurred in your humidor(s)" — [AppAdvice](https://appadvice.com/app/cigar-scanner/1022032215)
  - Alerts when temperature or humidity leave a preset range, and even when the humidor is opened. Uses its own gateway and sensor — [AppAdvice](https://appadvice.com/app/cigar-scanner/1022032215)
- **CI Smart Sensor (ex-Boveda Butler)**: a Bluetooth sensor that reports temperature and humidity to the phone. The app is free but needs the sensor — [psbios roundup](https://psbios.com/top-cigar-tracker-apps-for-iphone-in-2026/); [halfwheel](https://halfwheel.com/tag/boveda-butler)
- **Cigar Oasis My Smart Humidor**: app for Cigar Oasis electronic humidifiers — [App Store](https://apps.apple.com/us/app/id1437357033)
- **Ageing and rest tracking**:
  - Cigar Humidor Tracker Log lets you set a rest period per cigar and watch a countdown — [App Store](https://apps.apple.com/cm/app/cigar-humidor-tracker-log/id6778327860)
  - Cigarro sets a default one-month rest when a cigar is logged — [cigarroapp.com](https://cigarroapp.com/)
  - Humidor (myhumidor.io) calculates a ready date and shows ageing progress bars — [myhumidor.io](https://www.myhumidor.io/)
  - Cigar AI calculates continuous resting days and notifies you when sticks enter their "prime smoking window" — [getcigarai.com](https://www.getcigarai.com/humidor-tracker/)
  - Youmidor tracks value and ageing status — [mwm.ai](https://mwm.ai/apps/youmidor/6779394656)
- **Humidor: Cigar Tracker**: multiple humidors, collection insights (total size, top brands, estimated value), humidity reminders and smoke-session timers — [mwm.ai](https://mwm.ai/apps/humidor-cigar-tracker/6782221804)

### Inferences
- For a club PWA, the easiest sensor path is manual or periodic logging of humidity and temperature with a chart and out-of-range warning. Govee and other Bluetooth sensors need native apps or vendor cloud APIs, so a PWA cannot read them directly.
- Rest timers ("purchased on X, ready from Y"), inventory value and a movement log map directly onto the club's existing purchases and consumption data.

### Gaps
- No app was found with explicit low-stock alerts. This is a gap in the market rather than a confirmed feature.
- Whether Govee or SensorPush offer cloud APIs a PWA could use was not researched.

## 3. Rating and journal structure (thirds, flavour wheels, pairing)

### Takeaway
Two structural ideas we lack are common: **per-third ratings and notes** (cigarjournal.io, Boxpressd, CigarSnap) and **flavour-wheel tagging** (Puro, Cigar AI). **Drink-pairing logging** is explicit in Puro (whisky, rum, coffee, wine) and in cigarjournal.io's paid tier. Live session timers are also widespread.

### Cited Findings
- **cigarjournal.io**: rating by thirds. You record brand, vitola and wrapper, then rate each third separately. Drink and food pairing logging is in the paid tier — [cigarjournal.io](https://cigarjournal.io/)
- **Puro**: the free tier includes a flavour wheel (reportedly expanded to 18 flavours), ratings, session notes and drink-pairing notes (whisky, rum, coffee, wine) — [App Store](https://apps.apple.com/ca/app/cigar-scanner-tracker-puro/id6760948482)
- **Cigar AI**: interactive flavour wheel and a beverage-and-cigar pairing calculator. You pick a drink (bourbon, rye, espresso, stout) and a strength tier — [getcigarai.com](https://www.getcigarai.com/)
- **Cigar Sommelier**: tasting journal and pairing assistant (paid). It uses Claude AI to identify cigars — [cigarsommelier.club](https://cigarsommelier.club/)
- **Boxpressd**: timeline smoke sessions with notes and ratings at each stage of the cigar — [boxpressd.com](https://boxpressd.com/cigar-journal)
- **CigarSnap**: tasting sessions with a burning-cigar visual that tracks progress through each third, time estimates and session archives — [cigarsnap.app](https://cigarsnap.app/)
- **ACJ**: live session timer on the Lock Screen and Dynamic Island. Premium includes Blind Tasting and a Blind Tasting Coach — [App Store](https://apps.apple.com/us/app/acj/id6760037648)
- **aficio**: logging built around a full-screen timer during the smoke — [aficio.app](https://aficio.app/en/guides/best-cigar-journal-apps)
- **Humidor Companion**: session log with tasting notes, ratings, "reflections" and photos (v3.3) — [App Store](https://apps.apple.com/app/id6746168210)
- **Cigar Dojo**: thumbs up/down check-ins feed each cigar's overall rating, with belts, badges and points as gamification — [cigardojo.com](https://cigardojo.com/2020/09/introducing-cigar-dojo-app-dojoverse/)
- **Pairing theory** (useful for designing a pairing field): complementary pairings enhance shared notes, while contrast pairings are distinctly opposite — [After Action Cigars](https://afteractioncigars.com/blogs/cigar-pairing-101/advanced-cigar-pairing); [flavour wheel explainer](https://afteractioncigars.com/blogs/education/what-is-the-cigar-flavor-wheel)

### Inferences
- The club already rates rums and cigars separately. A "pairing session" that links one cigar rating and one rum rating, with a pairing score (complement vs contrast), would be distinctive. Only Puro and cigarjournal.io have something close, and neither targets rum specifically.
- Per-third tasting notes could sit alongside the 7 existing criteria as optional notes rather than replace them.

### Gaps
- Exact field schemas (which flavour categories each wheel uses) could not be read from the blocked pages.

## 4. Band scanning, databases and public data sources

### Takeaway
Band and photo recognition is now standard. Older apps use their own image matching (Cigar Scanner), while newer ones use general LLM vision models (Humidor Journal Pro with Gemini/OpenAI, Cigar Sommelier with Claude). Databases range from about 6,500 to 52,000 entries with wrapper/binder/filler and vitola specs. No open, free cigar database API was found.

### Cited Findings
- **Cigar Scanner**:
  - "Patented cigar recognition algorithm" — [AppAdvice](https://appadvice.com/app/cigar-scanner/1022032215)
  - Database of 11,000+ references — [psbios roundup](https://psbios.com/top-cigar-tracker-apps-for-iphone-in-2026/)
  - A reviewer says results include manufacturer, origin, strength, wrapper, binder, filler, length, ring gauge and shape. Mainstream brands are complete, but boutique releases may be missing — [Simply Stogies](https://simplystogies.com/cigar_scanner_app_review/)
  - Related band-matching patent: US 9519962 — [patent PDF](https://patentimages.storage.googleapis.com/41/84/f9/4dbce3d2bf5ee4/US9519962.pdf)
- **Cigarbase**: AI scanner said to work on partial bands, aged wrappers and even bare cigars. Claims 52,000+ cigars. Core scanning is free, with a paid tier for unlimited scans — [cigarbase](https://cigarbase-web.pages.dev/)
- **Vitola: Cigar Finder**: band scan returns wrapper, binder, filler, origin, format and strength from 6,500+ entries. Premium unlocks unlimited IDs — [Google Play](https://play.google.com/store/apps/details?id=app.vitola.app&hl=en_US)
- **Humidor Journal Pro**: snap a photo and AI identifies the cigar and fills in the details (needs a Gemini or OpenAI key) — [App Store](https://apps.apple.com/us/app/humidor-journal-pro/id6751737114)
- **cigarvault.site**: web cigar database listing wrapper, binder and filler down to origin and leaf, with each vitola's length, ring gauge and shape — [cigarvault.site](https://cigarvault.site/cigar-database)
- **Open-source examples**: kphuff88/cigar-journal (photograph bands, log tasting notes) — [GitHub](https://github.com/kphuff88/cigar-journal); jcarmody/cigar — [GitHub](https://github.com/jcarmody/cigar)

### Inferences
- For 7 users, using an LLM vision call to fill in the brand/line/vitola/wrapper/binder/filler form from a band photo (the Humidor Journal Pro approach) is more realistic than licensing a database.

### Gaps
- No public, free cigar data API was confirmed. The databases above are proprietary or have unclear licences.

## 5. Social and club features (shared humidors, events, sessions)

### Takeaway
No app was found with a genuinely shared, multi-user humidor. Sync is always per account, which makes the club's existing shared humidor rare. Club and event features exist in Vitolá (clubs, meetups, RSVP, club feed), Crowned Leaf (group blind tastings with a reveal) and Vitola Finder/Cigario (lounge maps, community events).

### Cited Findings
- **Vitolá**:
  - Start or join clubs, host meetups, RSVP, post in a club feed, plus a digital humidor — [Google Play](https://play.google.com/store/apps/details?id=com.vitola.app&hl=en_US)
  - Free plan: 1 club and 1 humidor. Premium removes the limits and adds advanced club and event tools. Real-time cloud sync for posts, clubs and humidor — [Google Play](https://play.google.com/store/apps/details?id=com.vitola.app&hl=en_US)
- **Crowned Leaf**: group blind tastings. Players rate a cigar without knowing the brand, which is revealed at the end. Custom blind tastings are paid — [crownedleaf.net](https://crownedleaf.net/)
- **ACJ**: Blind Tasting and Blind Tasting Coach (premium) — [App Store](https://apps.apple.com/us/app/acj/id6760037648)
- **Vitola: Cigar Finder**:
  - Lounge, bar and tobacconist map with member comments, address and hours. Users can add venues — [App Store](https://apps.apple.com/us/app/vitola-cigar-finder/id6768809356)
  - Private or public community reviews, plus a wishlist — [Google Play](https://play.google.com/store/apps/details?id=app.vitola.app&hl=en_US)
- **vitola.online**: live virtual lounge rooms and a "find a lounge nearby" feature — [vitola.online](https://vitola.online/)
- **Cigario**: community events, a quiz, and a journal with timer — [cigarioapp.netlify.app](https://cigarioapp.netlify.app/)
- **Cigar Scanner**: share scanned, smoked and reviewed cigars with other users — [AppAdvice](https://appadvice.com/app/cigar-scanner/1022032215)
- **No shared humidor anywhere**:
  - Cigarista syncs the humidor only across one user's devices — [cigarista.app](https://cigarista.app/)
  - Cigarino's Family Sharing covers purchases, not the humidor — [App Store](https://apps.apple.com/us/app/cigarino-cigar-humidor-log/id6753719901)
  - A Cigar Geeks review says humidor sync runs only one way — [Google Play](https://play.google.com/store/apps/details?id=com.cigargeeks.android)
  - The Cigar Log open-source app supports several local users on one device without sync — [GitHub](https://github.com/kphuff88/cigar-journal)
- **Cigar Dojo**: gamification (belts, badges, points) on check-ins — [cigardojo.com](https://cigardojo.com/2020/09/introducing-cigar-dojo-app-dojoverse/)

### Inferences — candidate features the club app lacks (synthesised from the above)
1. **Blind-tasting mode**: hide the cigar or rum identity until all members submit, then reveal (Crowned Leaf, ACJ).
2. **Session/event object**: date, attendees, which cigars and rums, RSVP (Vitolá), with a live timer and thirds progress (CigarSnap, ACJ).
3. **Per-third notes** plus a **flavour-wheel tag picker** (cigarjournal.io, Puro, Cigar AI).
4. **Cigar + rum pairing record** with a pairing score (Puro, cigarjournal.io paid tier).
5. **Rest/ageing countdown** from purchase date, with a "ready to smoke" badge (myhumidor.io, Cigar AI, Cigarro).
6. **Humidor climate log**: manual RH/°C entries, chart and out-of-range warning (Cigar Scanner, Humidor Journal Pro). Optionally a sensor bridge later.
7. **Inventory value, spend per member and movement log** (Cigar Scanner, Humidor: Cigar Tracker), plus **CSV export for insurance**.
8. **AI band-photo autofill** of catalog fields (Humidor Journal Pro, Vitola, Cigarbase).
9. **Natural-language "ask the humidor"** queries (Humidor Journal Pro).
10. **Gamification**: badges for check-ins and streaks (Cigar Dojo).
11. **Low-stock alerts**: not found in any app. Would be a differentiator.

### Gaps
- Implementation details of Vitolá events (recurrence, attendance tracking) could not be read.
- Whether Crowned Leaf scoring aggregates per group could not be verified.
