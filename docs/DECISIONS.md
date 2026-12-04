# Decisions and deviations from BUILD_PLAN.md

Moved here from CLAUDE.md on 2026-10-25 so sessions don't load it up front; every entry is unchanged.
Read the relevant entry before changing scope, regions, scoring, ingest, the site build or publishing.
New decisions go here; rules that must hold in every session go in CLAUDE.md ("Rules from the decisions").

- **Scope unit is the Census place** (incorporated city or village). CDPs are excluded, and
  "town-of" county subdivisions are not in v1: they are a separate geography with 10-digit
  GEOIDs and would add ~284 rows, far above the 120–180 gate. Village vs town-of is handled
  by scoring the village and labelling its `legal_type`. 148 places are in scope.
- **Regions follow NY's REDC boundaries** so no county is in two regions: Columbia and
  Greene (Catskill, Hudson) fall in the Capital Region, not the Hudson Valley. The owner
  confirmed the REDC grouping on 2026-09-19; moving a county is a one-line change in
  `config/scope.yml`.
- **Workers static assets instead of Cloudflare Pages.** wrangler 4 no longer creates Pages
  projects and recommends Workers; the site deploys with `wrangler deploy` from `site/dist`
  and the Phase 5 API will share the Worker (`run_worker_first` on `/api/*`).
- **`towns.county_fips`** was added to the §5 schema for joins against county-level ACS.
- **`gazetteer` is an extra feed** (place coordinates); popest supplies name, county and
  population. Both are keyless bulk files, so Phase 0 needs no Census API key.
- **R2 credentials are derived from `CLOUDFLARE_API_TOKEN`** (access key = token id, secret
  = SHA-256 of the token), so no extra secret is needed.
- **`seed/pilot_v0.csv` is the QA rule 4 baseline, re-baselined to the v1 engine.** The
  owner's 20 hand-scored pilot towns (five outside the v1 scope) arrived after v1 was
  published; only 5 of the 15 in-scope towns landed within ±3 of the engine (mean drift
  −6.6, rank correlation ≈0.4), a structural difference (the pilot's five-factor rubric had
  a stress factor v1 lacks and no main-street factor). Per §11.3 the owner chose to set
  `readiness` to the v1 output of 2026-09-19 and keep the hand score as `pilot_score`, so
  the rule guards the published methodology against regressions rather than the hand rubric.
