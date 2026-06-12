# Tenexity Reuse Registry — Product Requirements Document

_Stage-1 PRD · Author: HORIZON (PM lead) · Date: 2026-06-12_

---

## 1. Product Thesis

The Tenexity Reuse Registry is an internal developer portal — a reuse-first software registry where teams **register, discover, and reuse** software assets (components, libraries, templates, services, infra modules), with a built-in AI agent ("Scout") that flags likely duplicates at registration time and recommends existing, trustworthy assets before a team writes new code. Every surface is organized around one loop: **Register → Score health → AI Recommend → Track adoption.** The north star is a measurable **reuse rate** — the share of new projects adopting at least one registered asset — and the hours of duplicate builds avoided.

Why now: organizations of 200–2,000 engineers across 15–80 teams predictably hit a wall where the same auth middleware, notification service, or Terraform VPC module is rebuilt four to eight times before anyone notices — maintenance diverges, security patches don't propagate, onboarding slows. The trigger is usually a post-mortem ("we shipped three implementations of X") or an exec mandate to move to platform engineering. The market opening is sharp: every incumbent portal (Backstage, Cortex, OpsLevel, Port, Roadie, Bit.dev) starts from *catalog completeness* and treats reuse as an emergent side-effect — none ships a first-class "you're about to build something that already exists" workflow backed by an AI recommendation engine and adoption-rate metrics. AI-assisted search and classification now make a lightweight, opinionated registry feasible without a dedicated curation army.

---

## 2. Users & Jobs-to-be-Done

| Persona | Job-to-be-Done |
|---|---|
| **Asset Consumer** (feature/product engineer) | "When I'm about to build a new service or component, help me find an existing, trustworthy asset I can adopt instead — before I write a line of code — and let me judge its health, ownership, and adoption status in under two minutes." |
| **Asset Owner** (platform/library team member) | "When I own a shared asset, help me publish it once and make it discoverable and easy to adopt, so I'm not fielding Slack DMs all day, and give me visibility into who's using which version." |
| **Platform / DevEx Admin** | "When I govern the catalog, help me enforce metadata standards, retire stale assets, and surface duplication automatically — because manual curation does not scale." |
| **Eng Leader / VP Eng** | "When I justify platform investment, give me concrete data on how much duplication exists and how often reuse decisions happen, so I can demonstrate reuse ROI and reduced delivery risk." |

---

## 3. User Journeys

**Journey A — Consumer finds and adopts a reusable auth component.** Maya, a backend engineer starting a new service, suspects an internal auth library already exists. She opens the Registry, lands on the **Reuse Dashboard**, and reads Scout's daily brief ("3 new assets published this week, including an OAuth2 token-exchange library adopted by 4 teams"). She clicks **Browse Catalog**, types `auth`, and the **Catalog** returns six cards ranked by reuse score. She filters to `type: library`, clicks the top result `@tenexity/oauth2-client`, reads the health summary on **Asset Detail** (published 3d ago, 98% test coverage, zero open critical issues), reviews the co-pilot's adoption recommendation, and clicks **Reuse this asset**. A confirmation drawer shows the install command, docs links, and a pre-filled Jira ticket. She confirms; the asset is logged as adopted under her team.

**Journey B — Owner registers a new shared component.** Priya has extracted a date-range picker used across three products. She clicks **Publish Asset** and walks the 3-step wizard: (1) metadata — name, description, category, tags; (2) source — repo URL, package name, version, CI badge; (3) ownership — maintainer, SLA tier, deprecation policy. The agent pre-fills inferred fields (language, license, latest semver). She submits; the asset enters **Pending Review**. When an admin approves, Priya gets an in-app notification and the asset goes live.

**Journey C — Admin reviews a flagged duplicate.** Tariq, a DevEx Admin, opens the **Duplicate-Review Queue**. Scout has flagged `date-picker-v2` and `@tenexity/date-range` as 87% similar. The queue shows a side-by-side diff with confidence chips and a merge recommendation. Tariq opens both Asset Detail screens, agrees, and clicks **Merge & Deprecate**. The older asset is marked deprecated with a redirect pointer; both owners are notified via the collaboration thread.

