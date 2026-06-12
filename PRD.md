# PRD — Reuse Registry

> Stage-1 Product Requirements Document for **Reuse Registry**, an internal developer portal
> focused on software reuse. Owner: HORIZON (PM lead). Date: 2026-06-12.
> Source inputs: `BRIEF.md`, `research/horizon-context.md`, `research/vanguard-market.md`,
> `research/archivist-reuse-scan.md`, `research/chroma-ux.md`, `research/designer-visual.md`,
> and the `tenexity-design` canon.
> Repo: `https://github.com/ibraheem-tenexity/tenexity-reuse-registry`

---

## 1. Product thesis

**Reuse Registry is the reuse-decision layer for engineering orgs.** It is a searchable catalog
where teams register the components, services, libraries, and templates they own, and where any
engineer can search **before building** to discover what already exists — and, critically, get a
clear **fork / extend / build-new** recommendation with the owning team, maturity, and docs
attached.

Engineering orgs repeatedly rebuild the same capabilities (auth, notifications, payments, data
pipelines, feature flags) because prior work is **invisible**: good components are buried in
unsearchable repos, ownership is unknown, and the knowledge lives in people's heads, stale wikis,
and Slack threads that don't survive reorgs. Reuse Registry replaces that with a searchable,
trust-annotated catalog you consult **before building**.

**Why it is differentiated — reuse-decision-first, not ops/scorecard.** Every incumbent internal
developer portal (Backstage, Port, Cortex, OpsLevel, Roadie, Atlassian Compass) ships a *catalog
of services you operate*, optimized for ownership, maturity/scorecard governance, and self-service
provisioning. **None of them frames the catalog around an explicit reuse decision.** They show you
*what exists*; they never tell you *what to do about it*. Reuse Registry turns the catalog into a
single actionable verdict — **fork it, extend it, or build new** — as the first-class output of
every search. That verdict (the `ReuseVerdict` / `reuse-recommendation` primitive) has no incumbent
equivalent and is the product. We are **narrow on purpose**: not an IDP, not a provisioning
platform, not a scorecard engine.

---

## 2. Users & jobs-to-be-done

Three personas, each mapping to one core surface.

| Persona | Role | Top goal | Top frustration |
|---|---|---|---|
| **IC engineer** (the searcher) | Building a new capability | Answer "is there already an X?" in under a minute and get a clear reuse recommendation. | Spends days reinventing something that already existed but was undiscoverable; can't tell what's trustworthy. |
| **Tech lead / staff eng** (the curator/owner) | Owns reusable assets | Register and curate the team's reusable assets so they're found and reused. | Fields repeated questions and sees duplicate builds because their good work is invisible; registration feels like uncompensated overhead. |
| **Platform / eng leadership** (the measurer) | Runs the reuse program | Measure reuse, spot duplication hotspots, drive a culture of reuse across the org. | No visibility into how much is being rebuilt; can't quantify waste or prove the program works. |

**Jobs-to-be-done:**

- **When I** start a new piece of work, **I want to** quickly find out whether a component,
  service, or template already exists for it, **so I can** reuse instead of rebuild.
- **When I** find an existing asset, **I want to** see who owns it, how mature it is, and whether
  to fork / extend / build-new, **so I can** make a safe dependency decision fast.
- **When I** own reusable assets, **I want to** register and curate them with clear docs and
  ownership, **so I can** reduce duplicate work, support load, and one-off questions.
- **When I** lead engineering, **I want to** measure reuse and spot duplication, **so I can**
  quantify waste avoided and prove the reuse program works.

---

## 3. User journeys

Three journeys, mapped to the four routes. The Stage-3 Playwright gate verifies the **PRIMARY
happy-flow** (Journey A) against the concrete selectors called out below.

### Journey A — IC engineer: "Is there already an X?" → reuse verdict  *(PRIMARY)*
Archetype: Catalog + Worklist → Record Detail + Decision Tree.

