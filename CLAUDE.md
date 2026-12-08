# CLAUDE.md — kontext projektu pro Claude Code

## Co to je
Automatický pipeline, který **1× denně** projde zpravodajské zdroje napříč
jazyky a publikuje kandidátské zprávy o Romech ve světě. Třídění, česká
shrnutí a e-maily pak dělá **cloudová rutina na claude.ai** (režim B,
NASAZENO) nebo Claude přes API (režim A, připraveno, vypnuto). Plánování
sběru řeší GitHub Actions v repu `zdenekrysavy-lang/roma-monitor` (veřejné).

## Kde co běží (ověřeno 25. 11. 2026)
- **Denní e-maily = cloudová rutina** „ROMEA monitoring - denní přehled
  Romové“, ID `trig_01RYJCJ3rf5w9sdDN84pEprv`, cron `15 8 * * *` UTC
  (9:15 Praha), model claude-sonnet-5, nástroje Bash/Read/Write/WebFetch/
  WebSearch, konektor **jen Gmail**. **Nemá repozitář** (`sources: []`),
  **žádné proměnné prostředí** ani token – do repa zapisovat nemůže, feed
  jen čte `curl`em z raw.githubusercontent.com. K souborům na VPS přístup nemá.
  Zadání se čte/mění přes RemoteTrigger (`get` / `update`).
- **`PROMPT_AMANPOUR.md` = kopie zadání rutiny** (stav 25. 11. 2026), jen
  s vynechanou adresou příjemce (repo je veřejné). Při změně zadání rutiny
  ho aktualizovat. **Zadání rutiny NIKDY nenahrazovat celé** – jen doplnit
  konkrétní sekci a nejdřív ji ukázat Zdeňkovi (25. 11. se celým přepisem
  ztratil příjemce i polovina pravidel; vráceno ze zálohy).
- **VPS** (Ubuntu, uživatel `eleven`, WinSCP relace „AI - VPS Server“): cron
  v 8:40/8:45 spouští sběr přes GitHub API (token `roma-monitor-vps` v
  `~/.config/roma-monitor/github-token`, Actions RW + od 11/2026 i Contents RW).
  Běží tam i agent **Amanpour** (prostředí typu Claude Code, shell, Gmail,
  Drive, M365) – rutinu SPRAVUJE, ale denní e-maily neposílá. Záloha zadání
  rutiny: `/home/eleven/romea-monitoring/archive/`.
- Původně byl agent v ChatGPT, odtud `chatgpt_task*.md` – historické.
- Placené Anthropic API Zdeněk nechce – AI práce běží v rámci předplatného.

## Web „Romové ve světě“ (rozpracováno 11/2026)
Veřejný agregátor (cs + en) ze zpráv, které rutina vybrala do e-mailu
„Romové ve světě“ – NE ze surového feedu. Hotovo:
- `build_web.py` – z `web/data/RRRR-MM-DD.json` (formát v hlavičce souboru)
  dohledá fotky (og:image, cache `web/cache/images.json`) a vygeneruje
  statické stránky do `web/` (cs v kořeni, en v `en/`). Fotky se nekopírují,
  jen odkazují na servery vydavatelů. Prototyp je na GitHub Pages
  (`…github.io/roma-monitor/web/`) s ukázkovými daty.
- `nastroje/odeslat_vyber.py` – kontrola výběru (věk ≤ 7 dní, cs+en, ISO
  země, žádná ČTK) a zápis přes GitHub Contents API.

**NENASAZENO – výběr z rutiny se zatím na web nedostává.** Plán:
1. nový fine-grained token jen **Contents: Read and write** na roma-monitor;
   Zdeněk ho sám vloží do proměnných prostředí rutiny (ne do zadání);
2. `odeslat_vyber.py` naučit číst token z proměnné prostředí;
3. do zadání rutiny DOPLNIT krok B2 – návrh v `PROMPT_B2_WEB_NAVRH.md`
   (cesty v něm jsou ještě pro VPS, před nasazením upravit);
4. workflow, které po zápisu do `web/data/` sestaví a zveřejní web.

- **ČTK na web nikdy** – licencovaný obsah bez veřejného odkazu.
- Ukázková data mají `"sample": true` (web pak ukáže žlutý pruh);
  `web/data/2026-11-0{7,8}.json` jsou ukázka, před spuštěním smazat.