**Journey D — Eng Leader reviews reuse ROI.** Kenji, an Engineering Director, opens the **Reuse Dashboard** weekly and reads the pulse strip: 142 total assets, 38 adopted this quarter, ~1,200 engineer-hours saved. He clicks **View Insights**, reviews the cohort table by team, the agent calibration card (adoption-prediction accuracy 91%), and the cost-economics card ($84k estimated saved build time), then exports the summary for the all-hands.

---

## 4. Competitor Landscape

Every incumbent below starts from catalog completeness and treats reuse as emergent; none ships a first-class duplicate-prevention + reuse-recommendation workflow with adoption-rate ROI.

| Product | URL | What it does | Reuse-relevant features | Gaps |
|---|---|---|---|---|
| **Backstage** (Spotify / CNCF) | https://backstage.io | Open-source framework for building internal developer portals; software catalog backed by YAML, self-hosted, plugin-based. 3,400+ orgs. | Entity model (services, libraries, APIs, resources, ML models); Software Templates for scaffolding; catalog-wide search/browse; ownership tracking; plugin ecosystem. | No built-in reuse recommendation or duplicate detection. Static registry, not an active assistant. Heavy config burden; reuse is a side-effect; no AI agent out of the box. |
| **Cortex** | https://www.cortex.io | Commercial IDP / EngOps platform; Scorecards drive production-readiness and standards enforcement. | AI-assisted catalog import (Magellan); ownership and health scoring; Scorecards; self-service scaffolding/migrations; AI-assistant adoption tracking. | Reuse is implicit via standards, not explicit "find before you build." Duplicate detection is service-level aliasing, not asset/component-level. Value prop is reliability, not reuse ROI. |
| **OpsLevel** | https://www.opslevel.com | Commercial IDP focused on service maturity and catalog completeness; 40+ integrations, custom component types. | AI-powered duplicate *service* detection (GPT o1 alias grouping); auto-generated service descriptions; maturity scorecards; self-service action buttons. | Duplicate detection limited to services/aliases, not libraries/templates/infra. No proactive reuse recommendation. No adoption/reuse-rate metrics. Primarily observability/maturity. |
| **Port** | https://www.port.io | Commercial "Agentic SDLC Platform" with a dynamic catalog, workflow orchestration, and AI agents. No-code blueprint model. | Dynamic catalog auto-surfacing assets; flexible blueprints for any asset type; scorecards; AI agents for incident/workflow tasks; K8s/Terraform/GitHub/Jenkins integrations. | AI agents target incident response, not reuse discovery or duplicate flagging. Reuse recommendation is not native. Heavy platform scope can overwhelm reuse-focused teams. |
| **Roadie** | https://roadie.io | Managed SaaS layer over open-source Backstage; removes self-hosting and adds Tech Insights, Scorecards, richer GitHub integration. | All Backstage catalog features + managed hosting; Scorecards/Tech Insights; dependency mapping; MCP server for AI queries; live data sync. | Same gap as Backstage: discovery is passive, not prescriptive. No "this already exists" alert. No reuse-ROI tracking. AI support is developer-configured, not built-in. |
| **Bit.dev** | https://bit.dev | Component registry and build system for UI/composable software; source-first, versioned, installable like packages. | Registry of 60,000+ components; per-component versioning; MCP server for Cursor/Copilot; AI generates boilerplate/tests/docs; reuse across mono/multi-repos; Bit Cloud analytics. | Narrow to JS/TS code components — no services, APIs, infra, or pipelines. No cross-team duplicate detection or adoption-rate reporting. Developer-operated; little platform-team visibility. |

---

## 5. Solution Approach & MVP Scope

**Chosen path: Path B — Reuse-First Registry** (asset-centric: Register → Score → AI Recommend → Track). We reject Path A (general Backstage-style catalog) because reuse there is a side-effect of visibility with no differentiation; Path B gives a crisp, measurable value proposition (stop duplicate builds, quantify reuse ROI) and a smaller, faster MVP.

**MVP boundary — in scope:** a read/write web catalog (register, search, browse, asset detail); a structured metadata schema (name, type, owner team, version, status, usage count, health signals, tags); a reuse-readiness health score from automated signals; the Scout AI agent for duplicate detection on registration, reuse recommendation on search, and draft metadata fill; a Platform Admin worklist (pending submissions, stale assets, flagged duplicates); lightweight adoption tracking ("I used this" + import/dependency detection); and read integrations from GitHub and package registries to auto-populate version/usage data. Bootstrap with a curated seed of the 20–30 most-reused internal assets to beat the cold-start problem.

