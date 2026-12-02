# CLAUDE.md – Klubová aplikace (klub-app / Degustační klub)

> Předávací shrnutí pro navazující vývoj. Ověřeno proti kódu v repu ke 2. 12. 2026 (`app.js` s `?v=66`). Repo je **veřejné**: nikdy sem nepiš PINy, hesla, tokeny ani servisní klíče.

## 1. Účel a role

PWA pro rumový a doutníkový degustační klub: katalog rumů a doutníků s fotkami, hodnocení členy, statistiky, wishlist, humidor (zásoba a kouření doutníků), účet klubu (zvlášť rumy a doutníky), domlouvání termínů, evidence účasti a log změn.

Ostrá appka běží na https://degustace-dar.github.io/klub-app/. Návody pro uživatele jsou v `docs/`.

Role se určují PINem v `checkPin()` (`app.js`):
- **Host**: sdílený PIN (`GUEST_PIN_HASH`). Jen čtení, záložky Hodnotit a Účet jsou skryté.
- **Člen**: osobní PIN vázaný na jméno (`MEMBER_PIN_HASHES`). Hodnotí jen za sebe, přidá kandidáta na wishlist, zapíše vykouření, hlasuje v termínech, vidí „Moje statistika“.
- **Správce**: člen uvedený v `PERM_SPRAVCI` (teď Broněk, Libor). Katalog (přidat, upravit, fotky), účet, termíny, účast, členové, Excel export.
- **Mazání**: člen uvedený v `PERM_MAZANI` (teď **také Broněk i Libor**, stejně jako správci). Mazání rumů, doutníků a položek wishlistu a import DB ze zálohy.
- **Super admin**: samostatný PIN (`APP_PIN_HASH`) nastaví `isAdmin = true` a dá plný přístup bez jména (v logu je veden jako „Admin“). Má navíc hodnocení za kohokoli, ruční JSON export, stažení noční zálohy, přehled změn a slučování překlepů.

Oprávnění kontroluje `hasPerm(names) = isAdmin || (currentUser && names.includes(currentUser))`.

## 2. Architektura

- **Soubory**: žádný build krok ani bundler, ale appka **není jeden soubor**:
  - `index.html` a `index-test.html`: kostra DOM a `<script>` s `FIREBASE_CONFIG`, `PIN_SALT`, hashi PINů (ostrá navíc `APP_CHECK_KEY`).
  - `app.js` (~5000 řádků): veškerá logika, **sdílená oběma HTML**.
  - `style.css`: vzhled (světlý a tmavý režim), sdílený.
  - `seed-data.js`: výchozí data, načítá ho jen `index-test.html`.
  - `chart.min.js`: lokální Chart.js 4.4.1. Z CDN se tahají Firebase, SheetJS (Excel) a SortableJS (řazení wishlistu).
  - `vendor/`: přibalené knihovny načítané až při potřebě (`loadScriptOnce`): mapa (`chartjs-chart-geo` + `countries-50m.json`) a čtečka čárových kódů pro prohlížeče bez vestavěného `BarcodeDetector`, tj. iPhone (`barcode-detector` ponyfill + `zxing_reader.wasm`). Verze a licence jsou ve `vendor/README.md`.
  - `sw.js`, `manifest.json`, ikony: PWA.
  - `scripts/backup.mjs` a `.github/workflows/backup.yml`: noční záloha. `backups/` je její výstup.
- **Data**: Firebase Firestore přes **compat SDK v12.18.0** (`firebase.firestore()`, API ve stylu v8, ne modulární). Kolekce:
  - `rums`: katalog rumů **i doutníků**, rozlišených polem `typ: 'rum'|'doutnik'`.
  - `ratings` (hodnocení rumů) a `cigar_ratings` (doutníky). Vazba na člena je přes jméno v poli `clen`, ne přes id.
  - `ledger` (účet rumy) a `ledger_doutniky`.
  - `wishlist` (pole `typ`, `stav`, pořadí).
  - `cigars`: humidor, tedy fyzická zásoba. Nákupy jsou v poli `nakupy`. Pozor, to **není** katalog doutníků.
  - `cigar_log`: kdo co vykouřil.
  - `termin_ucastnici` a `termin_kola` (odpovědi v mapě `odpovedi[jmeno][datum]`, finální datum ve `vybrano`).
  - `ucast`, `members`, `activity_log` (zapisuje `logChange()`).
  - `meta`: seed příznaky a `last_db_export`.
  - Kritéria hodnocení: `RUM_CRIT` (5 × max 20) a `CIGAR_CRIT` (7 kritérií).
  - Nepovinná pole (12/2026): `chute` u hodnocení (pole textů z `CHUTE_SLOVNIK`, zvlášť rum a doutník; skupiny = osy paprskového grafu) a `ean` u položky v `rums` (čárový kód, unikátní napříč katalogem).