- Stránky mají `noindex` (konstanta `ROBOTS` v `build_web.py`) do spuštění.
- Lokální náhled: `.claude/launch.json` → server `web-nahled` na :8765.

## Tři zdroje pro agenta
1. `feed/` — Romové ve světě (profil `world`, 15 jazyků + GDELT + romské feedy)
2. `feed-cz/` — dění v ČR v agendě ROMEA (profil `cz`, tematické dotazy)
3. **ČTK** — tematický e-mail servis, čte ho agent přímo z pošty; do repa se
   ZÁMĚRNĚ neukládá (licencovaný obsah, repo je veřejné). Viz `chatgpt_task_ctk.md`.

## Dva režimy
- **B (feed pro ChatGPT) — AKTIVNÍ:** `gather.py` → sběr + publikace
  `feed/candidates.json` (workflow `gather.yml`, cron 1× denně). Bez API klíčů.
  Veřejná URL feedu **pro agenta** (jsDelivr CDN — `raw.githubusercontent.com`
  vrací automatům 403, viz níže):
  `https://cdn.jsdelivr.net/gh/zdenekrysavy-lang/roma-monitor@main/feed/candidates.json`
  Zadání agenta: cloudová rutina, kopie v `PROMPT_AMANPOUR.md`.
- **A (plný):** `main.py` → sběr + Claude třídí/shrnuje + e-mail. Vyžaduje
  ANTHROPIC_API_KEY + SMTP secrets. Cron v `digest.yml` je zakomentovaný,
  jde spustit jen ručně (workflow_dispatch).

## Architektura sběru (fetch.py)
```
Google News RSS (15 jazyků, pádové tvary, strop 20/dotaz) ┐
GDELT (globální translingual, okno 72h)                   │
RSS_FEEDS (15 romských feedů, okno 72h)                   ├─► dedup ─► seen.json ─► feed
SECTION_PAGES (rubriky čtené přímo z webu, jen world)     │
NEWS_FEEDS (16 českých médií + filtr kmenů slov, jen cz)  │
WATCH_SITES (10 webů bez feedu, přes GN site:)            ┘
```
- **SECTION_PAGES** (`fetch_section_pages`, od 12/2026): pro weby, které
  feed nemají A Google News je indexuje děravě. Přečte výpis rubriky a každý
  článek zvlášť (og:title, og:description, datePublished z JSON-LD).
  Zatím jediný zdroj: **ORF Volksgruppen – Roma**. Jeho RSS
  (`rss.orf.at/roma.xml`, v RSS_FEEDS s jazykem `rom`) nese jen romsky
  psanou část webu; německé zprávy z `/roma/meldungen/` feed nemají
  a Google News z nich znal 2 z 9. Když výpis nevrátí žádný odkaz, zaloguje
  se „Rubrika bez odkazů“ – nejspíš se změnila struktura webu a je potřeba
  upravit regex v configu.
- **Google News:** dotazy jen pro jazyky s JEDNOZNAČNÝM termínem pro Romy
  (Ρομά, Romowie, ciganos, romer…). Jazyky, kde se kořen „rom/Roman" sráží
  s AS Roma / městem Řím / Rom-Com (ru, nl, tr, sr, hr, sq, uk) se NEřeší
  dedikovaným dotazem — pokrývá je GDELT přes překlad. Čeština záměrně
  vynechána (domácí dění si ROMEA pokrývá sama).
- **GDELT:** vrtkavá free služba. Retry (6 pokusů, backoff + rozptyl) na
  všechny chyby; okno 72h, protože jejich čerstvé (real-time) okno má díry
  a 13h vracelo prázdno (7/2026). Do feedu jde `gdelt_status` + diagnostika
  `gdelt_note` (co GDELT reálně vrátil).
- **Google News rate-limit:** 25 dotazů jede s pauzou GN_PAUSE=2 s, browser
  UA, retry na 429/503; do feedu jde `google_news_status`.
- **Rozbalení adres Google News:** RSS vrací jen wrapper
  `news.google.com/rss/articles/CBMi…`, který se z EU neotevře (Google
  přesměruje na souhlasovou zeď) – agent na VPS z něj nic nedostal. Řeší se
  cookie `SOCS` + endpoint `batchexecute` (ověřeno 8/2026, 100 % úspěšnost).
  Běží až nad NOVÝMI položkami po seen filtru, ať se neplýtvá požadavky; po
  rozbalení se filtry a dedup pouštějí ZNOVU, protože teprve se skutečnou
  doménou jde poznat galerie deníku, romea.cz nebo agregátor.