**Deferred (not MVP):** full SDLC/IDE/PR-gate integration; cross-service dependency-graph visualization; automated deprecation workflows with consumer notifications; cost attribution / chargeback; multi-tenant federated catalogs across business units; a CLI (fast-follow).

**Design canon (binding):** the app follows the canonical Tenexity **7-zone application archetype** — Dashboard (Sense) → Worklist/Catalog (Triage) → Detail (Resolve) → Collaboration (Discuss) → Agent Console (Govern) → Insights (Learn) → Admin (Configure). It ships the `tenexity-design` **`tokens.css` verbatim** as the base of `globals.css`; the served CSS MUST contain the literal string `--brand: 214 100% 55%` (Tenexity Blue #1A7BFF). No hard-coded hex — only Tailwind theme keys or `hsl(var(--token))`.

---

## 6. Features

1. **Catalog browse / search** — A discovery surface with autofocused search, type tabs (All / Components / Libraries / Templates / Services) with count chips, filter bar (type, language, category, health, owner, adoption count), and a card/table toggle; results are ranked by reuse score with confidence pills on agent-ranked rows.
2. **Asset Detail with health metadata** — A 3-column record (context rail, README/health scorecard center, Scout co-pilot rail) showing status, version, maintainer, adoption count, test/coverage/issue health, and a primary "Reuse this asset" action.
3. **Register / Publish flow** — A 3-step wizard (metadata → source linking → ownership) with agent pre-fill of inferred fields, save-draft at every step, and a "Submit for review" that sets Pending Review status.
4. **AI duplicate-detection & reuse recommendations** — On registration, Scout embeds the description/tags and runs similarity search to flag likely duplicates with a confidence score; on search/project kickoff it returns ranked reuse candidates with health and owner contact.
5. **Adoption tracking** — Every reuse event (install, fork, reference, or explicit "I used this") is recorded against the consuming team, feeding the reuse-rate metric and owner adoption trends.
6. **Reuse Dashboard** — A Sense surface with a pulse strip (Total Assets, Adopted 30d, Reuse Rate %, Pending Reviews, Deprecation Alerts) each with delta + sparkline, Scout's daily brief, and an anomaly/next-action panel.
7. **Duplicate-Review worklist** — An admin queue of agent-flagged duplicates/policy violations/stale assets with side-by-side diffs, similarity confidence pills, and Merge / Dismiss / Open-Both actions.
8. **Insights / ROI** — Trend and ROI surface with time-range selector, goal-vs-actual cards, cohort table by team/language/type, agent calibration card, cost-economics (engineer-hours and dollars saved), and PDF export.
9. **Admin** — Configuration for roles & permissions (Consumer/Owner/Admin), integrations (GitHub/GitLab, Slack, Jira), SLA tiers, notification rules, and taxonomy (categories/tags) management.

---

## 7. Design & UX Guidance

**Archetypes chosen** (from `PATTERN_MATRIX.md`): **Dashboard** (Zone 1 pulse/brief/anomaly), **Catalog** (Zone 2 discovery + worklist), **Record Detail** (Zone 3 asset record with co-pilot), and the **Agent** woven across zones. Closest reference apps: Inventory (Dashboard + Worklist + Catalog) and Master Data (Catalog + Record Detail + Audit Journal). All use `AppShell`, `PageHeader`, `DataTable`, `StatusPill`, `MetricCard`.

**Brand tokens:** `tokens.css` ships verbatim. Key tokens — `--brand: 214 100% 55%` (primary actions, sidebar-active, links, focus rings), `--brand-soft: 214 100% 95%` (hover halos, AI-tint surfaces, selected rows), `--brand-deep` (pressed states). Health uses `--success` (Active/Healthy), `--warning` (Stale/Needs review), `--destructive`/`--danger` (Deprecated) — always paired with a text label, never color-only. Dark mode flips automatically (`--brand` → `214 100% 65%`); never override.

**Typography:** Hanken Grotesk (`font-sans`) for all UI copy; Georgia (`font-display`) for daily-brief headlines and KPI numerics; JetBrains Mono (`font-mono`) for asset IDs, versions, and package names. `.tabular` (tabular-nums) on all count/version/date columns and KPI tiles to prevent layout shift.

**Component grammar:** 240px fixed left sidebar with `--sidebar-accent` active pattern and `.category-label` section separators; `PageHeader` with title + subtitle + primary/ghost actions + 280px search; cards `bg-raised rounded-lg shadow-sm border-border-subtle p-5`; `DataTable` rows at 44px (compact 32px), subtle zebra, `.ai-tint` on agent-suggested rows; round-pill `StatusPill`; a 340px collapsible co-pilot side-panel (`.surface-ink` header) with Summarize / Suggest / Act / Ask tabs and `.agent-at-work` shimmer while processing. Signature moment: a compound asset-health chip (health state + reuse-count bubble on the confidence cascade) with a 90-day trend sparkline popover.

**Screen inventory mapped to the 7 zones:**

- **Zone 1 — Reuse Dashboard (Sense):** pulse strip, daily brief, anomaly/next-action panel, at-risk strip.
- **Zone 2 — Catalog / Browse & Search (Triage):** search, type tabs, filter bar, card/table grid, saved-views rail, quick-peek panel. **Zone 2 variant — Duplicate-Review Queue** (admin worklist).
- **Zone 3 — Asset Detail (Resolve):** 3-column record + Scout co-pilot. **Detail variant — Register/Publish wizard** (3 steps).
- **Zone 4 — Collaboration (Discuss):** asset comment/notification threads (deferred-light; thread surface used by merge/deprecation notices).
- **Zone 5 — Agent Console (Govern):** Mission / Playbooks / Autonomy / Live Feed / Approval / History for Scout.
- **Zone 6 — Insights / Reuse ROI (Learn):** goal-vs-actual, cohort table, calibration, cost-economics, export.
- **Zone 7 — Admin / Settings (Configure):** roles, integrations, SLA tiers, notifications, taxonomy, data dictionary.

---

## 8. Primary Happy-Flow Click-Path

This is the canonical end-to-end path the Stage-3 Playwright test verifies (Dashboard → Browse Catalog → search "auth" → first result → Asset Detail → Reuse this asset → Confirm adoption). Each step states the action, the selector target, and the expected visible result.

1. **Land on the Reuse Dashboard.** Navigate to `/reuse-registry`. Expected: Reuse Dashboard loads with the pulse strip showing at least 4 metric cards and a daily brief card with agent-authored text. `data-testid="reuse-dashboard"` is present in the DOM.

2. **Click "Browse Catalog" on the Dashboard.** Click the button with `data-testid="browse-catalog-cta"` (in the anomaly/next-action panel or the nav). Expected: navigates to `/reuse-registry/catalog`. The Catalog screen loads with the search input focused (`data-testid="catalog-search-input"`) and the All tab active.

3. **Type "auth" in the catalog search box.** Fill `data-testid="catalog-search-input"` with the string `auth`. Expected: within 500ms a results list appears with `data-testid="catalog-results"` containing at least one asset card. A live-region announcement reads "N results for auth."

4. **Click the first result card.** Click `data-testid="catalog-result-card-0"` (the first card in the results list). Expected: navigates to `/reuse-registry/assets/{id}`. The Asset Detail screen loads with the asset name in an `<h1>` and `data-testid="asset-detail"` present. The co-pilot right rail is visible with `data-testid="copilot-panel"`.

5. **Read the agent health summary (Summarize tab is default-open).** Assert `data-testid="copilot-summarize-tab"` has `aria-selected="true"` and that `data-testid="copilot-summary-content"` contains visible text (non-empty). Expected: at least one bullet of plain-English health summary is displayed.

6. **Click "Reuse this asset" in the center column.** Click `data-testid="reuse-asset-btn"` (the primary action button in the center work area). Expected: a confirmation drawer opens (`data-testid="reuse-confirmation-drawer"`) containing: an install command code block (`data-testid="install-command"`), a link to documentation (`data-testid="docs-link"`), and a "Confirm adoption" button (`data-testid="confirm-adoption-btn"`).

7. **Click "Confirm adoption" in the drawer.** Click `data-testid="confirm-adoption-btn"`. Expected: the drawer closes, a success toast appears (`data-testid="adoption-success-toast"`) with text "Asset adopted. It's been logged to your team's reuse record." The Asset Detail adoption count increments by 1 (optimistic UI update visible within 300ms).

---

## 9. Non-Functional Requirements (NFRs)

- **Performance:** Catalog search returns results within **500ms** (p95) for the seeded registry, surfacing a results list within the same interaction; median time-to-find an asset (search → detail) is under **90 seconds**. Async asset fetches always render a loading skeleton; no blank voids.
- **Accessibility:** WCAG **AA** throughout — body text contrast ≥4.5:1, large text ≥3:1, achieved via the Tenexity token scale (never raw hex). Full keyboard navigation: Catalog arrow-key card traversal (`Enter` opens, `Space` quick-peeks, `Escape` closes); Asset Detail tab order left rail → center → co-pilot; wizard step autofocus. ARIA: `role="grid"`/`role="row"`, `StatusPill` and `ConfidencePill` carry text `aria-label`s (never color-only), search results `aria-live="polite"` announces "N results for auth", co-pilot follows the ARIA tabs pattern. Skip-to-content link at page top. Min 44×44px touch targets.
- **Security / authz:** Role-based access with three roles — **consumer** (browse, search, adopt), **owner** (publish, manage own assets), **admin** (approve submissions, run duplicate review, configure). Approval and merge/deprecate actions are admin-gated. Internal-only visibility by default; asset-level visibility controls deferred. Permission-denied states render "You don't have access to this asset. Request access from the owner."
- **Observability:** Every adoption event, registration, agent flag, and admin action is logged with timestamp and actor for the Insights/ROI surface and audit journal; agent actions appear in Scout's Live Feed with confidence and reasoning trace.
- **Data model notes:** Asset entity = `{ id, name, type (component|library|template|service|infra), description, owner_team, maintainer, version, status (active|deprecated|experimental|pending), tags[], category, repo_url, package_name, license, health (tests, coverage, open_issues, last_commit, score), adoption_count, sla_tier, created_at, updated_at }`. Adoption event = `{ asset_id, consuming_team, actor, method (install|fork|reference|manual), created_at }`. Duplicate flag = `{ asset_a, asset_b, similarity_score, agent_recommendation, status }`.

---

## Acceptance Criteria

The following acceptance criteria are written in Given / When / Then form, each with a verification method.

1. **Search returns ranked results.**
   **Given** a seeded catalog containing at least one asset tagged for auth, **When** a consumer types `auth` into `data-testid="catalog-search-input"`, **Then** `data-testid="catalog-results"` renders at least one asset card within 500ms and a live region announces "N results for auth."
   **Verification:** Playwright step — fill search, assert results container non-empty and `aria-live` text matches `/results for auth/`.

2. **Asset Detail surfaces health metadata.**
   **Given** an asset exists with health signals, **When** a consumer opens its Asset Detail page, **Then** the page shows the asset name in an `<h1>`, a `StatusPill`, version, maintainer, adoption count, and a health scorecard (tests, coverage, open issues, last commit).
   **Verification:** UI assertion — `data-testid="asset-detail"` present; health scorecard fields visible and non-empty.

3. **Reuse / adopt flow logs an adoption.**
   **Given** a consumer is on an Asset Detail page, **When** they click `data-testid="reuse-asset-btn"`, see the confirmation drawer, and click `data-testid="confirm-adoption-btn"`, **Then** a success toast appears and the adoption count increments by 1 within 300ms.
   **Verification:** Playwright step — assert `data-testid="adoption-success-toast"` and that the count value increased; API check that an adoption event was persisted.

4. **Register asset enters review.**
   **Given** an owner completes the 3-step Register wizard with valid metadata, source, and ownership, **When** they click "Submit for review," **Then** the asset is created with status `pending` and a success confirmation links to its detail page.
   **Verification:** API check — POST creates asset with `status="pending"`; UI assertion of the success message.

5. **Duplicate flag is detected and reviewable.**
   **Given** a newly registered asset is highly similar to an existing one, **When** Scout runs duplicate detection, **Then** a duplicate flag with a similarity confidence score appears in the admin Duplicate-Review Queue with a merge recommendation and Merge / Dismiss / Open-Both actions.
   **Verification:** API check that a duplicate flag record exists with `similarity_score`; UI assertion the queue item renders with a `ConfidencePill`.

6. **Dashboard KPIs render.**
   **Given** the registry has adoption and asset data, **When** a user loads the Reuse Dashboard, **Then** the pulse strip shows at least 4 metric cards (Total Assets, Adopted 30d, Reuse Rate %, Pending Reviews) each with a delta chip, plus an agent daily-brief card.
   **Verification:** Playwright step — `data-testid="reuse-dashboard"` present; assert ≥4 metric cards and a non-empty brief.

7. **Role-based access is enforced.**
   **Given** a user with the consumer role, **When** they attempt to approve a pending asset or open the Admin settings, **Then** the action is blocked and a permission-denied state is shown; an admin performing the same action succeeds.
   **Verification:** API check — approve endpoint returns 403 for consumer, 200 for admin; UI assertion of the permission-denied message for the consumer.

---

## 11. Out of Scope

- Full SDLC integration: IDE plugins and PR-gate reuse checks.
- Cross-service dependency-graph visualization.
- Automated deprecation workflows with consumer notification cascades.
- Cost attribution / chargeback for shared-asset usage.
- Multi-tenant / federated catalogs across business units.
- A CLI (web-first MVP; CLI is a fast-follow).
- Asset-level confidentiality / fine-grained visibility controls (internal-only is sufficient for MVP).
- Copy-paste "reuse" detection — MVP defines reuse as adoption at source (dependency, fork, template instantiation).

---

## Ticket Seeds

The following ticket seed list translates this PRD into 10–14 build-ready Stage-2 tickets; each ticket seed carries a short title, a one-line description, and a rough acceptance note.

1. **App shell + sidebar nav + tokens.css** — Scaffold `AppShell` with the 240px sidebar, 7-zone nav, and `tokens.css` shipped verbatim into `globals.css`. *Accept:* served CSS contains `--brand: 214 100% 55%`; nav renders all zones with active-state styling.
2. **Catalog list + search** — Build the Catalog screen: search input (autofocus), type tabs with counts, filter bar, card/table toggle. *Accept:* typing `auth` returns ranked results in `data-testid="catalog-results"` within 500ms with a live-region count.
3. **Asset Detail + health badge** — 3-column record with context rail, README/health scorecard, and compound health+reuse chip. *Accept:* `data-testid="asset-detail"`, `<h1>` name, `StatusPill`, and health fields visible.
4. **Register asset flow** — 3-step publish wizard with save-draft and submit-for-review. *Accept:* valid submission creates a `pending` asset and shows the success link.
5. **AI duplicate-detection service** — Embed description/tags and run similarity search on registration to produce flags with confidence scores. *Accept:* a near-duplicate registration creates a flag record with `similarity_score`.
6. **Reuse recommendation card** — Scout co-pilot Suggest tab that returns 1–3 ranked reuse candidates with confidence pills and reasoning trace. *Accept:* recommendation card renders with `.ai-tint`/`ConfidencePill` and a "Why?" expand.
7. **Adopt/Reuse confirmation flow** — "Reuse this asset" drawer with install command, docs link, and confirm action. *Accept:* confirming shows `data-testid="adoption-success-toast"` and increments the count by 1.
8. **Reuse Dashboard KPIs** — Pulse strip (Total Assets, Adopted 30d, Reuse Rate %, Pending Reviews, Deprecation Alerts), daily brief, anomaly panel. *Accept:* ≥4 metric cards with deltas + sparklines and a non-empty agent brief.
9. **Duplicate-Review worklist** — Admin queue with side-by-side diffs, similarity pills, and Merge / Dismiss / Open-Both. *Accept:* flagged pairs render with recommendation; merge marks the older asset deprecated.
10. **Insights/ROI charts** — Time-range selector, goal-vs-actual cards, cohort table, calibration card, cost-economics, PDF export. *Accept:* charts render for ≥7d of data; export produces a summary.
11. **Admin/roles** — Settings for roles & permissions, integrations, SLA tiers, notifications, taxonomy. *Accept:* role assignment persists; consumer cannot reach admin actions.
12. **Seed data** — Curated 20–30 most-reused internal assets with health and adoption fixtures to beat the cold-start problem. *Accept:* catalog and dashboard render populated on fresh install.
13. **Auth/RBAC** — Three roles (consumer / owner / admin) enforced on approve, merge/deprecate, and admin routes. *Accept:* approve endpoint returns 403 for consumer, 200 for admin.
14. **Playwright happy-flow test** — Automate the Section 8 click-path (Dashboard → Browse Catalog → search "auth" → first result → Asset Detail → Reuse → Confirm adoption). *Accept:* all 7 steps pass against the seeded build.