- **Feeds added beyond the plan's list** to cover every scoring input: `tiger` (place
  polygons), `hospitals` (NYS DOH facility list), `osrm` (drive minutes to NYC, the nearest
  regional hub and the nearest hospitals, one cached `table` call per town at the demo
  server's 1 req/s), and the ACS tables B14001/B09001 at two non-overlapping vintages
  (2015-2019 and 2020-2024) for `school_enrollment_trend`. The plan's `broadband_100_share`
  cannot be sourced (the FCC broadband map's bulk files sit behind a login, 403), so the input
  is `broadband_subscription_share`, the ACS B28002 cable/fiber/DSL subscription share, and
  the methodology page says so.
- **Metro-North's West-of-Hudson stations** (Port Jervis line) are not in the MTA GTFS feed
  and NJ Transit's requires a developer registration, so `config/rail_stations_manual.yml`
  carries the nine stations transcribed from MTA station pages, with the source named.
- **DRI/NY Forward is a scrape** of ny.gov program and round pages (HTML snapshotted to R2,
  parsed by `pipeline/transform/dri.py`). Amounts come from the page only when they match a
  size the programs actually award; otherwise the program's standard award is used and the
  row says `program_standard`.
- **Overpass and the Census API cannot be reached from the Claude Code container** (the
  proxy drops Overpass; the Census API needs the key that lives in GitHub Secrets). Those
  two feeds run through `.github/workflows/ingest.yml` (`workflow_dispatch`).
- **Metric naming in Phase 2.** Every ACS-derived row keeps its margin of error and the 40%
  rule sets `suppressed`; ratios use the Census proportion formula. `metro_median_home_value`
  is the CBSA median where the Building Permits Survey places the town in a CBSA, else the
  county median (each row cites the file it came from). Straight-line distances are separate
  `crow_miles_*` rows from Gazetteer coordinates, never substituted for `drive_min_*`.
- **The 40% rule and ACS trends.** `school_enrollment_trend` (2015-19 vs 2020-24 K-12
  enrollment) is suppressed for 145 of 148 towns: the MOE of a difference of two five-year
  estimates is always wider than the small change itself at village scale. The rule is kept;
  the owner swapped the services input for `under_18_share` (B09001 over B01003, a level
  that clears the rule) before v1 was ever published. The trend rows are still produced.
  `pre1940_share` and `under_18_share` clear the rule for 88.5% of towns, so the coverage
  floor in `config/qa.yml` is 85% (the plan's 90% would fail every scheduled refresh on ACS
  sample noise; 85% still catches a feed that drops out).
- **`transform --allow-low-coverage`** writes rows even when the coverage gate fails; the
  shortfall is printed on every run either way.
- **Overpass has a fallback server.** The public Overpass servers go through busy spells
  (the first scheduled refresh, 2026-10-02, died on 504s after 76 minutes of retries). Each
  OSM query is tried on `url` and then on each `fallback_urls` entry in `config/sources.yml`
  (`retries_per_server`, `backoff_seconds`), all serving the same OpenStreetMap database:
  the same source on another machine, which the owner confirmed on 2026-10-05 is not a
  substitute source. A "runtime error" remark counts as a busy server; a 4xx is a bad query
  and stops the run. The server that answered is recorded in the document (`server`) and
  the sidecar.
- **The OSM queries run as a Cloudflare Workflow ahead of the refresh.** The 148 Overpass
  queries were the slow, flaky half-hour of every monthly run, and one GitHub runner
  shutdown (2026-10-05) killed a whole run mid-way. `worker/src/osm-workflow.ts`
  (`OsmWorkflow`, binding `OSM_WORKFLOW`) runs
  each town as one durable step with its own retries, attempt n on server n of the
  manifest's list, and writes the same document and `.meta.json` sidecar under the same
  `raw/osm/{as_of}/` keys as the Python ingest (pure logic in `worker/src/osm.ts`, tested).
  It reads `raw/osm-queries/{as_of}/queries.json`, which `pipeline.cli osm-queries` publishes
  from the TIGER snapshot (`refresh.yml` does this after every ingest), so the polygon and
  query logic lives in Python only. `refresh-monthly.yml` keeps `osm` in its sources: after
  the Workflow the Python ingest finds the files present, skips them, and fills any the
  Workflow missed, so neither path depends on the other succeeding. Workers Free covers it
  (one instance a month, 150 steps). Seed or re-run with `osm-workflow.yml` (see the next entry for what starts it). The Workflow
  uses `workflow_servers` from `config/sources.yml`, not the Python list: from Cloudflare's
  edge `overpass-api.de` refuses connections (HTTP 521) and `overpass.kumi.systems` times
  out, while `overpass.openstreetmap.fr` and `z.overpass-api.de` answer (probed with a
  throwaway Worker on 2026-10-06, then deleted). All are mirrors of the same OpenStreetMap
  database; the document records which one answered.
- **One scheduler starts everything: the GitHub refresh (2026-11-02).** No refresh-monthly
  run fired on 2 Nov and the OSM Workflow had never had an instance: the `schedules` key
  under `[[workflows]]` is not a Workflows setting (Workflows are started by the binding,
  the API or wrangler), so it was silently ignored. Rather than keep two independent
  clocks, the key is removed and `refresh-monthly.yml` calls `osm-workflow.yml` as a
  reusable workflow (`wrangler workflows trigger`, then polls `instances describe` for up to
  80 minutes) before `refresh.yml`. The wait never fails the run: a timeout or an errored
  instance is a warning, because the Python ingest fills any town the Workflow missed. A
  Worker cron trigger that calls `env.OSM_WORKFLOW.create()` was the alternative; rejected
  as a second scheduler needing its own deploy and its own failure mode. GitHub's cron is
  itself unreliable, so `refresh-monthly` has two slots (09:00 and 15:00 UTC on the 2nd)
  with a `guard` job that skips a scheduled run when a run of the workflow already
  succeeded this UTC month (manual dispatch always runs), and `refresh-watchdog.yml`
  (10:30 UTC on the 3rd) opens a `refresh-failure` issue through `report-failure.yml` if
  there is no successful run that month. The watchdog also rides GitHub's cron: it catches
  a missed slot, not a day-long GitHub outage.
- **Outbound HTTP is pinned to IPv4** (`make_client` binds `0.0.0.0`): a GitHub runner
  reached Overpass over IPv6 without a route and the run died with "Network is unreachable".
- **Scoring (Phase 3).** Weights and grade bands live in `config/scoring.v1.yml`; the curves
  live in code (`pipeline/score/curves.py`, `CURVES_V1`), each a named object whose
  `describe()` sentence feeds the methodology page. A factor is the mean of its usable
  inputs; readiness is the weighted sum renormalised over factors that have any usable
  input; coverage counts usable inputs over applicable ones (`dri_award_year` is only
  applicable to award winners). Grades are percentile curves within the two population
  bands; coverage under 60% means no grade. Every `score` run appends rows keyed on
  `computed_at`, so history is kept.
- **OSM answers must be fresh (2 Nov 2026).** Overpass reports the age of the database it
  queried in `osm3s.timestamp_osm_base`. On 2 Nov the Workflow's first server,
  overpass.openstreetmap.fr, answered 104 towns with a base of 2026-08-10 (its October
  answers were current), so a snapshot filed as 2026-11 held a three-month-old map, and
  Saugerties and Nyack jumped +3.9 and +4.9 points. QA rule 4 caught it, correctly (the
  Saugerties drift turned out to be genuine; see the next entry). Both the
  Python ingest and the Workflow now treat a server whose base is older than
  `max_base_age_days` (14, `config/sources.yml`) before the snapshot date like a busy one and
  ask the next server; if every server is stale the run stops. A missing or unparseable stamp
  is not treated as stale. Files already stored before this guard are not rewritten by it.
- **The OSM Workflow probes its servers before the towns (6 Nov 2026).** Every November
  instance errored after eight minutes of retries: from Cloudflare's edge no public Overpass
  server served a current map. A throwaway Worker probed eleven on 6 Nov: overpass-api.de
  and z.overpass-api.de refuse Cloudflare (521), lz4.overpass-api.de, kumi.systems and
  private.coffee time out, nchc.org.tw and osm.jp fail DNS there, maps.mail.ru 504,
  openstreetmap.ru 522, osm.ch holds only Switzerland, and openstreetmap.fr answers in half a
  second from a replica dated 2026-08-10. GitHub's runners reach overpass-api.de, which
  fetched all 148 towns on 2 and 6 Nov. The Workflow now starts with one probe step (one
  node from a Hudson Valley box, 20 s timeout per server) and keeps only servers that answer
  with a base inside `max_base_age_days` and at least one element; with none it completes
  with `status: "no usable server"` in seconds, and refresh-monthly's Python ingest does the
  pass. The head start returns by itself when a mirror recovers; no server is substituted.
  `workflow_servers` keeps the two that answered in October.
- **Saugerties re-baselined (6 Nov 2026).** With every server fresh (Nov 2 and Nov 6
  snapshots, main server, current base dates) Saugerties still drifted +3.9: its
  OpenStreetMap business elements went from 49 (Sep 18, Oct 5 and Oct 6 snapshots alike) to
  67 (Nov 2 and Nov 6 alike), 18 businesses mapped during October. Readiness 49.9 -> 53.8,
  all of it `osm_business_per_1k` (12.65 -> 17.29 per 1,000). Real map edits, not a feed
  fault, and the method is unchanged, so the owner chose on 2026-11-06 to set the fixture's
  `readiness` for saugerties-ny to the v1 output 53.8, as the fixture was first baselined in
  September; `pilot_score` stays 53 and the rule and its ±3 are unchanged. The November data
  was otherwise identical in coverage (8,687 rows) and published after this.
- **QA rule 4** compares `readiness` in `seed/pilot_v0.csv` (columns `geoid` or `slug` and
  `readiness`; a blank `readiness` marks a reference-only row) with the engine at ±3 points.
  `score --no-pilot` only covers a missing fixture; drift always stops the run.
- **Site (Phase 4).** Astro reads `site/data/*.json` written by `pipeline.cli export`
  (gitignored, rebuilt on every deploy); when absent it falls back to the committed
  `site/sample-data/` fixture (six towns) so CI and fresh clones still build. Labels, units
  and descriptions for every metric live in `config/metrics.yml`. Only `/compare` renders
  content client-side (it must read `?towns=` from the address; the data comes from the
  statically built `/data/compare.json`); every other page is static HTML with no content JS.
  The dataset download is licensed CC BY 4.0 (owner confirmed 2026-09-19); sources keep
  their own terms.
- **Grades were first published from a `score --no-pilot` run**, before the pilot fixture
  existed; the methodology version and computed-at stamp are on every town page.
- **API (Phase 5).** `worker/src/index.ts` runs first for every request (`run_worker_first`):
  redirects www to the apex, answers `/api/search`, `/api/filter`, `/api/compare` and
  `/api/health`, and hands everything else to the static assets. The town index (towns +
  latest scores run + latest headline facts) is built from D1 once and cached in KV
  (`CACHE`, TTL `INDEX_TTL` seconds) with a per-isolate memo in front; responses carry
  `Cache-Control` so the edge serves repeats. CORS reflects only origins in `SITE_ORIGINS`.
  Pure search/filter/compare logic is in `worker/src/logic.ts` and unit-tested with vitest.
- **Old page URLs redirect permanently.** With `build.format: "file"` and `trailingSlash:
  "never"` the canonical URL is extensionless (`/about`). The static-assets layer already sends
  `/about.html` and `/about/` there, but with a 307; Search Console held 69 pages as "Alternate
  page with proper canonical tag" against their `.html` twins (Oct 2026). The Worker turns that
  307 into a 301 to the same location (`permanentAssetRedirect` in `worker/src/logic.ts`), so
  Google moves its canonical to the extensionless URL.
- **Custom domain.** `comebacktowns.com` and `www.comebacktowns.com` are Workers custom
  domains declared in `wrangler.toml` (`routes`), created by `wrangler deploy`. Email routing
  for `data@` is separate and untouched.
- **Automation (Phase 6).** `refresh-monthly.yml` (2nd of the month: gazetteer, popest,
  tiger, zillow, osm) and `refresh-annual.yml` (15 January: those plus acs, permits, nrhp,
  rail, hospitals, osrm, dri) call the reusable `refresh.yml`, which ingests one source at a
  time, runs `transform --dry-run` and `score --dry-run --metrics-csv` first, and only then
  loads metrics and scores; `publish.yml` (also on pushes to main touching the site) exports,
  builds, deploys, purges the API's KV index and smoke-checks the live domain. Any failure
  runs `report-failure.yml`, which opens or updates an issue labelled `refresh-failure`
  naming the source or step, and nothing is published. Scheduled runs never skip QA rule 4:
  drift beyond ±3 stops them at the scoring dry run with an issue; `skip_pilot` on a manual
  dispatch only covers a missing fixture.
- **Momentum (Phase 7).** The second score from BUILD_PLAN.md §0, built by the readiness
  engine from `config/momentum.v1.yml` (curves in `MOMENTUM_CURVES_V1`), written to its own
  `momentum` table (migration 0002) by `cli.py momentum`, and exported as `momentum.json`.
  Three inputs, each a change judged against a benchmark: Zillow home value change over one
  year and population change since 2020, both minus the median across every New York place
  in the same source file (`*_ny_median` rows, context-only like `metro_median_home_value`);
  and the change in the town's own three-year permit rate over two years. Keeping pace
  scores 50; labels are absolute (rising ≥ 60, fading < 40), not curved, because momentum
  is direction, not rank; under 60% coverage (fewer than two of three inputs) there is no
  label. Rent change is produced and shown but not scored (Zillow covers 23 of 148 towns).
  Momentum inputs are printed by `transform` but not gated by the 85% floor.
- **Momentum v2 is the active version** (`MOMENTUM_VERSION` in `pipeline/settings.py`, the
  `momentum` and `export` defaults, and the Worker's momentum query; readiness stays v1).
  It adds the `irs` feed (SOI county-to-county migration, inflow and outflow CSVs per
  filing-year pair, latin-1, `-1` = suppressed): `county_net_migration_rate` is net
  individuals per 1,000 of the county's year-1 filing population, benchmarked against the
  median New York county. County level is the finest the IRS publishes, so every town in a
  county carries the same figure, named `county_*` and explained on the page. A label needs
  three of the four scored inputs. HUD's USPS vacancy data is restricted to governmental and
  non-profit registered users (§11.4); the owner decided on 2026-09-19 to leave vacancy out.
  If that ever changes it is `momentum.v3.yml`, never an edit to v2.
  The Worker index key is `index:v3`.
- **New permit and IRS years are discovered, not configured.** `years` in
  `config/sources.yml` is the floor; every fetch of `permits` or `irs` probes the following
  year (pair) with HEAD requests, up to `discover_ahead`, and pulls what exists (an IRS pair
  only when both flows are there). A 404-class status means "not yet"; anything else raises,
  so an outage is never read as an unreleased file (`pipeline.http.exists`,
  `extend_years` in `pipeline/ingest/base.py`). `discover-years.yml` runs on the 3rd of
  each month, calls `cli.py discover`, and when a year has appeared refreshes just that
  source and republishes; otherwise it does nothing. The annual run picks them up too.
- **Design ("Ledger").** Dark slate header and hero bands over a light ledger body, IBM Plex
  Sans for text and IBM Plex Mono for every figure, code and label (Google Fonts, preconnected,
  `display=swap`); colour tokens and all component CSS live in `site/src/layouts/Base.astro`.
  The plan's "dark and light" is met by the light ledger alone: the owner chose Ledger for
  its dark-header-over-light-body contrast, and the system dark preference removed it, so
  the site does not follow `prefers-color-scheme`; the dark tokens sit behind
  `:root[data-theme="dark"]` for a future explicit toggle. The mark is the "Return" roofline-arrow
  (`site/src/components/Logo.astro`, `site/public/favicon.svg`); the social card and Apple
  touch icon are rendered from it by `site/scripts/render-images.mjs` with the pre-installed
  Chromium (`CHROMIUM_PATH=/opt/pw-browsers/chromium-*/chrome-linux/chrome`) and committed.
  Grade tiles (`Grade.astro`) and momentum chips (`Momentum.astro`, "▲ RISING 74", or
  "NO LABEL · 2 OF 4" when the inputs are short) share the geometry. The source strip on the
  home page is typographic on purpose: agency seals and logos imply endorsement and several
  are restricted marks, so sources are named, never logoed. Town pages explain each score in
  a sentence generated from the data (`readinessMeaning`, `momentumMeaning` in
  `site/src/lib/format.ts`) and summarise each factor's inputs on one line (`inputSummary`).
- **Search and answer engines.** Research and the checklist are in `docs/seo.md`. The
  demand is long-tail questions ("is X ny a good place to live", "cheapest towns in the
  hudson valley", "towns near nyc by train", DRI winners), so the site answers them from
  the data: a quotable paragraph and dated key facts on every town page (`townSummary`,
  `townFacts` in `site/src/lib/seo.ts`), region and county pages (`/region/…`, `/county/…`),
  three question-shaped rankings, one JSON-LD `@graph` per page (WebSite, Organization,
  WebPage, BreadcrumbList, plus Place/ItemList/FAQPage/Dataset), generated `robots.txt`,
  `llms.txt` and `llms-full.txt`, and sitemap `lastmod` from the export stamp. Every
  sentence is built from the data with its period, never written by hand, so it stays true
  on every publish. Nothing claims what the data cannot show: there is no crime or schools
  input, the owner chose on 2026-09-19 to leave crime out (village-scale counts are too
  noisy and agency coverage too patchy), and the site says so rather than letting a grade be
  read as safety. The disclaimers live in one place, `/about#not` (not advice, as is, not a
  safety rating, not about who should live where, not endorsed by sources, not tracking you),
  linked from the footer, every town page's summary and `llms.txt`; the services blurb names
  the metric, not a group of people.
- **Analytics are Cloudflare Web Analytics, by beacon.** `ANALYTICS_TOKEN` in `config/site.yml`
  (public, it ships in every page) puts the `beacon.min.js` script in `Base.astro`; blank
  means no beacon. The zone's automatic injection does not reach pages served by the Worker,
  which is why the dashboard showed no browser traffic for the first two weeks. The beacon
  sets no cookies, uses no local storage and does not fingerprint visitors, and `/about#not`
  says exactly that; it never says "no analytics". `publish.yml` fails the smoke check when
  the token is set and the beacon is missing from the home page.
  **The beacon posts first-party (6 Nov 2026).** Between 6 Oct and 6 Nov Cloudflare recorded no
  page views although every page carried the beacon with the right token: a headless Chromium
  load showed the beacon script posting to `cloudflareinsights.com/cdn-cgi/rum` and being
  refused (a CORS failure, no `Access-Control-Allow-Origin`), which Cloudflare's FAQ says means
  the hostname does not match the Web Analytics site; this site's record was created for
  automatic setup and has no hostname. The beacon script posts to the page's own
  `/cdn-cgi/rum` when its config carries `send.to` (or a `version`, as automatic injection
  sets), and the zone accepts that path (HTTP 204 with CORS headers, events recorded against
  the site tag within minutes). `Base.astro` now sets `send: { to: "/cdn-cgi/rum?<token>" }`.
  Nothing else changed: same token, same site, no cookies, no fingerprinting.
- **Operating policy adopted (11 Nov 2026).** The owner set a policy for projects that run
  without them: decide and record rather than hand back; uncertain means not shipped; model work
  only in Claude sessions, deployed code deterministic; two independent readings plus
  deterministic checks instead of human review, reporting agreement never accuracy; rulings made
  once and applied. The policy and the rulings (R1 merging, R2 QA rule 4 drift, R3 retries, R4
  Overpass servers, R5 expansion gate, R6 claims) live in `CLAUDE.md`. The audit that day: no
  model is called anywhere in the project (the secrets are Cloudflare's, the Census key and the
  dashboard's reporting token, none a model key; the Worker, Workflow, site and hooks are
  deterministic); the owner-waits were the `CLAUDE.md`
  owner section ("ask Emory before anything irreversible"), `seed/README.md` ("re-baseline only
  with the owner's decision"), the watchdog's "dispatch by hand", BUILD_PLAN §11 items 3 and 5,
  and two backlog items. Decisions taken under the policy the same day: the Russian Overpass
  mirrors are out on the Nov 2026 probe results (the earlier backlog note had left them to
  Emory as a jurisdiction question; R4 settles that jurisdiction is not a criterion); expansion beyond New
  York is a measured gate of 300 clicks in 28 days plus two clean refreshes (R5); the watchdog
  retries the refresh on the 3rd, 5th and 9th instead of asking, and a publish closes the
  month's `refresh-failure` issues (R3; this supersedes the 2 Nov entry's watchdog, which only
  opened an issue). Model work for the
  month runs in a scheduled Claude session on the owner's plan ("Comeback Towns monthly
  session", the 4th and 10th at 12:17 UTC, a fresh session each time, prompt recorded in the
  Routines list): it reads the refresh state, applies R2 to any drift, records the OSM
  Workflow outcome, checks the site, reads the numbers against R5, and ships its own PR under
  R1. The one item that stays
  with Emory is access-only: requesting indexing in Search Console, recorded with its exact
  step in `BACKLOG.md`. Outreach in the owner's name (held since 26 Oct in another session)
  also stays theirs by the policy's own exception.
- **Snapshot resolution.** Each transform reads the latest snapshot of its own source on or
  before the run date and stamps rows with that date, so a monthly run re-pulls only the
  monthly feeds and every other figure keeps citing its most recent pull.
- **Monthly session, 4 Dec 2026.** December published on the first try (refresh-monthly run
  47091309358, scores and momentum computed 2026-12-03 11:14 UTC; no drift, nothing
  re-baselined). Three things decided under the policy:
  - *IRS 2023-2024 files carry a UTF-8 byte-order mark.* discover-years found the new pair on
    4 Dec and stopped at the transform dry run (`KeyError: 'y2_statefips'`, issue #52): the
    header's first name read as `ï»¿y2_statefips`. `parse_flows` now strips the mark before
    decoding; earlier files are unchanged. Checked against the raw snapshot of 4 Dec: all 62
    New York counties parse in both 2022-2023 and 2023-2024. This is a parser fix, not a
    method change; the new year still goes through QA rule 4 when discover-years runs again.
  - *R4: `overpass.openstreetmap.fr` joins `fallback_urls`.* It passed the OSM Workflow's
    probe (current base, New York data) on 2 Dec (base 02:59:45Z) and 3 Dec (base 10:57:51Z)
    and answered all 148 towns both days; `z.overpass-api.de` timed out both days and stays
    only where it was. The Python ingest still refuses a base older than `max_base_age_days`.
  - *Lint skips `.claude/`.* The portfolio-report skill's `objects.py` (PR #51) is installed
    verbatim from the dashboard and failed this repo's ruff rules, turning CI on `main` red
    since 21 Nov. Editing it would fork it from its source, so `extend-exclude` keeps lint on
    the project's own code.