- **seen.json (`state/seen.json`):** perzistentní dedup mezi běhy (TTL 14
  dní), commituje ho workflow. Feed obsahuje jen NOVÉ položky. Ukládá se až
  PO úspěšném zápisu feedu (jinak by se články ztratily).
- **Okna:** Google News 50h (LOOKBACK_HOURS – dvojnásobek denní kadence,
  rezerva na vynechaný běh), GDELT 72h, feedy/weby 72h, profil cz 72h
  (českých zpráv je málo). Že se nic nezopakuje, hlídá seen.json.
- **Pořadí zdrojů při slučování** (fetch.collect) je záměrné: feedy + watch,
  pak Google News, nakonec GDELT. Dedup nechává první výskyt a ořez na
  MAX_CANDIDATES usekává od konce, takže při přetečení padá nejdřív šum.

## Soubory
- `config.py`  — nastavení + zdroje („TVOJE ZDROJE": `RSS_FEEDS` jako
  (url, jazyk), `WATCH_SITES` jako (doména, hl, gl), `SECTION_PAGES` jako
  (výpis rubriky, regex článku, jazyk, název zdroje))
- `fetch.py`   — sběr + dedup + LAST_STATS (statistika běhu → feed `sources`);
  `fetch_news_feeds()` čte obecná česká média a filtruje je `FEED_TERMS`
- `gather.py`  — režim B: feed + seen.json (JSON i lidsky čitelný MD)
- `analyze.py` — režim A: třídění/shrnutí přes Claude; prompt `SYSTEM`
- `render.py` / `notify.py` / `main.py` — režim A: HTML, SMTP, orchestrace
- `.github/workflows/gather.yml` — svět, cron 21:37 + 1:07 UTC (záloha)
- `.github/workflows/gather-cz.yml` — Česko, cron 21:52 + 1:22 UTC (záloha)
- `.github/workflows/digest.yml` — režim A, cron VYPNUTÝ
- `PROMPT_AMANPOUR.md` — hotové zadání pro agenta (svět + Česko + ČTK, dva e-maily)

Agent čte **1× denně v 9:15** Praha, každý den. Sběr spouští VPS v 8:40/8:45
(trvá 2–5 min), tedy ~30 min předem – viz „Hlavní spouštění z VPS“ níže – kratší mezera by nešla kvůli ČTK,
delší by znamenala, že víc zpráv spadne až do zítřejšího přehledu. Čas 9:15 je dán ČTK: ranní dávka
vychází v 8:55 a přeposlaná dorazí kolem 9:04 – dřívější čtení by ji minulo. Okna mají rezervu (LOOKBACK_HOURS=50, when:2d),
aby se nic neztratilo ani při vynechaném běhu; opakování hlídá seen.json.

Historie kadence: 2×/den → 8/2026 dočasně 1×/den jen Po–Pá kvůli limitům
agenta → po přechodu na vyšší plán zpět na 1×/den každý den.

## Google News NESKLOŇUJE (DŮLEŽITÉ)

Hledá přesný tvar slova. Dotaz `romský OR romská OR romské OR romští`
proto **minul** článek Seznam Zpráv „Romským školám odzvonilo“ – našel ho až
tvar `romským`. Čeština má u přídavného jména ~11 tvarů, původní dotaz
pokrýval čtyři. Naměřeno 11/2026 při okně 7 dní: **44 → 67 zpráv**.

Netýká se to jen češtiny. Při okně 3 dny:

| jazyk | původní dotaz | s pádovými tvary |
|---|---|---|
| pl | 2 | **15** |
| ro | 7 | **20** |
| es | 8 | **26** |
| hu | 15 | **21** |

Celkem 70 → 112. U neohebných jazyků (en, fr, de) rozdíl žádný.

**Maďarské holé `roma` NEPOUŽÍVAT** – znamená i Řím a AS Roma, přitáhlo
9 fotbalových zpráv z 26. Tvary `romák…` jsou jednoznačné. Stejná past je
důvod, proč se slovenština, polština a další jazyky přidávají opatrně
a vždy se po přidání změří podíl balastu.

**Fráze v uvozovkách hledají přesné znění.** `"segregace ve školách"` vracelo
**0**, protože média píší „segregované školy“. Buď víc variant, nebo
jednoslovný základ.