1. Lands on `/` (catalog search worklist).
2. Types the capability ("notifications") into the search box.
3. Results render as ranked asset cards (name, owning team, type, maturity badge, reuse-fit hint).
4. Clicks the top result card → navigates to `/asset/[id]`.
5. Reads the detail: name, owning team, maturity badge, docs/repo links, usage signals, and the
   explicit **fork / extend / build-new recommendation** with its "why this verdict" reasoning.
6. Clicks through to repo/docs, or copies the decision into a design doc.

**Outcome:** a trustworthy, attributed reuse verdict in < 2 min; the engineer reuses instead of
rebuilding.

#### PRIMARY happy-flow click-path *(Stage-3 gate contract — build to these selectors exactly)*

1. **Visit `/`.** Assert the catalog search surface renders with a searchbox
   (`role=searchbox`, accessible name / placeholder **"Search reusable assets"**) and the
   **"Register asset"** action in the header.
2. **Type `notifications`** into the searchbox (`role=searchbox`, placeholder "Search reusable assets").
3. **Wait for results.** Assert at least one result card appears (`data-testid="asset-card"`) and a
   result count is shown. The first card displays an asset **name**, a **type** (`CategoryLabel`),
   an **owning team**, and a **maturity badge** (`StatusPill`).
4. **Click the first result card** (`data-testid="asset-card"`, first match) → navigation to a
   detail route matching **`/asset/[id]`** (e.g. `/asset/notifications-service`).
5. **On `/asset/[id]`, assert the detail page shows:**
   - the **asset name** as the page `<h1>`,
   - the **owning team** (e.g. "Platform Team"),
   - the **maturity badge** (`StatusPill`, e.g. "Production"),
   - a **docs link** and a **repo link**,
   - and the **fork / extend / build-new recommendation** card
     (`data-testid="reuse-recommendation"`) whose text contains one of **"Fork"**, **"Extend"**, or
     **"Build new"** (the verdict), plus a short reasoning line.
6. **Assert the recommendation verdict is present and non-empty** — the search ended in an explicit
   reuse decision. This is the gate's key assertion.