- **Odvozené funkce bez ukládání** (sekce „NOVÉ FUNKCE" v `app.js`): odhad „shoda pro tebe" (`predictForItem` / `predictForWish`, kolaborativní filtrování přes Pearsonovu korelaci, od `PRED_MIN_OWN` = 5 vlastních hodnocení), degustační večery (`tastingSessions`, Kendallovo W), úrovně a odznaky (`computeBadges`), pas zemí a mapa. Zápis zemí se pro tyto funkce sjednocuje tabulkou `COUNTRY_TABLE` (aliasy, ISO kódy); data v DB se nemění. Nová země bez záznamu v tabulce se zobrazí bez vlajky a mimo mapu – doplň ji do tabulky.
- **Fotky**: Firebase Storage, cesty `rum-photos/<id>-<ts>.jpg`, `cigar-photos/…` a `wish-photos/…`. URL se ukládá do pole `foto` v `rums`, `cigars` nebo `wishlist`. Pipeline: `cropPhoto()` otevře **ruční ořezové UI** (`runCropUI`), do kterého `detectContentBbox` (heuristika barevného kontrastu, blur 2px) předvyplní výřez. Pak zmenšení na **max 800 px** na delší straně a JPEG **q = 0,74**. Bez Storage appka hlásí „Fotky nejsou zapnuté…“ a funguje dál.
- **Přihlášení (PIN)**: `signInAnonymously()` slouží jen k tomu, aby Firestore pravidla (`request.auth != null`) pustila appku dál. Identita je čistě aplikační: v HTML jsou **jen hashe** `SHA-256(PIN + PIN_SALT)`. Nový hash se vyrobí v konzoli příkazem `await pinHash("…")` a vloží do **obou** HTML. Po přihlášení se role uloží do `localStorage.rumklub_session` a platí, dokud uživatel appku nezamkne (`lockApp()`). Po 3 špatných pokusech následuje zámek na 15 minut (jen v daném prohlížeči).
- **App Check**: ostrá appka aktivuje reCAPTCHA Enterprise (`APP_CHECK_KEY`). Ve Firebase je zatím jen v monitorovacím režimu.
- **Offline**: `db.enablePersistence({synchronizeTabs:true})`. Data se odebírají živě přes `onSnapshot` v `subscribeAll()` a vykreslují přes `rerenderActive()`.
- **Zálohy**:
  - **Noční GitHub Action** `backup.yml`: cron 02:23 UTC + ruční spuštění (Actions → „Záloha databáze“). Spustí `scripts/backup.mjs` (firebase-admin, secret `FIREBASE_SA_KEY`, volitelně variable `STORAGE_BUCKET`). Ten uloží `backups/db/klub-RRRR-MM-DD.json` a zrcadlo Storage do `backups/photos/`, prořeže staré zálohy (nechá 30 dní + 1. den v měsíci) a bot je commitne přímo do `main`.
  - **V appce** (Info): Excel export (správce), ruční JSON export (admin, zapíše `meta/last_db_export`), stažení poslední noční zálohy z GitHubu (admin) a import JSON (`PERM_MAZANI` i admin).
  - Formát JSON (`_export: 'rum-klub-db'`, `_version: 1`) je stejný pro ruční export i noční zálohu.
  - Seznam kolekcí je na dvou místech: `DB_EXPORT_COLLECTIONS` v `app.js` a `COLLECTIONS` v `backup.mjs` (ten má navíc `meta`).
  - Časové kopie `index_*.html` se už nedělají. Verzování řeší git a `.gitignore` je ignoruje.
- **Service worker** (`sw.js`): minimální a **bez cachování** (`skipWaiting`, `clients.claim`, prázdný `fetch` listener). Slouží jen k instalovatelnosti. Nové verze `app.js` a `style.css` se vynucují parametrem `?v=N` v obou HTML.
- **PWA**: `manifest.json`, ikony 192/512 + maskable + `apple-touch-icon`, iOS meta tagy. Vše je commitnuté v repu.

## 3. Nasazení

- GitHub Pages z repa `Degustace-DaR/klub-app`, větev `main`, kořen repa (podle `README-NASAZENI.md`; nastavení Pages jsem přes API ověřit nemohl). Push do `main` = nasazeno za 1–2 minuty.
- **`index.html`** = ostrá verze, projekt `degustace-dar`, s App Check.
- **`index-test.html`** = testovací verze, projekt `degustace-dar-test`. Od ostré se liší v `FIREBASE_CONFIG`, `<title>`, červeném pruhu „🧪 TESTOVACÍ VERZE“, **chybějícím App Check** a načítání `seed-data.js`. Hashe PINů jsou stejné. `storageBucket` je v konfiguraci vyplněný. Jestli je Storage v testovacím projektu skutečně zapnutý, z kódu ověřit nejde.
- Logiku a vzhled obě verze **sdílí** (`app.js`, `style.css`). Ručně se synchronizuje jen `<script>` blok s konfigurací a hashi PINů a čísla `?v=`.
- Testovací DB se plní ze `seed-data.js` (při prvním startu) nebo importem JSON zálohy z ostré appky.

## 4. Důležitá rozhodnutí a proč

- **PIN místo plného Firebase Auth**: jednoduché UX pro malý klub, žádné účty a hesla. Cena: slabé zabezpečení (kap. 6).
- **Zabezpečení je vědomě odložené** (rozhodnutí uživatele 2. 12. 2026): appka je bodovací web pro ~7 kamarádů a rizika z kap. 6 jsou akceptovaná. Neřeš je a nenavrhuj, dokud o to uživatel sám nepožádá. Platí jen pravidlo nepřidávat do repa nové tajné údaje.
- **Hashe PINů místo čitelných PINů** ve zdroji. Chrání proti náhodnému přečtení, ne proti cílenému útoku (kap. 6).
- **Jedna kolekce `rums` pro rumy i doutníky** (`typ`): doutníky přibyly později a převzaly katalog, hodnocení i wishlist. Humidor (`cigars`) je samostatná evidence zásoby.
- **Oddělené účty** `ledger` a `ledger_doutniky`: dvě samostatné kasy.
- **Rozdělení na `app.js` a `style.css`**: aby ostrá a testovací verze nemusely duplikovat celý kód, jen konfiguraci.
- **Testovací appka = samostatný Firebase projekt**: import a seed nemůžou poškodit ostrá data.
- **Foto v přirozeném poměru stran**, ne v boxu s `object-fit: cover`. Lahve a doutníky jsou úzké a vysoké.
- **Auto-ořez je heuristika, ne ML**, a jen předvyplní výřez, který uživatel ručně doladí. U tmavého předmětu na tmavém pozadí selhává (fyzikální limit).
- **Zmenšení na 800 px / JPEG 0,74**: malé soubory pro mobilní data a free tier Storage.
- **Service worker bez cache**: zastaralá data by byla horší než nutnost být online.
- **Zálohy do gitu přes GitHub Action**: historie zdarma, přímo importovatelný formát, fotky i mimo Firebase.

## 5. Stav

**Hotovo**: katalog rumů a doutníků, fotky s ořezem, hodnocení (včetně „degustačního sezení“ z účasti), kontrola duplicit a překlepů v názvech a původu (admin nástroje, slučování), převod wishlist → katalog a řazení wishlistu tažením, humidor, oba účty, termíny s exportem `.ics`, účast (vzniká automaticky z vybraného termínu), log změn s filtrem, sdílecí obrázek karty, statistiky (Nej rum roku, shoda vkusu, rozpory, výrobci, cena/kvalita, „Moje statistika“), **2 grafy Chart.js: scatter cena/hodnocení a čárový graf vývoje hodnocení členů v čase** (radar v kódu není), hromadné doplnění data a ceny, světlý a tmavý režim, offline persistence, PWA, noční zálohy přes GitHub Actions, testovací prostředí.

**Rozdělané**: vynucení App Check a zpřísnění Firestore a Storage pravidel. App Check zatím běží jen v monitorovacím režimu (podle `docs/navod-admin.md`).

**Hotovo 12/2026**: chuťové značky s paprskovým grafem, odhad „shoda pro tebe", statistika degustačních večerů a rozložení známek, úrovně a odznaky, pas zemí s mapou, čárové kódy (skener v Katalogu, pole EAN).

**Jen nápad / neověřeno**: automatické testy (výpočty nových funkcí byly ověřeny jednorázově v Node nad zálohou, UI v Playwright s atrapou Firebase; skripty nejsou v repu). Připomínka zálohy: `meta/last_db_export` se zapisuje, ale appka ji nikde nečte, takže upozornění na zálohu v UI teď není.

## 6. Známé chyby a slabá místa

Bezpečnost (podle závažnosti):
1. **Všechny aktuální PINy jsou čitelně v historii gitu** (staré verze `index*.html` z 2.–8. 9. 2026 s konstantami `APP_PIN`, `GUEST_PIN`, `MEMBER_PINS`; super-admin PIN byl i v `docs/navod-admin.md` do 2. 12. 2026). Ověřeno 2. 12. 2026: všech 8 platných PINů odpovídá uniklým hodnotám. **Dokud se PINy nezmění, hashe nic nechrání.** Z aktuálních souborů je PIN odstraněný, historie zůstává.
2. **Zálohy jsou veřejné**: `backups/db/*.json` (účet, hodnocení, jména, log) a `backups/photos/` leží ve veřejném repu a servíruje je i GitHub Pages. Každé zpřísnění pravidel databáze je bez toho zbytečné.
3. **Roli jde podvrhnout bez PINu**: appka věří `localStorage.rumklub_session`. Stačí tam zapsat `{"role":"admin"}`. Stejně funguje starý klíč `rumklub_pin_ok = '1'`.
4. **Hashe PINů se prolomí hrubou silou za zlomek sekundy** (krátké číselné PINy, veřejná sůl). Lockout je jen v localStorage.
5. **Firestore pravidla** (`request.auth != null`) pustí ke čtení i zápisu kohokoli s anonymním přihlášením. Role vynucuje jen klientský JS a App Check zatím nic neblokuje.

Funkční a údržba:
- **„Nejdřív test“ není izolované**: `app.js` a `style.css` jsou sdílené a Pages nasazuje z `main`. Push změny logiky jde okamžitě i do ostré appky. Testovat je potřeba lokálně nebo ve větvi.
- **Import DB není úplná obnova**: přepíše jen dokumenty ze souboru, novější zůstanou, fotky se neobnoví. Text „Přepíše VŠECHNA data“ je nepřesný.
- **Jména členů jsou natvrdo na mnoha místech**: `MEMBER_PIN_HASHES`, `PERM_SPRAVCI`, `PERM_MAZANI`, `TERMIN_MEMBER_ORDER`, `UCAST_KNOWN_PEOPLE` (navíc „Michal“), `CLUB_MEMBER_ORDER` (navíc „Host 1/2“). Hodnocení se párují podle jména, takže přejmenování člena rozbije vazby.
- Po vynucení App Check v testovacím projektu přestane `index-test.html` fungovat (App Check nemá).
- `maybeSeed*()` a migrace `migrateTerminyNames()` běží při každém startu, i když už dávno nejsou potřeba.
- Žádné automatické testy ani mock Firestore v repu.
- `docs/navod-admin.md` odkazuje na neexistující `memory/security.md`. `README-NASAZENI.md` je z doby prvního nasazení: Excel export popisuje v záložce Klub (je v Info) a seznam souborů je neúplný.
- Auto-ořez je nespolehlivý u nízkokontrastních fotek. Ruční korekce v ořezovém UI to řeší.
- `app.js` je jeden soubor s ~5000 řádky, HTML skládané přes `innerHTML` a inline `onclick`. Uživatelské texty vždy prožeň přes `esc()`.

## 7. Pravidla pro další práci

- Komunikuj česky, stručně.
- Před větší úpravou navrhni krátký plán (3–5 bodů) a počkej na souhlas.
- Než něco změníš, podívej se do kódu, jak je to teď řešené. Neházej kód naslepo.
- Kód piš celý a funkční, ne úryvky s „...“.
- **Nejdřív test**: ověř změnu lokálně proti `index-test.html` (např. `python3 -m http.server`) nebo ve větvi. Do `main` pushuj až po potvrzení. Pamatuj, že `app.js` a `style.css` se tím mění i v ostré appce.
- **Záloha před větší změnou**: ověř, že doběhla noční záloha, nebo ji spusť ručně, případně udělej ruční JSON export z appky. Import do ostré DB jen s výslovným souhlasem uživatele. Soubory verzuje git (commit před změnou), časové kopie HTML se nedělají.
- Po změně `app.js` nebo `style.css` zvyš `?v=` v `index.html` **i** `index-test.html`.
- Nová kolekce = přidat ji do `subscribeAll()`, `DB_EXPORT_COLLECTIONS`, `COLLECTIONS` v `scripts/backup.mjs` a případně do Excel exportu.
- Nový člen nebo nová role = projít všechny natvrdo zapsané seznamy jmen (kap. 6).
- Noční bot pushuje do `main`, proto před pushem `git pull --rebase origin main`.
- Nikdy nedávej PINy, hesla ani API tajemství do commitovaných souborů. Firebase web konfigurace a reCAPTCHA site key veřejné být smí.