## Česká média se čtou i přímo z RSS (profil cz)

Google News pro češtinu nestačí ani po rozšíření dotazů – některé zprávy
**nemá vůbec**. Ověřeno 11/2026: „Vláda zpochybňuje rozsudek ESLP v případu
Stanislava Tomáše“ ani obvinění 18 lidí po útoku na demonstraci ve
Frýdku-Místku nenašel GN **ani na jméno** (0 výsledků).

Proto `CZ_NEWS_FEEDS`: 16 obecných médií, ze kterých `fetch_news_feeds()`
pustí jen položky se shodou v `CZ_FEED_TERMS`. Filtruje se **KMENEM** slova
(`romsk` chytí romský/romská/romských/romským…), což je přesně to, co GN neumí.
Holé `rom` se nepoužívá – chytalo by Roman, román i romantický.

**RSS je momentka, ne archiv.** Hloubka naměřená 11/2026: ČT24 59 h,
Deník N 58 h, ČTK 79 h, A2larm 227 h, Info.cz 123 h – ty denní běh pokryjí.
Ale iRozhlas 4,6 h, Novinky 5,9 h, iDNES 6 h, Seznam Zprávy 9,3 h zachytí jen
poslední hodiny; zbytek musí dohnat Google News. Proto jsou v seznamu obojí.

Echo24 použitelný feed nemá; Deník Referendum má `/rss.xml`, ne `/rss`.

## Zpoždění plánovaných běhů (DŮLEŽITÉ)

GitHub plánované běhy **zpožďuje o hodiny, ne o minuty**. Naměřeno 11/2026 za
14 dní po sobě: **5,2–9,8 h** (medián ~6,9 h), u obou profilů shodně. Není to
čekání na runner — `created_at` se rovná `run_started_at`, takže GitHub běh
v plánovaný čas vůbec nezaloží. Ruční `workflow_dispatch` startuje okamžitě.

Důsledek: feed vznikal kolem 13–15 h UTC, agent ho četl druhý den v 8:15 UTC,
takže pracoval s daty starými skoro den. Článek vydaný večer se do přehledu
nedostal vůbec.

Řešení (11/2026): cron leží **~10 h před cílem**, aby i nejhorší zpoždění
stihlo 7:30 UTC, a na neokrouhlé minutě (u celých hodin je fronta GitHubu
nejvytíženější). K tomu **druhý, záložní cron** pro případ extrémního zpoždění.

**Dva crony jsou bezpečné jen díky guardu** `FEED_MIN_AGE_HOURS` (12 h)
v `gather.py`: když je feed čerstvý, druhý běh skončí bez práce ještě před
sběrem. Bez guardu by přepsal feed a položky z prvního běhu by se ztratily —
v `seen.json` by zůstaly zapsané, ale agent by je nikdy neviděl. Ruční
spuštění guard obchází (workflow mu nastaví `FEED_MIN_AGE_HOURS=0`).

Hodnota 12 h není libovolná. Rozptyl zpoždění (5,2–9,8 h) vymezuje rozpětí
8,1–19,4 h: níž by si hlavní a záložní běh téže noci přepsaly feed, výš by
guard zablokoval i legitimní běh dalšího dne. Původních 18 h procházelo
v nejhorším případě o 1,4 h, 12 h leží uprostřed.

### Hlavní spouštění z VPS (od 11/2026)

Noční crony jsou jen obezlička – feed vznikne „někdy v noci". Proto sběr
spouští **cron na VPS** (e-maily ale posílá cloudová rutina) v **8:40 (svět) a 8:45 (Česko)**
pražského času voláním GitHub API:

```
POST /repos/zdenekrysavy-lang/roma-monitor/actions/workflows/gather.yml/dispatches
{"ref": "main", "inputs": {"source": "vps"}}
```

Ruční `workflow_dispatch` GitHub nezdržuje, takže feed je hotový pár minut
před čtením v 9:15. Noční crony zůstávají jako **záloha**.

**Feed se slučuje** (`PUBLISH_RUN`, `state/cutoff*.json` – viz `config.py`):
obsahuje vše, co přibylo od posledního ranního běhu z VPS, tedy i položky
nočního běhu, které agent ještě neviděl. Bez toho by ranní běh noční feed
přepsal a jeho položky by zmizely. Začátek okna posouvá **jen** běh se
`source=vps`; ruční spuštění z webu okno nemění. Ověřeno simulací sedmi běhů
za sebou: agent dostane každou zprávu právě jednou.