**One-line happy-flow:** Visit `/` → type "notifications" in the **searchbox** ("Search reusable
assets") → click the first **`asset-card`** → land on `/asset/[id]` → assert name + owning team +
maturity `StatusPill` + **fork/extend/build-new** `reuse-recommendation`.

**Stable selector contract:**

| Element | Selector / label |
|---|---|
| Search input | `role=searchbox`, placeholder/aria-label **"Search reusable assets"** |
| Register CTA | text **"Register asset"** |
| Result card | `data-testid="asset-card"` |
| Maturity badge | `StatusPill` (text-labelled, e.g. "Production") |
| Detail heading | `<h1>` = asset name |
| Reuse verdict | `data-testid="reuse-recommendation"` containing "Fork" / "Extend" / "Build new" |

### Journey B — Tech lead / staff eng: register a reusable asset
Archetype: Record Editor + Field Mapper.

1. From `/` clicks **"Register asset"** (header primary action) → `/register`.
2. Fills the form: asset name, type (component / service / library / template), owning team, repo
   URL, docs URL, maturity (experimental / beta / production / deprecated), description, tags.
3. (Optional) pastes a repo URL to lightly pre-fill metadata (name, description, owner hint).
4. Sees inline validation (required: name, type, owner, maturity, repo) and a live preview card.
5. Clicks **"Register asset"** (submit) → success state → redirected to the new `/asset/[id]`.

**Outcome:** a new, owner-attributed, maturity-rated entry that immediately appears in search.

### Journey C — Eng leadership / platform: view the reuse dashboard
Archetype: Dashboard + Scorecard + Cohort.

1. From the nav clicks **"Dashboard"** → `/dashboard`.
2. Reads the pulse strip: total assets, reuse events, duplication candidates, catalog coverage %.
3. Reviews the **most-reused assets** table and the **duplication candidates** panel.
4. Clicks a metric or row → drills into the filtered catalog (`/?filter=…`) or an asset detail.

**Outcome:** a quantified org-level reuse / ROI picture and a worklist of duplication to address.

---

## 4. Competitor landscape

The market is the **Internal Developer Portal (IDP) / service-catalog** category. Every player
below maintains a software catalog. **None frames the catalog around an explicit reuse decision** —
they are built for operations, ownership, and standards/maturity governance of services you already
run, not for "should I build this, or reuse something that exists?". That framing gap is the
opportunity. All URLs verified 2026-06-12.

### Backstage — https://backstage.io
- **What it does:** Open-source framework (originally Spotify, now a CNCF incubating project) for
  building internal developer portals. Flagship feature is the **Software Catalog**
  (https://backstage.io/docs/features/software-catalog/), source on GitHub
  (https://github.com/backstage/backstage).
- **Key features:** Software Catalog (services, APIs, libraries, resources via `catalog-info.yaml`
  in source control), Software Templates / Scaffolder, TechDocs, Kubernetes plugin, search &
  filtering, ownership tracking, large plugin ecosystem.
- **Reuse-decision GAP:** A framework, not a product — heavy to stand up (commonly 6+ months). The
  catalog answers "what do we own / who owns it" but offers **no fork/extend/build-new guidance**.
  Registration is YAML-in-repo, which raises friction for non-platform teams.

### Port — https://port.io
- **What it does:** SaaS internal developer portal (now positioned as an "Agentic SDLC platform")
  built around a flexible, general-purpose software catalog with self-service actions and automation.
- **Key features:** Customizable software catalog / data model ("Context Lake"), maturity & quality
  scorecards, developer self-service actions, workflow orchestration, live integrations (K8s,
  Terraform, GitHub, Jenkins), AI agents and governance.
- **Reuse-decision GAP:** Extremely configurable but **complex** — you model your own catalog; there
  is no opinionated reuse workflow out of the box. Oriented toward platform engineering /
  self-service provisioning, not the IC engineer's pre-build "does this already exist?" question.

### Cortex — https://cortex.io
- **What it does:** Commercial "Engineering Operations Platform" centered on a **service catalog +
  scorecards** for operational maturity and production readiness.
- **Key features:** Service catalog aggregating 50+ tool integrations, Scorecards (production
  readiness, security/compliance, AI-adoption), production-readiness checks, self-service
  scaffolding, workflows, engineering metrics.
- **Reuse-decision GAP:** Strongly **governance/maturity-scoring** oriented (grading services you
  run). Reuse-before-build is not a first-class concept; the unit of value is an operational
  service, not a reusable asset you might fork or extend.

### OpsLevel — https://opslevel.com
- **What it does:** SaaS internal developer portal emphasizing **automated catalog maintenance** and
  maturity scorecards; markets fast time-to-value (~30–45 days vs 6+ months for heavier tools).
- **Key features:** AI-powered software-catalog auto-detection (services, ownership, docs), maturity
  scorecards + automated checks + campaigns, self-service actions and service templates, 50+
  integrations (GitHub, Kubernetes, AWS, PagerDuty, Slack).
- **Reuse-decision GAP:** Lower-friction catalog upkeep is a genuine strength, but the product's
  purpose is **standards enforcement and service health**, not reuse discovery. No
  fork/extend/build recommendation.

### Roadie — https://roadie.io
- **What it does:** Commercial managed platform built on Backstage ("Backstage-as-a-service"; now
  also positioning as the engineering context layer for AI agents).
- **Key features:** Hosted Backstage software catalog without the ops burden, context graph linking
  services/teams/APIs/incidents, live integrations (Kubernetes, Prometheus, GitHub, PagerDuty,
  LaunchDarkly), MCP/API access for agents plus human dashboards.
- **Reuse-decision GAP:** Inherits Backstage's **catalog model and its blind spots** — great for
  hosting a Backstage catalog, but the same reuse-decision gap applies. Differentiation is "managed
  Backstage," not reuse.

### Atlassian Compass — https://www.atlassian.com/software/compass
- **What it does:** Atlassian's internal developer platform with a **component catalog** and health
  scorecards, best for teams already in the Atlassian ecosystem (Jira/Confluence/Bitbucket).
- **Key features:** Component catalog (repos, libraries, APIs centralized), custom security & health
  scorecards, DORA metrics, team/DevEx dashboards, extensibility/integrations. (Atlassian removed
  Templates from Compass on 2025-12-01.)
- **Reuse-decision GAP:** Catalog + scorecards again; reuse is implicit at best. Value is tied to
  Atlassian ecosystem lock-in, not to an opinionated reuse recommendation.

**Honorable mentions (also real):** Humanitec (https://humanitec.com, platform orchestrator),
Configure8, Rely.io — all infra/platform-orchestration leaning, none reuse-decision-first.

**Additional sources:** Northflank, "Top 5 Backstage alternatives"
(https://northflank.com/blog/backstage-alternatives); Port, "Top Backstage Alternatives"
(https://www.port.io/blog/top-backstage-alternatives).

**Landscape takeaway:** every incumbent catalogs services you operate, optimized for ownership +
maturity/scorecard governance + self-service provisioning. The recurring, unfilled gap: **none
turns the catalog into a reuse decision.** That is precisely Reuse Registry's job-to-be-done.

---

## 5. MVP scope

### In scope
- **Catalog / search (`/`)** — searchable catalog of components, services, libraries, and
  templates; ranked result cards; filter by type / maturity / owning team; result count;
  empty/no-results/loading/error states.
- **Asset detail (`/asset/[id]`)** — owning team, maturity signal, docs link, repo link, usage
  signals, description; and the explicit **fork / extend / build-new verdict** with "why this
  verdict" reasoning (the differentiator).
- **Registration (`/register`)** — low-friction manual entry form with inline validation, optional
  repo-URL prefill, and a live preview card.
- **Leadership dashboard (`/dashboard`)** — coverage %, reuse events, duplication candidates, basic
  reuse metrics, most-reused assets table.
- Web app on the **tenexity-design canon** (Worklist / Detail / Dashboard archetypes), shipping
  `tokens.css` verbatim (brand `--brand: 214 100% 55%`), with NextAuth-over-Supabase auth.

### Explicitly out of scope (NOT this product)
- **NOT a package registry** — we do not host, version, or serve artifacts like npm/PyPI/
  Artifactory; we link to where they live.
- **NOT CI/CD** — no builds, pipelines, or deployment.
- **No deep code analysis** — no automated dependency graphing or build-time code inspection;
  maturity/ownership are entered or lightly inferred, not deeply computed.
- **No marketplace** — no cross-org or external/public sharing.
- No issue tracking, code review, or chat — we link out to existing tools.
- No scorecard/standards-governance engine, no self-service provisioning, no plugin framework
  (these are the incumbents' commodity table-stakes we deliberately do not rebuild).

---

## 6. Features (mapped to the 4 screens/routes)

| Route | Archetype | Features |
|---|---|---|
| `/` Catalog search worklist | Catalog + Worklist (Zone 2) | `AppShell` + sidebar nav; `AppActionHeader` with **"Register asset"** primary button; `SearchSuggest` searchbox (`role=searchbox`, placeholder **"Search reusable assets"**); filter chips (type, maturity, team) with URL state; tab strip with count chips (All / Components / Services / Libraries / Templates); ranked result cards (`data-testid="asset-card"`) each with name, `CategoryLabel` (type), owning team, `StatusPill` maturity badge, reuse-fit `ConfidencePill`; result count text; loading / empty / no-results / error states. No-results offers **"Register this as a new asset"** → `/register?name={query}`. |
| `/asset/[id]` Asset detail | Record Detail + Scorecard + Decision Tree (Zone 3) | `PageHeader` (`<h1>` asset name + `StatusPill` maturity badge); context rail (owning-team `Avatar`+name, repo link, docs link, last-updated, dependents/usage count); **`ReuseVerdict` recommendation card** (`data-testid="reuse-recommendation"`) showing **fork / extend / build-new** verdict + one-line rationale + "Why this recommendation?" reveal; description / README body; mono package id & version; tags; not-found and degraded-data ("Needs attribution") states. |
| `/register` Register form | Record Editor + Field Mapper (Zone 3, create mode) | `PageHeader`; fields name, type select, owner, repo URL, docs URL, maturity select, description, tags; optional repo-prefill input; live `asset-card` preview; inline per-field validation (required: name, type, owner, maturity, repo); **"Register asset"** submit `Button`; submitting / success (toast + redirect to new `/asset/[id]`) / error (preserve values + Retry) states. |
| `/dashboard` Reuse metrics | Dashboard + Scorecard + Cohort (Zone 1 / Zone 6) | `AppShell`; pulse strip of `MetricCard`s (total assets, reuse events, duplication candidates, coverage %) with `.tabular` values + sparklines; **most-reused assets** `DataTable`; **duplication candidates** panel; time-range selector; click-through to filtered catalog / asset detail; loading / cold-start-empty / error states. |

Persistent left/top nav (`AppShell`) links **Catalog (`/`)**, **Register (`/register`)**,
**Dashboard (`/dashboard`)**. Asset cards and metric rows click through into detail / filtered catalog.

---

## 7. Non-functional requirements (NFRs)

- **Performance — time-to-discover < 2 min.** Median time to answer "does an X exist?" must drop to
  under 2 minutes. Search results render fast (skeletons while fetching; searchbox stays
  interactive); result region uses `aria-live="polite"` so counts are announced; navigation to
  detail is immediate.
- **Accessibility — WCAG 2.1 AA.** Search field is `role=searchbox` with accessible name
  (`aria-label="Search reusable assets"` matching the visible placeholder); results region is an
  `aria-live="polite"` `role=list`/`role=listitem`. **Full keyboard navigation:** Tab reaches
  searchbox → filter chips → each result card (focusable links/buttons, `Enter`/`Space`
  activates); arrow / J-K movement between cards; no keyboard traps. **Focus management:** DOM order
  = visual order; on navigating to `/asset/[id]` focus moves to the page `<h1>`; on validation error
  focus jumps to the first invalid field; modals (destructive confirms only) trap and restore focus.
  Each card has an accessible name = name + type + maturity; the reuse-recommendation card carries
  `data-testid="reuse-recommendation"` and an accessible label announcing the verdict
  (`aria-label="Recommendation: extend"`). Maturity/verdict convey state via **text + icon, not
  color alone**. Every form field has an associated `<label>`; required fields `aria-required` +
  visible marker; errors linked via `aria-describedby`. One `<h1>` per route; `nav`, `main`,
  `search` landmarks; skip-to-content link. Loaders honor `prefers-reduced-motion`; toasts surfaced
  via `aria-live`.
- **Security / auth.** NextAuth-over-Supabase authentication (Credentials + Supabase user lookup);
  `middleware.ts` route protection; role/scope guard for curation/admin actions; admin vs anon
  Supabase clients (no service-role key on the client). All routes require auth.
- **Brand / design.** Must use the **tenexity-design tokens**; the served CSS must contain the
  literal token **`--brand: 214 100% 55%`**. All color referenced through tokens
  (`hsl(var(--brand))` / canon Tailwind theme keys) — **never hard-coded hex**. Status colors come
  from `--success` / `--warning` / `--destructive` only. An app that restyles the brand fails the
  verification gate. Text contrast ≥ 4.5:1 body, ≥ 3:1 large text & UI borders.

---

## 8. Design guidance

Per DESIGNER, Reuse Registry presents as a **calm, light-first Tenexity operator tool**
(Linear/Attio neighborhood): near-white `--background` canvas, `--raised` white cards on
`--shadow-sm`, hairline `--border-subtle` dividers, with one disciplined accent — **Tenexity Blue
`--brand: 214 100% 55%`** — reserved for primary actions, active nav, focus rings, and the
reuse-recommendation callout. The "tell" is restraint: a single brand hue, the `.category-label`
uppercase micro-label, tabular numerics on every metric, and semantic `--success/--warning/
--destructive` (never ad-hoc greens/reds) carrying maturity and recommendation meaning.

- **Palette (token names, zero raw hex):** surfaces `--background` / `--raised` / `--sunken` /
  `--popover`; text hierarchy `--text-primary` / `--text-secondary` / `--text-tertiary`; borders
  `--border-subtle` / `--border-default` / `--ring`; brand `--brand` / `--brand-foreground` /
  `--brand-soft` / `--brand-deep`. Maturity & verdict map onto status tokens: **Mature/Reuse** =
  `--success` on `--success-soft`; **Beta/Extend** = `--warning` on `--warning-soft`;
  **Experimental/Deprecated/Build-new** = `--destructive`/`--danger` on `--danger-soft`. Reuse-fit
  uses the `--conf-exact … --conf-none` confidence cascade. Dashboard charts use the `--viz-1…7`
  ramp (`--viz-1` = brand for the primary series). AI-derived/unconfirmed verdicts wash with
  `.ai-tint` / `.agent-at-work` (the Tenexity "agent in the work" signature).
- **Typography:** `--font-sans` = **Hanken Grotesk** for all UI; `--font-display` = **Georgia
  serif** (`.font-display`, 700, -0.015em) for editorial moments (asset detail title, dashboard
  daily-brief headline); `--font-mono` = **JetBrains Mono** for package ids / versions / repo slug /
  install snippet. `.tabular` on every number column; `.category-label` (11px, 500, 0.12em,
  UPPERCASE) labels each card facet — the single most recognizable Tenexity micro-pattern.
- **Layout / app shell:** the canonical Tenexity **AppShell** — persistent left sidebar nav
  (active item = `--sidebar-accent` bg + `--sidebar-accent-foreground` text + brand left-edge
  indicator) + `PageHeader`/`AppActionHeader` (H1 + subtitle + right-aligned `--brand` CTA) +
  card/table body, light-first, with a free dark mode via the `.dark` token block.
- **Archetypes (Tenexity canon):** **Worklist** for the catalog/search surface (Zone 2 — big search
  input, filter+sort bar, tab strip with count chips, result-card grid or `DataTable`, keyboard-first
  J/K + Enter); **Detail** for the asset page (Zone 3 — 3-column: context left rail, primary work
  center, agent co-pilot right rail; sticky bottom action bar with primary "Reuse this"); and
  **Dashboard** for the leadership reuse-metrics view (Zone 1 — pulse strip of `MetricCard`s, daily
  brief card, duplication panel, trend tiles).
- **Signature component — the fork/extend/build-new callout:** a `--raised` panel, `--radius-lg`,
  **left accent bar colored by verdict** (`--success` reuse/extend, `--warning` extend-with-care/fork,
  `--destructive` build-new), verdict chip + plain-English rationale, signal evidence (maturity,
  owner, freshness, fit), a "Why this recommendation?" reveal, and a `--brand` primary action at the
  foot. This is the one place brand identity and status semantics meet — the most considered
  component on the page.

---

## Acceptance Criteria

Scenarios in Given / When / Then form, each with a **Verification** line. These drive the Stage-3
gate; selectors are the contract from the click-path in §3.

### AC-1 — Search → result → verdict happy path *(PRIMARY gate)*
- **Given** I am an authenticated IC engineer on `/` and the catalog contains a "Notifications
  Service" asset,
- **When** I type `notifications` into the searchbox (`role=searchbox`, placeholder/aria-label
  "Search reusable assets") and results load, **and** I click the first result card
  (`data-testid="asset-card"`),
- **Then** I land on a detail route matching `/asset/[id]`, the page `<h1>` is the asset name, the
  owning team and a maturity `StatusPill` are shown, docs and repo links are present, and a
  `data-testid="reuse-recommendation"` card displays a non-empty verdict containing one of "Fork",
  "Extend", or "Build new" plus a reasoning line.
- **Verification:** Playwright — visit `/`; assert `role=searchbox` with name "Search reusable
  assets" and "Register asset" header action; fill `notifications`; assert ≥1 `data-testid="asset-card"`
  and a result count; click first card; assert URL matches `/asset/`; assert `<h1>` text, owning-team
  text, `StatusPill`, docs link, repo link; assert `data-testid="reuse-recommendation"` text matches
  `/Fork|Extend|Build new/` and is non-empty.

### AC-2 — Register a new asset
- **Given** I am an authenticated tech lead on `/register` with a blank form,
- **When** I fill name, type, owning team, repo URL, docs URL, maturity, and description, and click
  the **"Register asset"** submit button,
- **Then** the asset is created, I see a success state, I am redirected to the new `/asset/[id]`, and
  the asset is immediately findable in search.
- **Verification:** Playwright — navigate via "Register asset" header CTA to `/register`; fill all
  required fields; assert submit disabled while invalid and enabled when valid; submit; assert
  redirect to `/asset/[id]` and that the new asset name appears; search the name on `/` and assert a
  matching `data-testid="asset-card"`.

### AC-3 — Leadership dashboard
- **Given** I am authenticated and the catalog has registered assets and reuse events,
- **When** I navigate to `/dashboard`,
- **Then** I see a pulse strip of `MetricCard`s (total assets, reuse events, duplication candidates,
  coverage %), a most-reused-assets table, and a duplication-candidates panel, and clicking a metric
  or row drills into the filtered catalog or an asset detail.
- **Verification:** Playwright — visit `/dashboard`; assert ≥4 `MetricCard`s with numeric values;
  assert the most-reused table renders rows; assert the duplication panel renders; click a row and
  assert navigation to a filtered `/?filter=` or `/asset/[id]` route.

### AC-4 — Empty / no-results state
- **Given** I am on `/` and search for a capability with zero matches,
- **When** the query returns no results,
- **Then** I see "No assets match '{query}'." and a **"Register this as a new asset"** CTA linking to
  `/register?name={query}`, and the typed query is preserved.
- **Verification:** Playwright — type a known-absent query (e.g. `zzznomatch`); assert no-results
  message contains the query; assert a link/CTA to `/register?name=zzznomatch`. Cold-start dashboard:
  with no assets, assert "No assets registered yet." + "Register the first asset" CTA.

### AC-5 — Accessibility keyboard path
- **Given** I am on `/` using only the keyboard,
- **When** I Tab through the page and press Enter on a focused result card,
- **Then** focus reaches the searchbox → filter chips → each result card in DOM order matching visual
  order, the focused card activates on Enter/Space, I navigate to `/asset/[id]`, focus moves to the
  page `<h1>`, and there are no keyboard traps; maturity and verdict are distinguishable without
  relying on color (text + icon).
- **Verification:** Playwright/axe — assert `role=searchbox` accessible name, `aria-live="polite"`
  results region, `role=list`/`role=listitem`; Tab-order assertion search → chips → cards; activate
  first card via keyboard; assert focus on `<h1>` after navigation; assert skip-to-content link and
  single `<h1>`; run axe with zero serious/critical WCAG AA violations; assert the served CSS
  contains the literal token `--brand: 214 100% 55%`.

---

## Out of scope

- NOT a package registry — no hosting/versioning/serving of artifacts (npm/PyPI/Artifactory); we
  link out to where they live.
- NOT CI/CD — no builds, pipelines, or deployments.
- No deep automated code analysis or build-time dependency graphing.
- No cross-org or public marketplace / external sharing.
- No issue tracking, code review, or chat (link out to existing tools).
- No scorecard/standards-governance engine, no self-service provisioning, no plugin framework.
- No deep live integrations in MVP (GitHub/GitLab auto-population is a fast-follow, not MVP scope).

---

## Ticket seeds

Buildable seed tickets for Stage 2 to expand (title + one-line scope). The phrase **ticket seeds**
denotes this section.

1. **Project scaffold with tenexity-design tokens** — Next.js App-Router app; ship
   `skills/tenexity-design/tokens.css` verbatim as base of `globals.css` (must contain
   `--brand: 214 100% 55%`); adapt the canon `tailwind.config.ts` theme block (content globs only);
   `cn()` util.
2. **AppShell + sidebar nav + PageHeader** — persistent shell with nav links Catalog (`/`),
   Register (`/register`), Dashboard (`/dashboard`); active-item brand treatment; skip-to-content
   link; `AppActionHeader` grammar.
3. **Auth (NextAuth-over-Supabase)** — `lib/auth/config.ts` (Credentials + Supabase user lookup),
   `middleware.ts` route protection, role/scope guard, admin + anon Supabase clients in
   `lib/db/client.ts`.
4. **Data model + migrations + seed** — assets table (id, name, slug, type, owning team, repo URL,
   docs URL, maturity, description, tags, last-updated, dependents/usage) plus reuse-events and
   duplication-candidates; `supabase/migrations/001_*.sql`; `seed` with a "Notifications Service"
   asset for the happy-flow; `db:migrate` / `db:seed` npm scripts.
5. **Catalog search page (`/`)** — `SearchSuggest` searchbox (`role=searchbox`, placeholder
   "Search reusable assets"), ranked result cards (`data-testid="asset-card"`), result count,
   filter chips + tab strip with URL state; loading / empty / no-results / error states; J/K + Enter
   keyboard nav; `aria-live` results region.
6. **Asset card + StatusPill + CategoryLabel + ConfidencePill primitives** — reusable card with
   name, `CategoryLabel` type, owning team, maturity `StatusPill` (text+icon, color via status
   tokens), reuse-fit `ConfidencePill` (`--conf-*` cascade).
7. **Asset detail page (`/asset/[id]`)** — `PageHeader` `<h1>` + maturity `StatusPill`; context rail
   (owning team avatar, repo link, docs link, last-updated, dependents); description/README body;
   mono package id/version; not-found and "Needs attribution" degraded states; focus-to-`<h1>` on nav.
8. **ReuseVerdict / reuse-recommendation component** — net-new signature primitive
   (`data-testid="reuse-recommendation"`) rendering fork / extend / build-new verdict + reasoning +
   "Why this recommendation?" reveal; left accent bar by verdict; `.ai-tint` when AI-derived; verdict
   logic derived transparently from maturity + ownership + freshness + fit.
9. **Register form (`/register`)** — fields (name, type, owner, repo URL, docs URL, maturity,
   description, tags); inline validation (required: name, type, owner, maturity, repo); optional
   repo-prefill; live `asset-card` preview; submit → create → redirect to new `/asset/[id]`;
   `?name=` prefill support from no-results CTA.
10. **API routes / data access for assets** — list/search (filter by type/maturity/team), get by id,
    create; server-side search ranking; wired to Supabase.
11. **Leadership dashboard (`/dashboard`)** — pulse strip of `MetricCard`s (total assets, reuse
    events, duplication candidates, coverage %), most-reused `DataTable`, duplication-candidates
    panel, time-range selector, cold-start empty state, click-through to filtered catalog.
12. **Accessibility pass + axe** — WCAG AA: landmarks, single `<h1>`, focus management,
    `aria-required`/`aria-describedby` on forms, color-not-only badges, `prefers-reduced-motion`;
    wire axe into the test suite.
13. **Playwright happy-flow + AC tests** — implement §3 click-path and AC-1…AC-5; assert served CSS
    contains `--brand: 214 100% 55%`.
14. **Seed content & search synonyms** — seed enough core assets (auth, notifications, payments,
    feature flags) and basic synonym handling ("auth"/"login"/"SSO") so first searches succeed
    (cold-start mitigation).