- Dokud VPS nespustí ani jednou, `state/cutoff.json` neexistuje a chování je
  staré (feed jen nové položky) – nasazení kódu bez VPS nic nerozbije.
- Když VPS vypadne, noční feed sahá od posledního ranního běhu (strop 48 h)
  a `sources.vps_trigger` = `"missed"`; agent to hlásí v e-mailu.
- `concurrency` ve workflow brání souběhu dvou běhů téhož profilu (četly by
  stejný starý feed); push se při kolizi profilů opakuje až 5×.
- Token pro VPS: fine-grained PAT jen na toto repo, oprávnění **Actions:
  Read and write**. Leží jen na VPS, do repa nepatří.

## Jak spustit / testovat
```bash
python -m venv .venv && .venv/Scripts/activate   # Windows
pip install feedparser requests                  # režim B (anthropic netřeba)
python gather.py
```
POZOR při lokálním testu: `gather.py` přepíše `feed/*` a `state/seen.json`.
Buď je po testu vrať (`git checkout -- feed/ state/`), nebo testuj
s přesměrováním: `FEED_DIR=/tmp/f SEEN_PATH=/tmp/s.json python gather.py`.
Necommituj lokálně vygenerovaný feed — přepsal bys produkční (bot commituje
vlastní).

## Konvence a pravidla (DŮLEŽITÉ)
- **Shrnutí vždy česky.** Výstup míří pro českou redakci (ROMEA.cz).
- **Žádné tajné údaje v kódu.** V režimu B žádné nejsou; režim A bere vše
  z proměnných prostředí. Necommitovat `.env`.
- **Odolnost zdrojů:** když jeden zdroj selže, zaloguj (a propiš stav do
  feedu `sources`) a pokračuj — běh nesmí spadnout kvůli jednomu zdroji.
- **Relevance:** sběr je záměrně široký (recall), šum (AS Roma, město Řím,
  Gypsy Rose, gypsy moth…) dotřiďuje ChatGPT/Claude — NEřešit zužováním
  GDELT dotazu, to zabíjí multijazyčný záběr (poučení z 6/2026).
- **Nové zdroje:** vždy nejdřív proklepnout (funkční feed? čerstvost?
  indexuje ho Google?), pak zařadit do RSS_FEEDS nebo WATCH_SITES se
  správným jazykem.
- Modely (režim A): výchozí `claude-sonnet-5`; levnější
  `claude-haiku-4-5-20251001` (přes `CLAUDE_MODEL`).

## Známé limity / kam to posunout
1. **GDELT je zdegradovaný upstream** (7/2026: i týdenní okno vrací málo) —
   sledovat `gdelt_note` ve feedu; hlavní zátěž nesou Google News + feedy.
2. Souběh dvou runů může kolidovat na push (řeší `git pull --rebase`).
   Profily zapisují do různých souborů, takže rebase projde čistě; 5min
   odstup crony je pojistka proti závodu při samotném pushi.
3. Spící feedy (roma-news.com, romatimes.news, tvroma.sk, kalisara.hr)
   publikují na Facebooku místo webu — FB monitorovat nejde (Meta blokuje);
   nechány napojené, ožijí samy.
5. **Doručení feedu:** `raw.githubusercontent.com` vrací automatickým klientům
   (ChatGPT agent) **403** — GitHub blokuje jejich sdílené IP. Proto agent čte
   přes jsDelivr CDN a workflow po publikaci volá `purge.jsdelivr.net`
   (CDN jinak drží 12 h). Kdyby zlobila i jsDelivr, další varianta jsou GitHub
   Pages (`Settings → Pages → Deploy from branch main`), URL by pak byla
   `https://zdenekrysavy-lang.github.io/roma-monitor/feed/candidates.json`.
4. Režim A: před aktivací vyplnit Secrets (ANTHROPIC_API_KEY, EMAIL_*,
   SMTP_*) a odkomentovat cron v `digest.yml`.

## Pozn. k účtům
Provoz režimu B je **zdarma** (veřejné repo = neomezené Actions minuty,
ChatGPT agent v rámci předplatného). Režim A by volal Anthropic API
(pay-as-you-go klíč z console.anthropic.com).
