# Obol — Financial Health Dashboard: Specification

Status: Ready for implementation
Purpose: Input to design and implementation phases (spec-driven development)

**Starting point for implementation:** begin with the v0.1 scope in §16 —
core library + CLI/TUI. Part 1 (§1–3) is the functional requirements and
should read as the "what" and "why." Part 2 (§4–17) is the "how" — security
design, architecture, tech stack, and phasing. **Development is test-first
for all core-library logic (§5, D9)** — write the failing test before the
implementation. The second interface is a Tauri desktop app (§6.1, §15, §16
v0.3, D43) — **not** the local HTTP endpoint earlier drafts of this spec
called for, which D43 cancelled along with the security design D7 deferred. Recommendation tracking (§13, FR23–FR28) is a later,
separately-phased feature (v0.5, §16) — not part of v0.1's initial scope.

**v0.1 broken into commit-sized tasks:** see [tasks.md](tasks.md).

---

# Part 1 — Functional Requirements

## 1. Overview

A locally-run macOS dashboard that snapshots balances across checking, brokerage,
retirement, and credit accounts, then displays current net worth and per-account
detail. Originally built to complement Quicken Simplifi — Simplifi owning
transaction-level budgeting, this tool owning "what is my financial health right
now." **Revised by D44:** obol now replaces Simplifi for that too, adding
categorized transactions and a monthly spending plan (§11.4, §13.6) alongside the
balance and net-worth view.

**Primary user:** single user, run on-demand (later: on a schedule).

## 2. Functional requirements

### 2.1 Data sources & accounts

- **FR1** — Fetch balances from: Chase (checking, credit card), Vanguard
  (brokerage, 529, money market), Fidelity (401k), and Morgan Stanley/E-Trade
  (stocks/RSUs). See §7 for the connection approach per institution.
- **FR2** — Apple Card (Goldman Sachs) balance is imported via the
  statement-dropbox path (D30) — Wallet app exports a PDF statement, same
  as Chase/Vanguard/Fidelity. Originally planned as manual entry (see
  §7's superseded rationale), before a downloadable statement was found
  to exist after all.
- **FR3 (stretch)** — Student loan and mortgage balances, once servicers are
  chosen.
- **FR4** — Account data is organized into two categories, Asset and
  Liability (the original "Credit/Debit" phrasing was clarified to this —
  see §11 and decision D1).
- **FR5** — Adding, editing, and removing a data source must be possible
  entirely through the UI (CLI/TUI now, the desktop app later — D43) —
  never by hand-editing a config file. See §10.1.

### 2.2 Net worth & display

- **FR6** — The dashboard calculates and displays current net worth (assets
  minus liabilities). See §12.
- **FR7 (stretch)** — Net worth broken down by asset type (cash, retirement,
  brokerage, 529, RSU/stock), presented as a pie chart. See §12.
- **FR8** — Account data is displayed in an easy-to-read format, with assets
  and liabilities visually grouped separately. See §14.
- **FR9** — The UI is colorblind-friendly — status and category are never
  conveyed by color alone. See §14.
- **FR10 (stretch)** — Identify trends in savings/spending, once at least
  two historical snapshots exist. See §14.

### 2.3 Snapshots & history

- **FR11** — Every run creates a snapshot of each connected account.
  Long-term, this runs on a schedule (e.g. biweekly). See §16 (v0.4).
- **FR12** — Snapshots contain no personally identifiable information. See
  §11.1.
- **FR13** — Snapshots are stored as versioned JSON. See §11.2.
- **FR14** — Historical snapshots must still render correctly after the
  app's own logic changes — backward compatibility is a hard requirement,
  not best-effort. See §11.3.

### 2.4 Credentials, security & privacy

- **FR15** — The app prompts for credentials as needed but never persists
  raw bank passwords to disk. See §8.
- **FR16** — Security and privacy take priority over convenience wherever
  the two are in tension. This isn't a single checklist item — it shapes
  every other requirement below it, and is elaborated as its own design
  section rather than scattered notes. See §4.

### 2.5 Reliability

- **FR17** — Basic retry logic on every data-source query, to absorb
  transient issues like timeouts. See §9.
- **FR18** — If a data source is unavailable, its panel clearly indicates
  failure while every other panel continues to render normally. See §9.

### 2.6 Interfaces

- **FR19** — Usable as a CLI/TUI (built first) and, later, as a graphical
  interface — both retained long-term, not one replacing the other. See
  §6.1. **Narrowed by D43:** "both" means the `clap` CLI and the Tauri
  desktop app. The `ratatui` TUI is retired rather than retained, since the
  requirement it exists to satisfy is FR20's, and FR20 is met by the CLI.
- **FR20** — The CLI must be usable for scheduled, headless runs
  without requiring a window to be open. See §6.1.

### 2.7 Plaid usage visibility

- **FR21** — Both interfaces must surface how many of the 10 free-tier
  Plaid Items have been used, since that budget is limited and lifetime.
  See §7.1.

### 2.8 Holdings breakdown

- **FR22** — For holdings-bearing accounts (currently Vanguard
  Brokerage), the dashboard shows a breakdown by asset class (cash,
  fund, individual stock) as proportional bars, so concentration risk
  (e.g. too much of a portfolio in one stock) is visible without leaving
  the dashboard. A finer-grained precursor to FR7's cross-account
  asset-type pie chart — FR7 buckets whole accounts by their
  `account_type` label; this parses individual positions within one
  account. See D31.

### 2.9 Recommendation / financial health tracking

- **FR23** — The dashboard tracks financial-plan recommendations (e.g.
  emergency fund coverage, savings rate, retirement plan probability of
  success, estate-document completion) as discrete metrics with a clear
  status, rather than leaving them static in a one-time PDF. See §13.
- **FR24** — Threshold-based metrics are displayed with a traffic-light
  status (red/yellow/green, or more bands where appropriate), computed from
  either snapshot data or user-supplied inputs. See §13.1, §13.2.
- **FR25** — Checklist-style recommendations (e.g. estate documents,
  insurance in place) are tracked as simple complete/incomplete items, not
  forced into a threshold model that doesn't fit them. See §13.1.
- **FR26** — All thresholds and target values are user-editable, not
  hard-coded to any single financial plan revision, since these change at
  each annual plan review. See §13.2.
- **FR27** — Recommendation status is displayed using the same
  colorblind-friendly, never-color-alone treatment as the rest of the
  dashboard. See §13.2, §14.
- **FR28** — Recommendation tracking rolls out incrementally rather than
  all at once, prioritized by how automatable each recommendation actually
  is. See §13.3, §16.

## 3. Non-goals (v1)

- ~~Not a transaction-level budgeting tool (Simplifi's job).~~ **Withdrawn by
  D44** — transaction categorization and a monthly spending plan are now in
  scope (§11.4, §13.6, v0.6). Investment advice, forecasting and tax
  computation stay out, below.
- Not a multi-user or cloud-hosted product.
- Not a place raw bank credentials (passwords) are ever persisted to disk —
  see §4 for the one narrow, documented exception.
- No investment advice, forecasting, or tax computation.

---

# Part 2 — Technical Requirements & Design

## 4. Security & privacy design

This tool sits directly in front of live banking credentials and full account
balances, so security is treated as a first-class requirement throughout the
spec, not a follow-on concern bolted onto the end. This section is the
technical design behind FR16 (§2.4).

**Threat model — in scope:**
- Other processes or users on the same machine reading snapshot files,
  config, logs, or crash reports.
- Accidental leakage of credentials or balances into logs, error messages,
  clipboard history, or shell history.
- A compromised or malicious third-party dependency exfiltrating data.
- Snapshot data leaving the device unintentionally via a cloud-synced folder.

**Out of scope** (for a personal, single-machine tool): a root-level attacker
already on the machine, physical device compromise, and nation-state-grade
adversaries. Standard macOS protections (FileVault, Gatekeeper, the account
password) are assumed to be the outer perimeter — worth confirming FileVault
is enabled on this machine as a baseline.

**Secrets & credentials:**
- No bank password is ever written to disk, an environment variable, a log
  line, or a crash report, at any point, regardless of which provider is
  active (§8, §10).
- The one exception — the Plaid access token — is stored in macOS Keychain
  with `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` (never synced to iCloud
  Keychain, inaccessible while the device is locked), scoped to this app's
  own access group so no other application can read it.
- **Language choice is driven by this requirement (decision D6, §17):**
  secrets are wrapped in `secrecy` types (preventing accidental exposure via
  `Debug`/logging) and zeroized on drop via `zeroize`, giving a deterministic,
  compiler-enforced cleanup point instead of Python's GC-timed collection.
- **Honest caveat, even in Rust:** `zeroize` shrinks the exposure window, it
  doesn't eliminate it. It doesn't stop a debugger attached via `ptrace`, and
  doesn't by itself prevent a secret from being paged to disk — that would
  need `mlock` as well, which adds complexity for a marginal gain on a
  single-user laptop. The spec should describe this as meaningfully reduced
  risk, not an absolute guarantee.
- No plaintext logging of credentials, full account numbers, or raw
  provider-API responses, at any log level, ever.
- **This app's own Plaid `client_id`/`secret` (decision D20, §17)** — not
  the per-Item access token, which is already covered above, but the
  credential pair this app itself uses to authenticate to Plaid's API —
  is stored in Keychain, the same as the access token, prompted for once
  during setup. Environment variables are a dev/testing convenience only
  (used by this crate's own `#[ignore]`d Sandbox integration tests, per
  Plaid's own guidance to keep API keys out of source and out of
  hardcoded strings), never how the shipped app holds this credential at
  rest.
- **Key rotation:** if `client_id`/`secret` (or any other credential) is
  ever exposed — committed by accident, logged, shared in a bug report —
  rotate it immediately via the Plaid dashboard rather than treating
  exposure as low-severity because it's "only" an API credential and not
  a bank password.

**Data minimization & storage:**
- PII scrubbing (§11.1) is the first line of defense — snapshots contain no
  account numbers or names by design, so a leaked snapshot file is far less
  damaging than a leaked bank statement would be.
- Snapshot and config files are written with restrictive permissions
  (`0600` files, `0700` directory) — never group- or world-readable.
- Default storage location is deliberately **not** `~/Documents`,
  `~/Desktop`, or any path inside an iCloud Drive/Dropbox/OneDrive sync root
  (use e.g. `~/Library/Application Support/FinancialDashboard/`) — scrubbed
  data shouldn't silently propagate to cloud storage. Backing up snapshots to
  the cloud, if ever wanted, should be a separate, explicit opt-in.
- Pseudonymous account keys (§11.2) are **salted** hashes, not raw
  institution identifiers, so they can't be reversed to the real account
  number even if a snapshot file leaks.

**Network & process isolation:**
- All outbound calls (Plaid, WebDriver-driven bank sites) use TLS with
  certificate verification enabled — never disabled for convenience, even in
  development.
- Any local server component binds to `127.0.0.1` only, never `0.0.0.0` —
  the dashboard should never be reachable from the local network, including
  on shared Wi-Fi. This was written for the v0.3 local HTTP interface and is
  now **moot rather than satisfied** (D43): the Tauri desktop app has no
  listening component at all, so there is nothing to bind. The rule stands
  as a constraint on anything that ever does listen.
- Browser automation uses a fresh, isolated browser context per run rather
  than a persistent profile, so bank session cookies don't accumulate on
  disk between runs.

**Supply chain:**
- Dependencies pinned via `Cargo.lock` (committed to version control), not
  loose version ranges, so builds are reproducible and a compromised
  dependency update can't silently slip in.
- Dependency footprint kept intentionally small — each addition is a new
  vector for supply-chain risk in a tool that handles bank credentials.
- No telemetry, analytics, or crash reporting phones home by default. If
  ever added, it must be explicitly opt-in, clearly disclosed, and must
  never include balances or account identifiers.
- **Dependency vulnerability scanning (decision D21, §17):** `Cargo.lock`
  pinning (above) guards against a compromised *update* slipping in
  silently — it doesn't catch a **known** CVE in a dependency already
  pinned. Run `cargo audit` periodically (`make audit`) and deliberately
  bump the lockfile when a security advisory affects something in the
  dependency tree, rather than treating "pinned" as "never touch again."

**Auditability:**
- Each run logs a minimal local history (timestamp, which sources
  succeeded/failed — no balances, no identifiers) so connection health is
  visible over time without the log itself becoming a sensitive artifact.

## 5. Development methodology: test-first

For all **core library logic**, the failing test is written before the
implementation that makes it pass. This isn't a blanket policy applied
uniformly everywhere — different layers of the system warrant different
rigor, and the spec is explicit about which is which:

**Test-first, no exceptions** (deterministic, no live network dependency):
- `Provider` trait contract — tested against fake/in-memory providers, not
  real institutions, so this suite runs instantly and offline.
- Retry/backoff behavior (§9) — attempt count, backoff timing, jitter
  bounds, and that auth failures fail fast without retrying.
- PII scrubbing (§11.1) — explicit tests asserting that no account number,
  name, or raw provider response ever appears in a serialized snapshot.
- Snapshot JSON schema (§11.2) serialization/deserialization, and the
  backward-compatibility migration chain (§11.3) — old-version fixtures must
  still load correctly after every schema change.
- Net worth calculation (§12) — asset/liability summation, exclusion of
  failed sources from the total.
- Plaid Item usage counter (§7.1) — increments on creation, never
  decrements on removal, blocks new connections at 10/10.
- Sources config CRUD (§10.1) — add/edit/remove against `sources.yaml`,
  including the atomic-write behavior.

**Integration-tested, not unit-tested** (real external systems, inherently
non-deterministic — a separate, explicitly lighter-weight tier, not the TDD
loop):
- The real Plaid client against Plaid's **Sandbox** environment (§7) — this
  is where "does the HTTP request/response actually work" gets verified,
  distinct from the unit-tested `Provider` trait contract above.
- `fantoccini`/WebDriver behavior against a real bank-style login flow —
  this is exactly what the v0.1 spike (§16) exists to validate; it's a
  go/no-go check, not something to force into a TDD red-green loop against
  a live third-party site.

**Tooling:** `cargo test` with the standard `#[test]` harness; trait-based
fakes for `Provider` (hand-rolled or via `mockall`) rather than mocking
Plaid/WebDriver directly; `proptest` is worth using for the retry/backoff
jitter bounds and the schema migration chain, where "for all valid inputs,
this invariant holds" is a more natural fit than enumerated example cases.
**Naming note:** the `insta` crate (snapshot testing — captures a value and
diffs it against a saved baseline) is a good fit for the JSON schema tests
in §11.2, but its "snapshot" is a different concept from the app's own
balance snapshots — worth keeping that distinction clear in test names and
comments so the two don't get confused.

## 6. Architecture

```
[Plaid connector]      [Browser automation connector]
        \\                     /
         \\                   /
          v                 v
         Snapshot engine (retry + PII scrub)
                    |
                    v
         JSON snapshot store (versioned, local disk)
                    |
                    v
         CLI  <——— core library ———>  Tauri desktop app (D43)
```

Every data source is implemented behind a common `Provider` interface (see
§10), so the snapshot engine, retry logic, and dashboard never need to know
which institution — or which underlying aggregator — they're talking to.
Swapping Plaid for a different aggregator, or moving a single institution to
browser automation, is a config + one-provider-class change, not a rewrite.

### 6.1 Two interfaces, one core

Everything above the `Provider` layer — snapshot engine, storage, PII
scrubbing, net worth calculation — lives in a single core library with no UI
code in it. Two separate front ends call into that same core:

```
                 core library
      (providers, snapshot engine, storage,
         net worth calc — no UI code)
              /                    \
             /                      \
        CLI                  Tauri desktop app
  (terminal, scriptable)     (native .app window)
```

This isn't just a build-order convenience — both interfaces are meant to
stay around long-term, for different purposes (FR19, FR20, §2.6):

- **CLI** — the right tool for scheduled, headless runs (a `launchd` job
  running a biweekly snapshot shouldn't need a window open), and for
  scripting/debugging during development.
- **Tauri desktop app** — the right tool for day-to-day interactive
  viewing. This becomes the default way you'll actually use the dashboard
  once it exists.

**Revised — see D43** (supersedes D7, narrows D5). The second interface was
originally planned as a local HTTP endpoint at `127.0.0.1:<port>` reached in
a browser, and before that as a native `egui` binary; it is now a Tauri
desktop app. The `ratatui` TUI was the *first* interface and is a third,
transitional one — it retires once the desktop app reaches parity, which is
why "CLI/TUI" is split into "CLI" above. What has not changed, and is the
load-bearing part of this section, is that **no interface contains logic**:
whatever the frontend is, it calls the same core library, and swapping one
for another is a frontend change, never a rewrite.

Because both sit on the same core, nothing built for the CLI/TUI phase is
throwaway work — the desktop-app phase adds a second front end, not a
rewrite. The `ratatui` screens themselves are the one exception, and a
deliberate one (D43): they are retired rather than carried, but everything
they were built on top of is reused unchanged. See §16 for the phased build order and §15 for the specific
libraries behind each interface.

### 6.2 Data flow (the default run)

`main.rs` is a thin `clap` command dispatcher — different subcommands
compose the same core calls differently, so the flow below isn't one
linear function but the body shared by the interactive default command and
(mostly) `obol snapshot`:

- **`obol` (default, interactive TUI):** load sources → fetch → save → render.
- **`obol snapshot` (headless, for `launchd`/FR20):** load sources → fetch
  → save. No render step — logs the per-source outcome (§4 auditability)
  and exits.
- **`obol sources`:** jumps straight to the Sources screen (§10.1) — no
  fetch at all.

**First run branches before any of this.** If `sources.yaml` is missing or
empty, core creates an empty one (§10.1) and the CLI opens directly to the
Sources screen with a prompt to add a source — it does not run a snapshot
against an empty source list and render a blank dashboard.

**Steady-state flow, core calls in order:**

1. `core::sources::load_or_init()` — reads `sources.yaml`, creating it if
   absent (§10.1).
2. `core::snapshot::run(sources, &dyn CredentialSource)` — the snapshot
   engine (§6 diagram). Internally:
   - Providers are instantiated once per **provider type**, not per
     source (so e.g. all Plaid sources share one HTTP client) — looked up
     from the `provider_registry` (§10).
   - Per source, concurrently (sources are independent I/O — §9's
     per-source isolation extends naturally to concurrent fetch, and
     §7.1's rate limits are nowhere near a concern at this volume):
     - Resolve credentials: Plaid sources pull the stored access token
       from Keychain directly (no prompt, §8); `webdriver` and
       `manual_entry` sources go through the `CredentialSource` callback
       (below).
     - Call `provider.fetch()` wrapped in the `RetryIf`-based retry
       policy (§9, D10).
   - Assemble results into a `Snapshot`: PII-scrub (§11.1), build one
     `AccountEntry` per source with `status: "ok"` or `"error"` (§9's
     per-source isolation — one failure never aborts the run).
3. `core::storage::save_snapshot(&snapshot)` — atomic write, `0600`
   (§11.2).
4. `core::storage::load_recent_snapshots(n)` — independent of steps 2–3;
   feeds the Sources screen's "last updated N runs ago" and the stretch
   trend chart (§14), not the net-worth figure itself.
5. `core::networth::calculate(&snapshot)` — pure function, depends
   **only** on the fresh snapshot from step 2, not on step 4's history.
6. **CLI-only, not core:** render (`ratatui`) using the snapshot, net
   worth summary, recent history, and the Plaid Item usage counter (§7.1).

Steps 3 and 4 have no data dependency on each other and can run
concurrently; step 5 depends only on step 2's output, not step 4's.

**The `CredentialSource` callback (decision D12, §17).** §6.1 requires
core to contain no UI code, but §8 requires interactive prompting for
webdriver credentials and the manual-entry balance on every run — both
needed *before* `provider.fetch()` can be called, since `fetch()` takes
`credentials: Option<&Credentials>` rather than prompting internally. The
core snapshot engine takes a trait object rather than importing a UI
crate:

```rust
trait CredentialSource {
    /// Called once per source that needs interactive input this run
    /// (webdriver credentials, or the manual-entry balance). Never called
    /// for Plaid sources — those resolve from Keychain internally.
    fn provide(&self, source: &SourceConfig) -> Option<Credentials>;
}
```

The CLI implements this with a masked terminal prompt; the Tauri desktop
app (§15, D43) implements it as a form in the window, resolved through a
Tauri command. This is what lets both
front ends share `core::snapshot::run()` unchanged, consistent with
§6.1's "same core, two interfaces."

### 6.3 Statement import (parked/parallel alternative)

A third `Provider` implementation (decision D28, §17), alongside Plaid and
WebDriver: parses the current balance out of a PDF statement the user has
already downloaded (manually, or auto-saved via a Mail rule — that plumbing
is outside this app) into a per-source directory
(`provider_config.watch_dir`).

- **Scans on each `fetch()` call, no background watcher.** §6.2's flow is
  already synchronous (load → fetch → save → render, one invocation), so
  there's nothing for a filesystem watcher to add — the provider just lists
  `watch_dir` for unprocessed files each time it's called, the same way
  Plaid makes a live API call each time. No `notify`-crate dependency.
- **One directory = one account** (same one-source-one-account convention
  as D23), disambiguated via an optional `account_number_last4` in
  `provider_config` when a single statement covers multiple accounts at
  the same institution.
- **PII handling matches §11.1's existing rule exactly:** the raw account
  number/holder name a statement PDF contains are read into memory only
  long enough to derive the hashed `account_key` (same
  `hash_account_number` call `PlaidProvider` already uses) — never
  persisted, and the source PDF itself is never copied or archived by the
  app. The user's own dropbox directory remains the only copy.
- **Does not touch §3's "not a transaction-level budgeting tool"
  non-goal.** This provider extracts one balance figure per statement,
  never per-transaction detail — no categorization or trend abstraction
  is introduced anywhere in this design.

## 7. Data source strategy

Per your direction: **aggregator where a free option exists, browser automation
otherwise.**

| Institution | Account(s) | Recommended path | Notes |
|---|---|---|---|
| Chase | Checking, credit card | Plaid (free Trial tier) | Well-supported OAuth institution — confirmed working end-to-end against real Production data |
| Vanguard | Brokerage, 529, money market | **Browser automation** (revised — see D25) | **Confirmed via real Production testing: Plaid does not support Vanguard at all**, not a sub-account nuance as originally assumed. Reactivates the fantoccini spike (§16, task 21) — Vanguard is now a concrete real target, not a parked "no institution available" item |
| Fidelity | 401k | Plaid, **pending Compliance Center approval** (see D25) | **Confirmed via real Production testing:** Plaid connects but returns "no eligible accounts" — matches the Compliance-Center-gating risk already flagged below, now observed directly rather than theoretical. Blocked until that approval is requested and granted, or abandoned in favor of browser automation like Vanguard |
| Morgan Stanley / E-Trade | Stocks, RSUs | Plaid | Not yet tested against real Production — confirm before assuming it works, given Vanguard/Fidelity's results |
| Apple Card (Goldman Sachs) | Credit card | **Statement import** (revised — see D30) | Originally planned as manual entry (D3) — no aggregator/browser path exists, and it was assumed no downloadable statement existed either. Corrected: the Wallet app exports a PDF statement, same as every other statement-import institution, so it uses that path instead of ever needing `ManualEntryProvider` built. |
| Student loans (stretch) | TBD | Browser automation | Servicer TBD; revisit once selected |
| Mortgage (stretch) | TBD | Browser automation | Servicer TBD |

Statement import (PDF dropbox, §6.3, D28) is a parked/parallel alternate
path for any institution above — not a replacement for the recommended
path in the table, just an option `sources.yaml` can pick per source when
live automation isn't practical. Chase is the reference implementation.

**Why Plaid first:** Plaid offers a free Trial plan for new US/Canada teams
supporting up to 10 live Production accounts with real data — comfortably
covers your 5 non-Apple-Card institutions. No cost, no per-call billing,
until you exceed 10 linked accounts. Decision D22 (§17) separately
confirmed via real Sandbox testing that the Balance product alone —
call-based, no recurring per-account fee — returns usable current-balance
data for every account type this project needs, so Investments and
Liabilities (each normally subscription-billed per Item, waived under
Trial) aren't needed at all. That keeps cost low even if this project
ever outgrows Trial.

**What "Item" actually means:** a Plaid Item is one login at one institution,
not one account. Estimated Item usage for this project, revised per D25's
real-testing findings (Vanguard isn't reachable via Plaid at all; Fidelity's
status is pending Compliance Center approval):

| Institution | Accounts | Items |
|---|---|---|
| Chase | Checking + credit card | 1 (assuming shared login) — confirmed |
| Vanguard | Brokerage + 529 + money market | 0 — not a Plaid Item, browser automation instead |
| Fidelity | 401k | 1, if Compliance Center approval is granted; 0 otherwise |
| Morgan Stanley/E-Trade | Stocks/RSUs | 1 (unconfirmed) |
| **Total** | | **~2-3 of 10** once Fidelity's status resolves, well under budget |

**Balance is the only Plaid product this project needs (decision D22, §17)**
— confirmed via real Sandbox testing that it returns usable current-balance
data for checking, brokerage, retirement, and credit accounts alike, so
Investments and Liabilities (each a separate, per-account/month-billed
product) were dropped from the client entirely.

**Two implementation gotchas to design around:**

- **The 10-Item cap is lifetime, not concurrent.** Removing an Item via
  `/item/remove` does not free a slot. Relinking the same institution
  repeatedly while debugging burns Items permanently. **Confirmed directly
  against Plaid's own docs** (glossary, checked during task 9): "Calling
  `/item/remove` on the Trial plan does not free up slots against your
  10-Item cap. If you've reached the limit, you'll need to upgrade to a
  paid Production plan to connect more." — not just an assumption carried
  over from earlier drafting. **All development and
  integration testing should happen against Plaid's Sandbox environment**
  (fake institutions, unlimited free relinking); only link real institutions
  in Production once the connector code is stable, to conserve the budget.
- **Fidelity requires additional approval — confirmed, not just flagged in
  Plaid's docs.** Real Production testing (D25) returned "no eligible
  accounts" for a real Fidelity 401k. Plaid's docs' warning that Fidelity
  (and Charles Schwab) can need an extra access request via the Compliance
  Center matches this exactly. Next step is requesting that approval via
  the Plaid dashboard, not a code change.

**Access token persistence:** resolved in decision D2 (§17) — Plaid access
tokens are stored in macOS Keychain, scoped and revocable independent of any
real bank credentials. See §17 for the reasoning.

### 7.1 Item usage tracking & API rate limits

**Item usage must be surfaced in both interfaces (FR21, §2.7; decision D8,
§17).** Plaid does not expose an API to query how many of your 10 Trial
Items you've used — there's no "remaining quota" endpoint. That number has
to be tracked by the app itself, and it has to be a **lifetime counter**,
not a count of currently-configured Plaid sources, since `/item/remove`
doesn't free the cap (§7).

- A `plaid_items_created_lifetime` counter lives in local app state
  (alongside `sources.yaml`, same `0600` file protection as §4 — not a
  secret, but still worth protecting from accidental corruption).
- Incremented exactly once, at the moment a new Plaid Item is successfully
  created (public token exchanged for an access token) — during the Sources
  screen's "Connect via Plaid" flow (§10.1). Never decremented, including
  when a source is later removed.
- **Both the CLI/TUI and the (future) desktop app display this
  prominently** — e.g. "Plaid Items: 4/10 used" in the TUI header and on the
  Sources screen — not buried in a details view.
- Warn clearly at 8/10; block the "Connect via Plaid" flow entirely at
  10/10 with a message pointing at alternatives (a `webdriver` or
  `manual_entry` source instead, or upgrading off Trial).
- Because this number can't be reconstructed from Plaid if local state is
  ever lost, it's worth an occasional manual cross-check against the count
  shown on Plaid's own Dashboard (dashboard.plaid.com) — there's no
  programmatic way to self-heal this counter if it drifts.

**API rate limits (Production, from Plaid's docs) — not a practical
constraint for this project, but worth knowing:**

| Endpoint | Per-Item limit | Per-client limit |
|---|---|---|
| `/accounts/balance/get` (primary one we'll use) | 5/min, 30/hour | 1,200/min |
| `/accounts/get` | 15/min | 15,000/min |
| `/auth/get` | 15/min | 12,000/min |
| `/identity/get` | 15/min | 2,000/min |

A biweekly run making one balance call per Item is nowhere near these. The
one place this is worth designing around: **repeated manual runs while
debugging in the same hour** could approach the 30/hour-per-Item cap on
`/accounts/balance/get`. The retry policy (§9, 3 attempts with exponential
backoff) doesn't meaningfully contribute to this on its own — but if the TUI
detects several consecutive runs against the same Item within a short
window, it should surface a soft warning rather than silently eating into
that budget. Sandbox has no such concern (100/min per Item), reinforcing the
existing guidance to do iterative testing there (§7).

## 8. Credential handling

- Every run prompts for credentials needed by that run's active sources
  (masked input, works identically in CLI/TUI and the desktop app) —
  except Plaid sources, which use a stored access token instead (decision
  D2, §17).
- **Implementation:** this prompting is threaded through the core snapshot
  engine via the `CredentialSource` trait (§6.2, decision D12) rather than
  core importing a UI crate directly — one callback interface, implemented
  differently by each front end.
- Non-Plaid credentials (browser automation passwords) are wrapped in
  `secrecy::Secret` immediately on input, live only for the duration of that
  source's fetch call, and are zeroized on drop via `zeroize` — see §4 for
  what this guarantees and what it doesn't. No writes to disk, environment
  variables, or logs.
- Plaid access tokens are stored in macOS Keychain (via the `security-framework`
  crate) under a single, documented, narrowly-scoped entry
  (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`, own access group, not
  iCloud-synced) — inspectable and revocable independent of any real bank
  password, and independent of any other provider's credentials.
- Credential shape is provider-defined (see §10), so this asymmetry is
  contained entirely inside the Plaid provider implementation; the rest of
  the system treats "credentials" as an opaque, provider-specific value.

## 9. Retry & failure handling

- Each connector call wrapped in retry logic: **3 attempts, exponential
  backoff starting at 2s, doubling, ±20% jitter**, hard timeout of 15s per
  attempt.
- Retries apply to transient errors (timeouts, 5xx, connection resets) only —
  not to auth failures, which fail fast.
- **Implementation: `tokio-retry`'s `RetryIf`** (decision D10, §17) —
  `ExponentialBackoff::from_millis(2000).map(jitter).take(3)` for the
  strategy, with a `condition` closure that inspects the error and returns
  `false` for auth failures so they short-circuit instead of retrying. The
  per-attempt 15s hard timeout wraps each call via `tokio::time::timeout`,
  since `tokio-retry` itself doesn't impose one.
- **Per-source isolation:** a failed source produces a `status: "error"` entry
  in the snapshot with a human-readable message; it does not raise or abort
  the run. The dashboard renders every other panel normally and shows a clear
  "data unavailable" state for the failed one (not a blank or crashed panel).

### 9.1 Failure modes beyond per-source retry

The scenarios above cover one source failing transiently. The following are
distinct failure modes, worked through explicitly rather than left as
implicit gaps (decision D13, §17):

- **All sources fail in one run.** Net worth (§12) is only ever computed
  over `status: "ok"` accounts — if that set is empty, the dashboard does
  not render "$0" (indistinguishable from a genuine zero net worth). It
  shows an explicit failure state instead ("Net worth unavailable — 0/N
  sources returned data this run"), with every per-source panel still
  showing its own individual error.
- **Snapshot persistence is best-effort, not blocking.** If
  `core::storage::save_snapshot` fails (disk full, permissions, unexpected
  I/O error), the run does not abort — the CLI/TUI still renders the
  in-memory snapshot just fetched, but surfaces a clear warning that this
  run's data was not written to history (FR11's "every run creates a
  snapshot" didn't hold this time). The failure is logged (§4
  auditability) but never blocks the user from seeing what was just
  fetched.
- **A Plaid Keychain read failure is treated as a relink signal, not a
  generic error.** If the stored access token can't be read (locked
  Keychain, revoked/missing entry), that source's panel shows `status:
  "error"` with a message pointing directly at the Sources screen's
  existing "Reconnect" flow (§10.1's update-mode Link) — a missing or
  invalid token means the Item needs to be re-linked, not retried.
- **A `sources.yaml` that fails to parse** (YAML syntax error, structurally
  invalid) blocks that run entirely and says so plainly — "`sources.yaml`
  could not be parsed: `<underlying error>`" — rather than silently
  falling back to an empty source list or guessing at a partial parse. The
  whole file is unusable until it's fixed (from the Sources screen, or by
  hand, since it's still a plain YAML file on disk).
- **A syntactically valid entry referencing an unknown `provider:` name**
  (typo, or a provider not yet implemented) is a **per-source** failure,
  not a whole-run failure, consistent with this section's isolation
  principle — that one source gets `status: "error"` ("unknown provider:
  'x'"), every other valid source fetches normally.
- **WebDriver infrastructure failures are a distinct error category from a
  bad login**, and are not retried (retrying doesn't fix a missing
  `chromedriver`/`geckodriver` binary or a WebDriver session that failed
  to start) — same fail-fast treatment as auth failures, but with a
  diagnosable message distinct from "login failed" (e.g. "chromedriver not
  found on PATH" vs. "authentication failed").
- **Concurrent runs are serialized with an advisory file lock**, not left
  to race — a scheduled `launchd` run (§16, v0.4) overlapping with an
  interactive session could otherwise double-write `sources.yaml`, corrupt
  an in-progress atomic write, or double-increment the Plaid Item counter
  (§7.1). A single lock file (`.lock` in the app's storage directory, §4)
  is held for the duration of the write-critical sections — config writes,
  snapshot writes, Item counter increments — using an OS-level advisory
  lock (`flock`, via the `fd-lock` crate — checked during task 12 that
  `fs2`/`fslock` are both unmaintained since 2018/2021 respectively;
  `fd-lock` is actively maintained, last published 2025; a plain
  `std::sync::Mutex` doesn't help here since these are separate
  processes, not threads). A run that can't acquire the lock within a
  short timeout exits with a clear "another instance appears to be
  running" message rather than blocking indefinitely.

## 10. Connector architecture (source-agnostic, provider-swappable)

Two deliberately separate concepts, so that moving away from Plaid — in whole
or for a single institution — never touches the snapshot engine, retry logic,
storage layer, or dashboard:

- **Source** — a config-driven declaration of *one real-world account*
  ("Chase checking" — not "Chase checking + credit card"; see D23 for why
  that's per-account, not per-login). Owns category, type, institution
  name, and which provider reaches it.
- **Provider** — the mechanics of *how* to reach a class of source: Plaid,
  WebDriver-based browser automation, manual entry, and (later, if desired)
  something like SimpleFIN or Yodlee. A provider knows nothing about any
  specific institution — it just implements the trait.

```rust
trait Provider {
    /// Returns balances for this source. Returns Err on failure — retry
    /// and error-capture happen in the snapshot engine, not here.
    fn fetch(
        &self,
        source: &SourceConfig,
        credentials: Option<&Credentials>,
    ) -> Result<Vec<Box<dyn Account>>, ProviderError>;
}

fn provider_registry() -> HashMap<&'static str, Box<dyn Fn() -> Box<dyn Provider>>> {
    let mut m: HashMap<&'static str, Box<dyn Fn() -> Box<dyn Provider>>> = HashMap::new();
    m.insert("plaid", Box::new(|| Box::new(PlaidProvider::new())));
    m.insert("webdriver", Box::new(|| Box::new(WebDriverProvider::new()))); // fantoccini-based
    m.insert("manual_entry", Box::new(|| Box::new(ManualEntryProvider::new())));
    // future: "simplefin" => SimpleFinProvider
    m
}
```

Sources are declared in `sources.yaml`, each pointing at a provider by name:

```yaml
sources:
  - id: chase_checking
    provider: plaid
    category: asset
    type: checking
    institution: chase
    account_salt: "b64:9fQxK2..."  # generated once at add-time, §11.1
    provider_config:
      plaid_institution_id: ins_56
      plaid_account_id: "9pwLNPvLjnsDVA4qx8NoHPrdNy6vldt4NpKWx"  # D23

  - id: vanguard_investments
    provider: plaid
    category: asset
    type: brokerage
    institution: vanguard
    account_salt: "b64:71pLm8..."
    provider_config:
      plaid_institution_id: ins_12

  - id: apple_card
    provider: manual_entry
    category: liability
    type: credit_card
    institution: goldman_sachs
    account_salt: "b64:3dRzT0..."

  - id: student_loan_navient
    provider: webdriver
    category: liability
    type: student_loan
    institution: navient
    account_salt: "b64:eV9wCq..."
    provider_config:
      login_url: "https://navient.com/login"
```

**Credential shape** is provider-defined (see above), so this asymmetry is
contained entirely inside the Plaid provider implementation; the rest of the
system treats "credentials" as an opaque, provider-specific value.

**What this buys you:**

- **Removing a source** = deleting its entry in `sources.yaml`.
- **Adding a source** = new entry, referencing an existing provider if one
  fits.
- **Moving one institution off Plaid** (e.g. Vanguard support gets flaky) =
  write a new provider or point that source at `webdriver`, change one
  `provider:` field. Every other source is untouched.
- **Moving off Plaid entirely** (e.g. cost, ToS changes, or the Trial Item
  budget runs out) = implement one new `Provider` (say, `SimpleFinProvider`)
  and bulk-update the `provider:` field across `sources.yaml`. The snapshot
  engine, PII scrubbing, retry wrapper, JSON schema, and dashboard require
  **zero code changes** — they only ever see the `Provider` trait and
  `AccountBalance` output, never a Plaid-specific type.
- Credential shape varies by provider (Plaid: a stored access token; browser
  automation: username/password prompted each run; manual entry: none) — the
  `credentials` parameter is provider-defined, so this variance stays fully
  contained inside each provider implementation.

### 10.1 Managing sources through the UI

`sources.yaml` remains the underlying file on disk (git-friendly, inspectable,
scriptable) — but it's no longer hand-edited. A **Sources** screen in the
dashboard reads and writes it directly, so add/edit/remove never requires
opening a text editor (FR5, §2.1).

**First run:** if `sources.yaml` doesn't exist yet, the TUI creates an empty
one (`sources: []`, `0600`, in the storage path from §4) rather than
erroring, and opens directly to the Sources screen with a short prompt to
add the first source — not an empty net worth dashboard showing nothing.

**Provider-described config schemas.** Each `Provider` declares its own
config shape as a `serde`-deserializable struct:

```rust
#[derive(Deserialize, Serialize)]
struct PlaidProviderConfig {
    plaid_institution_id: String,
}

#[derive(Deserialize, Serialize)]
struct WebDriverProviderConfig {
    login_url: String,
}

#[derive(Deserialize, Serialize)]
struct ManualEntryProviderConfig {} // no extra fields needed
```

The "add/edit source" form is **generated from whichever schema the selected
provider declares** — pick a provider from a dropdown, the relevant fields
appear. This is what keeps the UI itself provider-agnostic: adding a new
provider later (e.g. SimpleFIN) means writing its config model, and the UI
gains a working form for it with no UI code changes.

**Add flow, generic case** (manual entry, browser automation): fill in id,
display name, category, type, institution, provider-specific fields →
generate a random `account_salt` for this source (§11.1, D15) → write new
entry to `sources.yaml` (atomic write — temp file + rename, so a crash
mid-write can't corrupt the config).

**Add flow, Plaid case** — needs an interactive auth step, not just form
fields, since Plaid Link is a hosted authentication flow:
1. "Connect via Plaid" button calls `/link/token/create` configured for
   Hosted Link.
2. Dashboard displays the returned URL (opens in system browser, or as a QR
   code for completing on your phone).
3. Dashboard polls `/link/token/get` (results available for 6 hours post-
   session) until the session completes.
4. On success, exchanges the `public_token` for an `access_token`, stores it
   in Keychain, and **increments `plaid_items_created_lifetime` (§7.1)
   exactly once** (the counter tracks Items/logins, not accounts — see
   D23). The Link response includes every account under that Item (e.g.
   checking + savings + a cash management account, per real Sandbox
   testing) — the dashboard lets you pick which of those to actually
   track, and **writes one `sources.yaml` entry per selected account**
   (D23), each with its own freshly generated `account_salt` (§11.1) and
   a `plaid_account_id` in `provider_config` identifying which specific
   account it is. No separate webhook server needed for a single-user
   local tool.

**Why up to 6 hours (decision D18, §17):** that's Plaid's own guarantee
window for how long a completed Link session's result stays retrievable
via `/link/token/get` — not a typical completion time. Most sessions
complete in minutes, but the Hosted Link flow is explicitly built for
"scan the QR code on your phone," so a user could plausibly start it, get
distracted, and finish it later. Polling therefore runs as a **background
async task** (`tokio::spawn`, polling on an interval, not a blocking loop)
so the TUI stays responsive and the user can navigate away from the
Sources screen while a Link session is pending, rather than the whole
interface freezing until it completes or times out. The pending session is
cancelable from the Sources screen.

**Edit flow:** re-opens the same generated form pre-filled with current
values. For Plaid sources specifically, "Reconnect" re-runs Link in **update
mode** (Plaid's mechanism for repairing a broken Item or adding accounts)
rather than requiring a full re-auth.

**Remove flow — cleanup matters more than deleting a config line:**
- Manual entry / browser automation sources: delete the `sources.yaml` entry.
  Nothing external to clean up.
- **Plaid sources: call `/item/remove` before deleting the config entry.**
  This releases the Item and ends any subscription billing tied to it
  (Investments/Liabilities are subscription-billed products — see §7).
  Skipping this step leaves a dangling Item that still counts against the
  10-Item Trial budget and could incur charges after upgrading off Trial.
  The UI should make this an explicit, confirmed action ("Remove and
  disconnect from Plaid") rather than a silent side effect.
- The corresponding Keychain entry is deleted in the same step.

## 11. Data model

**Terminology note (decision D1):** the original requirements used "Credit"
and "Debit" — read as **Asset** (checking, brokerage, 401k, RSUs) vs.
**Liability** (credit card balances, mortgage, student loans), the standard
net-worth framing (FR4, §2.1).

Account types (extensible list, not a hardcoded enum in the schema — new types
shouldn't require a schema version bump):

- Assets: `checking`, `money_market`, `brokerage`, `retirement_401k`, `529`, `rsu_stock`
- Liabilities: `credit_card`, `mortgage`, `student_loan`

**Shared `Account` trait (decision D11, §17).** Mirroring the `Provider`
trait's role in §10, `Asset` and `Liability` implement one common `Account`
trait rather than being distinguished by scattered `if category == ...`
checks throughout net worth calc (§12) and dashboard rendering (§14):

```rust
trait Account {
    fn account_key(&self) -> &str;
    fn institution(&self) -> &str;
    fn balance(&self) -> Option<f64>;
    fn status(&self) -> &AccountStatus;
    /// Signed contribution to net worth — positive for assets, negative
    /// for liabilities. Centralizes the one place that sign logic lives.
    fn net_worth_contribution(&self) -> f64;
}

struct Asset { account_key: String, institution: String, r#type: String, balance: Option<f64>, status: AccountStatus }
struct Liability { account_key: String, institution: String, r#type: String, balance: Option<f64>, status: AccountStatus }
```

`Provider::fetch` (§10) returns `Vec<Box<dyn Account>>` instead of a bare
struct — a provider already knows a source's category from `SourceConfig`
(the `category:` field in `sources.yaml`), so it constructs an `Asset` or
`Liability` directly. Net worth calc (§12) and dashboard rendering (§14)
then only ever call `.net_worth_contribution()` / `.balance()` /
`.status()` through the trait, never branch on category by hand. This is a
runtime/domain-layer abstraction only — it doesn't change the on-disk JSON
schema (§11.2), which stays a flat `category` field per record; the storage
layer converts trait objects to/from that flat shape at the serialization
boundary.

**Balance representation (decision D16, §17):** kept as `f64` throughout —
the trait, the schema, and the summation in §12 — rather than a
decimal/cents-based type. This is a glance-at-it net worth dashboard, not
an accounting/reconciliation tool, so sub-cent float drift across a
handful of account balances is an accepted, deliberate tradeoff, not
deferred technical debt.

### 11.1 PII scrubbing rules

Snapshots store **no**: account numbers, account holder name, institution
login identifiers, or raw API response payloads. Snapshots store **only**:
institution name, a locally-generated, **salted** pseudonymous account key
(so the same account can be tracked run-over-run for trend analysis without
storing — or being reversible to — the real account number), category,
type, balance, currency, and timestamp.

**Salt storage (decision D15, §17):** the salt is generated once, per
source, at the moment that source is added (§10.1's add flow), and stored
alongside that source's entry in `sources.yaml` (`account_salt` field) —
not regenerated per run (which would break run-over-run tracking) and not
a single install-wide salt (which would let two leaked snapshots from
different installs be correlated). `sources.yaml` already carries the same
`0600` protection as snapshot files (§4), so this doesn't introduce a new
class of sensitive file — it's a config-adjacent value living where the
rest of that source's non-secret configuration already lives, a pragmatic
"for now" choice rather than a permanent one.

Storage hardening (see §4 for full rationale):
- Snapshot and config files written with `0600` permissions, containing
  directory `0700`.
- Default storage path is outside any cloud-synced folder (e.g.
  `~/Library/Application Support/FinancialDashboard/`), not `~/Documents`,
  `~/Desktop`, iCloud Drive, or Dropbox.
- **Storage path is fixed (not configurable) in v1** (decision D17, §17) —
  deferred rather than designed now, since an override mechanism
  immediately reopens the exact question this bullet exists to close
  (validating the override doesn't land in a cloud-synced folder).
  Configurability is a named v0.4 stretch item (§16).

### 11.2 Snapshot JSON schema

```json
{
  "schema_version": 1,
  "snapshot_id": "b3f1...(uuid)",
  "created_at": "2026-06-30T09:15:00-07:00",
  "accounts": [
    {
      "account_key": "sha256:9f2a...",
      "source_id": "chase_checking",
      "institution": "Chase",
      "category": "asset",
      "type": "checking",
      "balance": 4213.55,
      "currency": "USD",
      "status": "ok"
    },
    {
      "account_key": "sha256:71bd...",
      "source_id": "apple_card",
      "institution": "Goldman Sachs",
      "category": "liability",
      "type": "credit_card",
      "balance": null,
      "currency": "USD",
      "status": "error",
      "error_message": "Manual entry not provided for this run"
    }
  ]
}
```

Net worth is **computed at render time** from raw balances, not stored in the
snapshot — this lets the calculation logic evolve (e.g. how RSUs are valued)
without invalidating historical snapshots.

### 11.3 Backward compatibility

- `schema_version` is mandatory on every snapshot file.
- The dashboard's snapshot loader runs a migration chain
  (`migrate_v1_to_v2`, etc.) in memory when loading an older snapshot —
  stored files are never rewritten.
- New account types are additive and don't require a version bump; only
  breaking structural changes (field renames/removals) do.
- **Forward compatibility, not just backward (decision D14, §17).** A
  snapshot written by a **newer** version of the app (e.g. after
  reinstalling an older binary, or during a downgrade) is not rejected
  outright either. Deserialization relies on serde's default lenient
  behavior (no `#[serde(deny_unknown_fields)]`), so unrecognized fields
  and unrecognized account `type` values are ignored rather than causing a
  parse failure — the binary parses what it can and ignores what it
  can't, surfacing a visible-but-non-fatal note that some data from a
  newer schema version was skipped, rather than failing to load the
  snapshot at all.

### 11.4 Transactions (D44)

Transactions are a **separate store from snapshots**, not a field on them.
Snapshots stay balance-only and PII-free (§11.1, FR12 unchanged); a
transaction's description can name a person (a Zelle recipient, a Venmo
memo), so transactions are a new sensitive file class instead.

```rust
pub struct Transaction {
    pub source_id: String,   // the obol source (sources.yaml id) it belongs to
    pub id: String,          // the provider's id, unique within that source
    pub posted: Date,        // stored as "YYYY-MM-DD"
    pub amount: f64,         // signed: negative is money out (D16's f64)
    pub description: String, // raw, exactly as the provider gave it
}
```

- **Posted only.** Providers return posted transactions and skip pending
  ones, whose amounts and descriptions can change on posting (#38). There is
  no `pending` field, so storage can't hold one.
- **Provider-neutral.** A `TransactionProvider` trait, separate from
  `Provider` (§10), so balance-only providers needn't implement it.
  SimpleFIN doesn't use it: one SimpleFIN request returns every account's
  balance and transactions together, so it syncs as below instead of per
  source.
- **SimpleFIN sync (#38).** Every Refresh sends one request for every
  balance plus the transactions from 7 days before the last day already
  fetched, so late postings arrive; the snapshot run then reuses that
  request. An account fetched for the first time is backfilled six months,
  in requests filtered to it. The Bridge serves at most 90 days per request,
  so longer spans are split, newest first: a failed request leaves the
  account's fetched range where the next Refresh resumes. "Load earlier" on
  the Transactions screen fetches the 90 days before the earliest day
  fetched, one request per press. `simplefin_sync.json` records each
  source's fetched range. Every request counts against the Bridge's daily
  request budget (#37).
- **Storage.** One JSON file per calendar month,
  `transactions/YYYY-MM.json`, upserted on (`source_id`, `id`). Same
  protections as every other file here (§4): atomic temp-file-plus-rename
  writes, `0600` files in a `0700` directory. JSON rather than SQLite because
  the volume is a few hundred rows a month and SQLite would add a C
  dependency (§4).
- **Never logged.** No description or amount appears in a `tracing` line, at
  any level, matching §4's rule for balances.

**Categorization** is computed when transactions are read, never stored on
them, so editing a rule re-categorizes the past as well as the future. Each
transaction gets a **merchant key** (its description uppercased, with
payment-processor and wallet prefixes such as `SQ *` and `APLPAY`, store
numbers, a street number glued to the name (`ST380` → `ST`), card digits,
phone numbers, URLs and trailing city/state/zip stripped, then aliased:
`AMZN` → `AMAZON`), and then a category, first match wins:

1. A rule in `merchant_rules.yaml` — written by an edit in the app, or
   learned from a Simplifi export. The longest rule whose words lead the key
   wins, so the rule `TRADER JOES` also covers `TRADER JOES PASADENA`, where
   a bank appended a city the rule's name lacked.
2. Transfer pairing: an equal and opposite amount on a different source
   within 5 days, each transaction paired at most once. Tagged `Transfer`.
3. Built-in defaults: common merchants, plus transfer keywords such as
   `AUTOPAY` and `PAYMENT THANK YOU`.
4. `Uncategorized`.

Categories are flat strings seeded from Simplifi's top-level list; an
imported `Parent:Child` category maps to its parent. No LLM or network call
is ever made in this path (#35).

**The Simplifi import** learns categories, and only categories, from
Simplifi's transactions export, chosen with the native file picker on the
Transactions screen (the webview reads the chosen file and hands its text
over, so the app never needs a path or folder access). SimpleFIN supplies every transaction, so importing Simplifi's too
would count each purchase twice. It reads the `Account`, `Payee`,
`Category` and `Exclusion` columns, and is **additive**: it seeds a rule
only for a merchant that has none, so earlier imports and edits in the app
always stay.

- A merchant's seeded rule is the category Simplifi used most for it, ties
  going to the alphabetically first. Uncategorized rows don't vote.
- Excluded rows, `Transfer`, `Credit Card Payment`, `Balance Adjustment`
  and a category naming one of the export's accounts all map to `Transfer`.
  `Utilities`, `Personal Income` and `Fees & Charges` map to `Bills &
  Utilities`, `Income` and `Fees`; any other category is kept as is.
- One malformed row fails the whole import before anything is written, and
  the error names the row number, never its payee.

## 12. Net worth & breakdown logic

- **Net worth** = sum(asset balances) − sum(liability balances), computed only
  over accounts with `status: "ok"` for that run, with a visible note of which
  sources were excluded due to failure. Implemented as a sum of
  `.net_worth_contribution()` (§11) across all `Account` trait objects — the
  asset/liability sign logic lives in exactly one place, not duplicated in
  the summation code.
- **All sources failed:** net worth is not shown as `$0` — see §9.1's
  explicit "unavailable" state for this case.
- **Stretch — asset breakdown pie chart:** group by `type` (cash, retirement,
  brokerage, 529, RSU/stock), rendered as a pie chart.

## 13. Recommendation tracking (financial health metrics)

Your advisor's plan (and any future revision of it) contains a set of
concrete, checkable recommendations — an emergency fund target, a savings
rate, insurance coverage, estate documents, a retirement plan's probability
of success. Right now these live in a PDF you read once. This section
generalizes them into first-class, continuously-visible metrics — the same
"don't bury the important number" treatment already given to the Plaid Item
usage counter (§7.1), just applied more broadly (FR23, §2.9).

### 13.1 Recommendation types

Not every recommendation fits the same shape, so four distinct kinds are
modeled rather than forcing everything into one:

**A. Threshold metrics computed from snapshot data alone** — no new user
input needed beyond what Obol already fetches:
- Emergency fund coverage: cash + money-market balances (already categorized
  as `checking`/`money_market` types, §11, surfaced through the same
  `Account` trait that §12's net worth calc already relies on) divided by a
  target monthly-expense figure. Editable default bands: <6 months red, 6–9
  months yellow, >9 months green (illustrative starting point — see FR26 on
  editability).

**B. Threshold metrics needing a small amount of user-supplied context** —
Obol doesn't and shouldn't try to derive these from balances alone:
- Retirement savings rate: needs annual income and annual retirement
  contributions as inputs, since Plaid's Balance product (§7, D22) doesn't
  expose "how much did I contribute this year." Editable default bands:
  <10% red, 10–20% yellow, ≥20% green.
- Target monthly spend: this one is explicitly a *moving target*, not a fixed
  threshold — a glidepath (start value, step size, floor, and an optional
  ceiling event) rather than a static band.
- 529 education percent-funded: needs the same kind of forward-looking
  calculation your advisor's software already does (current 529 balance,
  projected growth, and total cost) — Obol tracks the percentage as a
  manually-updated number from each plan revision rather than attempting to
  replicate a full education-funding projection itself.

**C. Externally-computed metrics, manually re-entered periodically** — Obol
has no way to calculate these itself; it can only store and display the last
known value plus how stale it is:
- Retirement plan probability of success (from your advisor's Monte Carlo
  tool). Editable default bands: <70% red, 70–85% yellow, >85% green
  (standard industry convention, not specific to your plan).
- Any other advisor-computed projection you want tracked over time.

**D. Checklist items** — no threshold at all, displayed the same way the
Plaid Item usage counter shows "X/10". As of v0.5b (D37), each item's status
is **tri-state** — `Complete`, `Incomplete`, or `Not Applicable` — not a
plain complete/incomplete boolean. `Not Applicable` is a per-item, user-set
manual override for "this doesn't apply to me," and is excluded from both
the numerator and denominator of the "X/N complete" figure (only
`Complete`/`Incomplete` items count toward N):
- Estate documents (Will, Revocable Living Trust, Medical POA, Financial POA,
  Living Will, HIPAA release) — "4/6 complete," etc.
- Own-occupation disability insurance in place
- Term life insurance in place
- Retirement account rollover(s) completed
- Roth vs. pre-tax 401(k) election
- FSA enrollment
- ESPP participation / immediate-sale discipline

This is a **fixed, hardcoded list of exactly these 7 items** for v0.5b —
not user-addable/removable (unlike types A–C's config-driven model, §13.2).

**No precondition/auto-hide mechanism in v0.5b (D37).** An earlier draft of
this section described an optional per-item precondition (e.g. "only show
once `home_purchased` is true") to hide an irrelevant item entirely rather
than showing it as perpetually incomplete. That mechanism is deferred —
`Not Applicable` is the manual escape hatch instead: all 7 items are always
shown, and marking one `Not Applicable` is a manual, user-driven action, not
an automatic inference from other state. A deliberate simplification, not a
dropped requirement — `Not Applicable` and a future automatic `Hidden` state
aren't mutually exclusive, so auto-hide can be layered on top of this same
tri-state model later without a data-model rework.

**A forward-looking connection, not a v1 scope expansion:** the `Holding`
type and `holdings()` mechanism added for the concentration-risk breakdown
(FR22, D31) already extracts per-position data for holdings-bearing
accounts. A future "concentration risk" recommendation (e.g. "no single
stock exceeds N% of investable assets") could reuse that same `Vec<Holding>`
rather than needing new extraction — noted here for later, not built now.

### 13.2 Architecture

A `Recommendation` is the metric-tracking analogue of a `Provider`/`Account`
pairing (§10, §11) — the same instinct of keeping the "what" (the metric
definition) separate from "how its value is obtained":

```rust
enum ValueSource {
    Snapshot,                                        // type A
    UserConfig,                                       // type B
    ManualExternal { last_updated: DateTime<Utc> },    // type C
    Checklist,                                         // type D
}

struct Recommendation {
    id: String,
    description: String,
    value_source: ValueSource,
    thresholds: Option<ThresholdBands>, // None for checklist items
    precondition: Option<String>,       // e.g. "home_purchased"
}
```

Recommendation definitions and their editable thresholds live in
`rules.yaml` (named and shaped generically per D36, not literally
`recommendations.yaml` as an earlier draft of this section said) — a
growing set of named sections, one per rule type, not the single
polymorphic `Vec<Recommendation>` sketched above. **D36/D37 implement this
iteratively, per slice, with concrete types rather than the fully generic
`Recommendation`/`ValueSource` struct shown above** — v0.5a's
`EmergencyFundThresholds` and v0.5b's `ChecklistStatuses` are each their own
narrow, concrete section of `rules.yaml`, not instances of a shared
`Recommendation` type. The generic wrapper sketched here is deferred until a
real second case actually needs to be polymorphic over `ValueSource`
variants, not built speculatively ahead of that (see D36's reasoning).
`rules.yaml`'s atomic-write / `0600` treatment (§4, §11.1) matches
`sources.yaml`'s exactly. **Neither file is actually wired through the
advisory file lock yet** (confirmed by inspection: `acquire_with_timeout`/
`FileLock`, §9.1/D13, are only referenced inside `lock.rs`'s own tests —
no call site in `main.rs` or any storage module actually acquires it) —
this section's original "covered by the same lock" plan was aspirational,
not yet true of `sources.yaml` either. A gap to close for both files
together, not something specific to `rules.yaml`.

**Display:** a dedicated screen (§14) shows every recommendation's current
status using the same colorblind-safe, never-color-alone convention as the
rest of the dashboard (icon + label, not color alone) — status bands render
as a short label ("Red — 4.2 months," "6/6 complete," "Stale — last updated
11 months ago" for type C metrics whose freshness matters as much as their
value).

**Editability (FR26):** every threshold band and every manually-entered
value is editable through the same UI, since a financial plan is reviewed
annually and any given revision's specific numbers ($70k–$105k, 10–20%,
etc.) are illustrative starting defaults, not permanent constants.

### 13.3 Rollout order

Given the range of automatability across these types, recommendation
tracking rolls out in the order each type actually gets easier to build, not
all at once:

1. **Type A (pure snapshot-derived)** first — emergency fund coverage needs
   no new input at all, since Obol already has categorized cash/money-market
   balances from v0.1 onward.
2. **Type D (checklists)** next — trivial to build (a boolean + optional
   precondition), high value, and directly reuses the "X/N complete"
   pattern already built for Plaid Item usage (§7.1).
3. **Type B (user-config threshold metrics)** — needs a small new config
   surface for income, contributions, and the spend glidepath, but no new
   architectural concept beyond what §13.2 already defines.
4. **Type C (externally-computed, manually re-entered)** last — lowest
   automation value since Obol is just storing a number you type in after
   each advisor meeting, but still worth having in one place rather than
   back in the PDF.

### 13.4 Credit card spend trend (D39)

A fifth, distinct kind of recommendation content, deliberately not
force-fit into §13.1's Type A–D taxonomy — that taxonomy classifies by
*value source* (where the number comes from); this is the first one
that's fundamentally a **charted history**, not a single current value
plus a band. Charts the total balance of `Category::Liability` accounts
(today: Chase credit card + Apple Card) across recent snapshots, as a
proxy for "monthly spend," under the explicit assumption that these
cards are paid off each billing cycle so the statement balance roughly
equals that period's spend. Red/yellow thresholds ($11,000 / $8,000,
user-given, editable via `rules.yaml` like every other threshold in
this section) mark the same three-color band used elsewhere, just with
an inverted "higher is worse" comparison direction.

**Not to be confused with Type B's "target monthly spend" glidepath**
(§13.1) — that's a different, still-unbuilt concept (a moving target/
floor/ceiling model for a spending goal), whereas this is a fixed-band
chart over an already-available liability-balance proxy.

**Explicitly narrower than D38's parked scope, not a reopening of it**:
this needs no transaction-level parsing at all — it's a time series
over the same per-run balance figures already extracted for every
other purpose in this app. The paid-off-each-cycle assumption is a
real, stated limitation: a card carrying a revolving balance would
overstate or understate actual period spend.

**History reflects recent runs, not calendar months** — the chart
plots the last 18 snapshots (`HISTORY_LIMIT`), and since obol has no
scheduled/biweekly runs yet (that's a v0.4 stretch item, §16), points
aren't evenly spaced in time. The x-axis uses each snapshot's real
timestamp rather than a simplified index specifically so this unevenness
stays visible rather than being visually implied away.

**Panel + dedicated screen, same split as D36/D37**: the Dashboard
gets an always-visible one-line summary (current period's total +
band, mirroring the emergency-fund panel exactly); the actual chart
lives on its own screen (`'c'`), since a chart needs real space to be
legible and the Dashboard is already dense.

### 13.5 High-interest debt payoff priority (D41)

A sixth kind of recommendation content, closer to Type A than Type B —
Obol already has every `Category::Liability` account's balance from
v0.1 onward (§13.1's Type A criterion); the only new input is one
number per liability account, its interest rate, which Obol has no
way to derive on its own (no aggregator this project uses exposes
APR, §7). Flags any `Category::Liability`/`Status::Ok` account whose
manually-entered rate meets or exceeds a configurable threshold
(default 7%, the commonly-cited generic point where guaranteed debt
payoff beats expected market return) — "pay down high-interest debt
before investing further" is a standard, generic financial-planning
best practice, not personalized to any specific plan (same framing as
D40's checklist additions).

**Rates are keyed by `source_id`, not `account_key`** — `source_id` is
the stable, user-chosen id from `sources.yaml` (visible on the Sources
screen), the only account identifier a person could plausibly
hand-type into `rules.yaml`; `account_key` is a salted hash, same
precedent as `ChecklistStatuses` keying by the stable `item.id` rather
than anything derived. **Rates are a plain percentage number** (`24.99`
means 24.99% APR, not `0.2499`) — matches how a person naturally
writes an APR, documented explicitly on the type to avoid unit
ambiguity.

**Three-state status, mirroring `EmergencyFundStatus`'s "never a bare
misleading state" shape**: `Flagged(Vec<FlaggedDebt>)` (sorted by rate
descending — highest priority first) / `NoHighInterestDebt` (rates are
configured, none meet the threshold) / `NoRatesConfigured` (the rates
map is empty — a real, distinct "you haven't set this up yet" state,
not the same as "checked and nothing's high").

**No `ThresholdBand` reuse** — unlike the red/yellow/green gradients
elsewhere in §13, this is fundamentally a binary flag (meets/exceeds
the threshold, or doesn't), so forcing it into a three-color band would
be a bad fit rather than a simplification, a deliberate non-reuse
stated explicitly rather than silently diverging.

**Dashboard panel only, no dedicated screen** — same reasoning as
D36/D39: this is read-only, derived data with nothing to toggle, not
an actual growing list to manage (unlike Type D's checklist, D37).

**Addendum (D42)**: rates are no longer purely hand-entered. Chase and
Apple Card statements both show the account's APR in plain text, so
`StatementImportProvider` now extracts it automatically and writes it
straight into `rules.yaml`'s `debt_payoff.interest_rates`, closing the
manual-entry gap this section originally described — see D42.

### 13.6 The monthly spending plan (D44)

A month's plan is a pure function of that month's categorized transactions
(§11.4), `plan.yaml`, and today's date. It reproduces Simplifi's arithmetic
exactly — the screenshots that prompted D44 reconcile to the cent.

- **Recurring series** — the one mechanism behind both bills and income.
  Each has a merchant key, a kind (`bill` or `income`), an expected amount
  (a positive magnitude) and a due day. Obol *suggests* a series when a
  merchant appears in at least 2 distinct months, always with the same sign,
  with an amount spread within 20% and a due-day spread within 7 days. You
  confirm or dismiss each suggestion; nothing becomes a series on its own.
  You can also add a series by hand (its name reduced to a merchant key,
  refused if that merchant already has one), edit a confirmed series'
  amount and due day, or remove it. Removing also dismisses it, so the same
  history doesn't suggest it straight back.
  - A transaction matches a series on merchant key, and only when its sign
    fits the kind: a bill matches money out, income matches money in. A
    refund from a bill's payee is therefore ordinary category activity,
    not a payment of the bill.
  - In month M a series counts at its **actual** total if a matching
    transaction posted in M, at **zero** if every one that posted is
    excluded, otherwise at its **expected** amount.
  - Status: **Paid** if matched, **Excluded** if matched only by excluded
    transactions. Unmatched, it's **Past due** in any month
    before today's, and in today's month once the due day has passed;
    otherwise **Upcoming**. A due day beyond a short month's end (the 31st
    in a 30-day month) needs no special case: it can't have passed while
    that month is still today's.
- **Income** = income-series values, plus `Income`-category transactions not
  matched to any series.
- **Bills** = bill-series values. A transaction matched to a series never
  also counts as category spending.
- **Spent**, per category = the negated sum of that category's transactions,
  excluding transfers, series matches and `Income`. Refunds therefore reduce
  it.
- **Planned** = the sum, over categories with a monthly target, of
  max(target, spent) — an unspent target is still committed money.
- **Other** = the sum of spent over categories without a target, including
  `Uncategorized`, so unreviewed spending never silently disappears.
- **Left this month** = Income − Bills − Planned − Other.
- **Per day** = Left ÷ the days remaining after today; current month only,
  omitted on its last day.
- **Excluded transactions** — transactions you leave out by hand, one at a
  time or several selected together,
  stored in `plan.yaml` by source and provider id, for a one-off that no
  category describes (moving savings to a brokerage, say). An excluded
  transaction counts nowhere: not as income, spending, a series payment, or
  toward a suggestion. The Transactions screen still lists it, dimmed, so it
  can be counted again; its totals and bars leave it out too.

Deliberately not in v0.6: savings goals, subcategories, carrying an
overspend into the next month, and per-transaction category overrides (an
edit always writes a merchant rule).

## 14. Dashboard UI

Four screens: the **net worth dashboard** (default view), a **Sources**
screen for managing connections (§10.1), a **Recommendations** screen
for financial health tracking (§13), and a **credit card spend trend
chart** screen (§13.4, D39).

**Interface note (D43):** this section describes the screens, not the
toolkit. It was written against `ratatui` and still reads that way; the
same four screens are being rebuilt in the Tauri desktop app (§15, §16
v0.3), which is why the layout details below are stated as information
and status rather than as terminal geometry. Where a detail *is*
terminal-specific it's marked. The GUI reproduces the same information
and actions in native idioms — it does not mimic bordered panels or
single-key bindings.

**Dashboard:**
- One panel per source, each independently rendered — a failed source shows a
  clear "unavailable" state with the error message, not a blank space or a
  crashed page.
- Top-level net worth figure, prominent — replaced with an explicit "Net
  worth unavailable" state (§9.1) if every source failed this run, never a
  numeric `$0`.
- Assets and liabilities visually grouped separately.
- **Colorblind-friendly palette:** use the Okabe–Ito palette (blue #0072B2,
  orange #E69F00, sky blue #56B4E9, bluish green #009E73, vermillion #D55E00,
  purple #CC79A7) instead of default red/green. Critically: **never encode
  success/failure by color alone** — pair every status color with an icon or
  text label ("Failed", "Updated 2m ago") so it reads correctly regardless of
  color vision.
- Stretch — trends: requires ≥2 historical snapshots; simple line chart of net
  worth and per-category balances over time once that data exists.
- **No in-TUI refresh in v0.1** — getting new data means quitting and
  rerunning `obol` (§6.2), which fetches, saves, and renders in one shot.
  An in-TUI refresh keybinding is deferred to v0.4 (§16). **Terminal-only;
  reversed for the desktop app (D43, superseding D19):** the GUI loads the
  most recent snapshot from disk on launch and fetches only when Refresh is
  pressed. Fetch-on-entry is also the code path in issue #30's indefinite
  hang, which a window would surface as a blank, frozen app rather than a
  slow terminal redraw.

**Sources screen:**
- List of configured sources with provider, category, type, and connection
  health (e.g. "Plaid: connected", "Manual: last updated 3 runs ago").
- **Plaid Item usage indicator** (§7.1): "Plaid Items: X/10 used," always
  visible on this screen, not just when adding a source — warns at 8/10,
  blocks new Plaid connections at 10/10.
- Add / Edit / Remove actions per §10.1, including the Plaid Hosted Link
  flow and the confirmed-cleanup remove flow.

**Recommendations screen (§13):**
- Every configured recommendation, one row per item, status shown with the
  same colorblind-safe icon + label convention as the main dashboard — never
  color alone.
- Threshold metrics (types A–C, §13.1) show their current value and band
  ("Red — 4.2 months of expenses"); checklist items (type D) show
  completion count ("4/6 estate documents complete").
- Type C metrics additionally show staleness ("last updated 11 months ago")
  since, unlike A/B/D, their value can't be freshened by simply running a
  snapshot.
- Add / Edit / Remove / adjust-thresholds actions, mirroring the Sources
  screen's UI pattern (§10.1) — generated forms per recommendation type
  rather than hand-edited YAML, consistent with FR26's editability
  requirement. **As actually built for v0.5b (D37), this is currently
  narrower**: a fixed, hardcoded 7-item checklist, `Space` cycles a
  selected item's tri-state status directly (no add/edit/remove flow,
  no generated forms) — the general add/edit/remove/adjust-thresholds
  UI described above applies once Types B/C add real user-managed
  entries, not yet.

**Credit card spend trend screen (§13.4, D39):**
- A line chart of `Category::Liability` account totals across recent
  snapshots (`HISTORY_LIMIT` = 18), with flat reference lines at the
  configured yellow/red thresholds.
- A status line above the chart states the most recent period's total
  and band in text, same colorblind-safe convention as the rest of the
  app.
- Read-only — thresholds are edited by hand in `rules.yaml`, same as
  every other threshold in §13 today (no in-TUI threshold-editing UI
  exists yet for any recommendation type).

**Transactions screen (§11.4, D44, desktop app only):**
- A month selector shared with the Spending plan screen; it opens on the
  current month.
- The month's total spent, then a category breakdown as sorted horizontal
  bars (amount and percentage — never colour alone), then the transaction
  list, newest first: merchant, account, category, amount, date.
- Every transaction's category is editable in place. An edit writes a
  merchant rule, so every past and future transaction from that merchant
  follows it.
- An **Uncategorized** filter, with a count, is the review queue.

**Spending plan screen (§13.6, D44, desktop app only):**
- Income, Bills, Planned and Other for the month, then **Left this month**
  and, for the current month, per day — as figures with a bar, not a donut,
  and labelled "Overspent" in text when negative.
- Bills and income series with their status (Paid, Upcoming, Past due),
  each with an inline editor for its amount and due day and a Remove
  button, plus a form to add one by hand.
- Each category target as "spent $X of $Y", with an inline editor; an
  overspend says so in text, not only in colour.
- Suggested series to confirm or dismiss.

## 15. Tech stack (Rust — security-first, decision D6)

| Layer | Choice | Why |
|---|---|---|
| Core (shared) | Plain Rust + `serde`/`serde_json` | No UI dependency in the core library — both interfaces call the same functions; `serde` handles schema + versioned migrations |
| Async runtime | `tokio` | Already your working environment from recent projects |
| Plaid integration | Hand-rolled `reqwest` + `serde` client against Plaid's documented REST endpoints — Balance and Link only (D22, §17); Investments/Liabilities were built, Sandbox-tested, and deliberately dropped once Balance was confirmed sufficient | No official Rust SDK exists (community crates like `rplaid` and OpenAPI-generated clients exist but are unaudited third-party surfaces); a narrow, self-written client covering only the endpoints actually needed keeps the audited surface small — consistent with §4's minimal-dependency principle |
| Browser automation | `fantoccini` (WebDriver protocol, via chromedriver/geckodriver) | No Rust Playwright bindings exist. **Needs a spike**: WebDriver automation has historically struggled more than Playwright's CDP approach against heavy anti-bot/JS bank login flows — validate against a real target before committing (§7) |
| TLS | `rustls` (via `reqwest`'s `rustls-tls` feature) | Memory-safe TLS stack, avoids linking OpenSSL and its associated CVE history |
| Secrets | `secrecy` + `zeroize` | `secrecy` prevents accidental exposure via `Debug`/logging; `zeroize` gives deterministic, compiler-enforced wiping on drop (§4) |
| Keychain | `security-framework` crate | Rust bindings to macOS Security.framework; same `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` ACL as before. Storing (not reading/deleting) an item with this ACL is currently broken and parked, not resolved — see D24 |
| Retry logic | `tokio-retry` (`RetryIf` + `ExponentialBackoff`) | Same policy as §9 (3 attempts, exponential backoff, jitter); `RetryIf`'s condition closure is what lets auth failures fail fast instead of retrying (D10, §17) — simpler than hand-rolling the same branch |
| **CLI (retained)** | `clap` | Scriptable commands (`obol snapshot`, `obol sources`, `obol link`) — this is what FR20's headless, scheduled runs actually need, and it stays indefinitely |
| **TUI (phase 1, retiring)** | `ratatui` | The interactive terminal dashboard/sources screens — mature, well-regarded Rust TUI framework, and the right first interface for validating the whole pipeline cheaply. **Retires once the desktop app reaches parity (D43)**; the four screens are deleted in a commit of their own, so a working interface exists at every point in between |
| **GUI (phase 2)** | `tauri` 2, with a Svelte 5 + TypeScript + Vite frontend in a WKWebView | **Revised — see D43.** Replaces D7's local HTTP endpoint: a bundled `.app` has no listening port, so D7's whole mitigation list (session token, `Host`-header validation against DNS rebinding) and the §4 threat-model entry behind it disappear rather than needing to be designed. The backend stays Rust calling `obol-core` directly through Tauri commands, so there's no HTTP serialization layer for the `Provider`/`Snapshot` contract to drift across. WKWebView means no bundled Chromium. Chosen over `egui`/`iced` — which would have kept the repo 100% Rust — because a signed `.app` bundle is what carries the entitlement D24/issue #28 needs. **Accepted cost:** an npm dependency tree in a repo that had no JavaScript, mitigated per D43 (no component library, no CSS framework, nothing from a CDN, `package-lock.json` committed, `npm audit` in `make audit`) |
| Charts | `plotters` | Retained, but rendered to an **SVG string in the Tauri backend** and handed to the frontend as data (D43) rather than drawn through `ratatui` widgets, now that the TUI is retiring. Keeps chart code in Rust where it's unit-testable and the Okabe–Ito palette defined in exactly one place, and adds no JavaScript charting dependency; the cost is no hover/tooltip interaction. Colorblind-safe palette applied manually since it's a lower-level library than Plotly |
| Packaging | `cargo build --release` (native binary) | No interpreter or bundler runtime to ship. **Gatekeeper/notarization is not needed for v0.1/v0.2**: a binary you build locally and run from Terminal never gets the `com.apple.quarantine` attribute that triggers Gatekeeper — that only applies to files downloaded via a browser, Mail, or AirDrop. This only becomes a real question if the tool is ever distributed as a `.app` for someone else, or downloaded rather than built. **Separately, storing a Keychain item with the required `ThisDeviceOnly` ACL currently doesn't work at all, signed or not** (decision D24, §17) — parked, not resolved; the release binary can't actually persist a Plaid access token until this is fixed |
| Dependency management | `Cargo.lock` (committed) | Rust's default toolchain is already lockfile-first, directly reinforcing the supply-chain principle in §4 |
| Logging | `tracing` + `tracing-subscriber` | Backs the audit log requirement (§4) — structured, filterable, and the natural place to enforce "never log a credential or full account number" as a consistent policy rather than an ad-hoc discipline |
| Error handling | `thiserror` in the core library (typed `ProviderError`, `SnapshotError`, etc. — see the `Provider` trait in §10); `anyhow` in the CLI/TUI binary for top-level error reporting | Conventional Rust split: typed, matchable errors in the library; ergonomic error context at the application boundary |
| Concurrency / file locking | `fd-lock` — OS-level advisory lock (`flock`) on a `.lock` file in the storage directory | Serializes concurrent invocations (D13, §9.1) so a scheduled `launchd` run and an interactive session don't race on `sources.yaml`, snapshot writes, or the Plaid Item counter — `std::sync::Mutex` doesn't apply across separate processes. Chosen over the originally-named `fs2`/`fslock` after checking during task 12 that both are unmaintained (2018/2021); `fd-lock` is actively maintained |

Given your recent hands-on work with Tokio and async Rust, this stack likely
requires less ramp-up than the Python plan would have, on top of closing the
memory-scrubbing gap (§4). The genuine new ground is the Plaid REST client
and the `fantoccini`-based browser automation — both scoped narrowly and
flagged for early spikes rather than assumed to just work.

## 16. Phased plan

Within every phase below, core-library work follows the test-first
discipline in §5 — write the failing test, then the implementation.
Live-integration work (real Plaid Sandbox calls, the `fantoccini` spike)
is verified separately, not forced into that same red-green loop (§5).

- **v0.1 (core + CLI/TUI):** core library — Plaid Sandbox connector
  (hand-rolled `reqwest`/`serde` client), `manual_entry` provider, snapshot
  engine with retry/PII scrubbing, versioned JSON storage — plus a terminal
  interface (`clap` commands + `ratatui` screens) covering: run a snapshot,
  view net worth and per-account detail, and the Sources screen for
  add/edit/remove (§10.1), including the Plaid Hosted Link connect flow
  (opens your system browser), confirmed Item-removal cleanup on delete,
  and the persistent Item usage indicator (§7.1). Packaged as a standalone
  `cargo build --release` binary so it's runnable without any language
  runtime even at this stage.
  **Also in this phase:** a short, isolated spike validating `fantoccini`
  against one real (non-critical) bank-style login flow, before committing
  to WebDriver automation as the browser-automation approach for v0.2 — if
  it can't reliably clear modern anti-bot/JS flows, this is the point to
  reconsider (§15).
- **v0.2 (production data + browser fallback):** real Plaid Production
  linking (still through the TUI's Hosted Link flow) for
  Chase/Vanguard/Fidelity/E-Trade; `fantoccini`-based fallback connector for
  any source Plaid can't reach well; retry/backoff hardening; full security
  hardening from §4 (file permissions, storage path, dependency pinning)
  verified end-to-end.
- **v0.3 (Tauri desktop app):** a native macOS `.app` wrapping the same core
  library and `sources.yaml`, becoming the primary day-to-day interface.
  **Revised from the local-HTTP-endpoint plan — see D43**, which supersedes
  D7; the security design that plan needed (auth token, Host-header
  validation, asset vendoring) is not deferred but moot, since there is no
  listening port. The `clap` CLI is not retired — it remains the interface
  for scheduled/headless runs (§6.1) and shares 100% of the core. The
  `ratatui` screens *are* retired, but only once the desktop app reaches
  parity, in a commit of their own.
  **Sliced rather than ported in one drop,** so none of it blocks on the
  SimpleFIN migration (issue #37) that is changing the provider layer
  underneath it:
  - **v0.3a** — net worth, per-account balances grouped asset/liability, and
    the holdings bars (FR6, FR8, FR22): everything whose only input is a
    `Snapshot`, developed against a fixture snapshot via an
    `OBOL_STORAGE_DIR` override. Deliberately excludes every
    `rules.yaml`-derived panel, so it has no overlap with in-flight work.
    Includes the explicit Refresh action (D43, superseding D19), since
    calling async core from a Tauri command without freezing the webview is
    the one real architectural unknown and is worth retiring first.
  - **v0.3b** — the `rules.yaml` panels: emergency fund coverage, checklist,
    debt payoff priority, and the credit card spend trend chart (the first
    user of `plotters`-to-SVG).
  - **v0.3c** — the Sources screen (§10.1), including the generated
    add/edit forms and the provider link flows.
  - **v0.3d** — deletion of the `ratatui` screens and implementation of the
    headless `obol snapshot` path (FR20), which is still a stub.
- **v0.4 (stretch):** asset-type pie chart, spending/savings trend lines,
  student loan + mortgage connectors once servicers are chosen, scheduled
  biweekly runs (`launchd` job calling the CLI, no GUI required), an
  in-TUI manual refresh command (re-fetch without quitting and rerunning
  `obol`, §14) — **dropped per D43**, since the TUI retires and the desktop
  app has Refresh from v0.3a — and a configurable storage location (§4, D17).
- **v0.5 (recommendation tracking, §13):** rolled out in the order given in
  §13.3, each step a self-contained, shippable increment rather than one
  large feature drop:
  - **v0.5a** — Type A (snapshot-derived) metrics: emergency fund coverage,
    using cash/money-market balances already available since v0.1.
  - **v0.5b** — Type D (checklists): estate documents, insurance in place,
    and the other one-time action items, reusing the "X/N complete" pattern
    from the Item usage counter (§7.1).
  - **v0.5c** — Type B (user-config threshold metrics): savings rate and
    the spending glidepath, adding the small config surface for income and
    contributions that these require.
  - **v0.5d** — Type C (externally-computed, manually re-entered): retirement
    plan probability of success and similar advisor-computed figures, plus
    the staleness indicator for values that aren't refreshed by a snapshot
    run.

- **v0.6 (transactions and the spending plan, D44):** categorized
  transactions (§11.4) and a monthly spending plan (§13.6) in the desktop
  app. Built first against fixture transactions, in parallel with the
  SimpleFIN migration (#37); real data arrives with SimpleFIN's transaction
  feed (#38), and a Simplifi export seeds the merchant rules (categories
  only; SimpleFIN is the only source of transactions).

## 17. Decisions log

Previously open questions, now resolved:

- **D1 — Credit/Debit terminology:** confirmed as Asset/Liability (§11,
  FR4).
- **D2 — Plaid access token persistence:** resolved to Keychain storage
  (§8, §10). Driving factor: the Trial plan's 10-Item cap is a lifetime
  budget, not concurrent — re-running Plaid Link every execution would
  exhaust it within a handful of runs, making the free tier impractical.
  Storing only the Plaid access token (never a bank password) in Keychain,
  scoped and revocable, was the only option compatible with actually using
  the free tier long-term.
- **D3 — Apple Card handling:** kept in v1 as a manual-entry form field each
  run, using the `manual_entry` provider (§10) — same snapshot schema and
  dashboard panel treatment as every automated source, just no credential
  prompt or retry logic involved. **Correction:** the original premise that
  Apple Card has no web portal was wrong — it has one at card.apple.com.
  Manual entry stands for v1 regardless (no reason to add browser-automation
  complexity for one account that already works via a simple form), but
  this makes Apple Card a legitimate future target for the fantoccini spike
  (§16) if browser automation for it is ever revisited — unlike student
  loans/mortgage, which have no chosen servicer yet to even target.
- **D4 — Provider swappability:** the connector layer is split into
  `Source` (config) and `Provider` (implementation) so that moving off
  Plaid — for one institution or entirely — requires a new `Provider` class
  and a config change, never a change to the snapshot engine, storage, PII
  scrubbing, or dashboard (§10).
- **D5 — Interface sequencing:** build CLI/TUI first, second interface
  second (§6.1, §16), both sitting on one core library. Rationale: the
  CLI/TUI validates the whole pipeline cheaply before investing in a second
  interface, and because you're not coming from a Python/Rust-web
  background by default, an interface reachable in a normal browser is the
  intended way you'll use this day-to-day (superseded in shape, not intent,
  by D7 — a local HTTP endpoint rather than a native GUI binary). The
  CLI/TUI isn't a throwaway prototype, though — it stays on as the headless
  interface for scheduled runs (`launchd`), since a biweekly snapshot job
  shouldn't need a browser open. **Narrowed by D43:** what stays on is the
  `clap` CLI, which is all a `launchd` job ever needed; the `ratatui`
  screens retire. The sequencing claim itself held up — the TUI did validate
  the whole pipeline cheaply before a second interface was built.
- **D6 — Language: Rust over Python.** Driven by the "security over
  convenience" principle (FR16, §4): `secrecy`/`zeroize` close the
  memory-scrubbing gap Python can't close, `rustls` avoids OpenSSL's CVE
  history, and native compilation removes the PyInstaller-bundling attack
  surface. Trade-off acknowledged: no official Rust SDK for Plaid (hand-rolled
  client instead) and no Rust bindings for Playwright (`fantoccini`/WebDriver
  instead, needing an early spike). Landing this in Rust also plays to your
  existing Tokio/async experience rather than starting cold.
- **D7 — GUI phase becomes a local HTTP(S) endpoint,** not a native `egui`
  binary — reachable via browser at `127.0.0.1:<port>` instead of a
  double-clickable app window. **Superseded by D43** — the GUI is a native
  desktop app after all, built with Tauri rather than `egui`, so none of
  the HTTP-layer mitigations below were ever designed or built. Kept for
  the reasoning that led here, and because part of D43's argument is that
  this trade-off never had to be taken at all. This trades away the
  zero-network-surface
  property a native GUI would have had, in exchange for simpler packaging.
  The mitigations that trade-off requires (session token, strict `Host`
  header validation to block DNS rebinding, no CDN-loaded assets) are
  real and necessary, but **deliberately not designed yet** — that work
  starts when v0.3 actually begins, once the CLI/TUI (v0.1) is built and
  the core library is stable, rather than being speculatively designed now.
  Rate-limiting/lockout protection against repeated unauthorized-access
  attempts (a general best practice for anything with a login/session
  surface) belongs in that same v0.3 design pass — v0.1's CLI/TUI has no
  login surface at all, so it doesn't apply yet.
- **D8 — Plaid Item usage is tracked locally and surfaced in both
  interfaces** (FR21, §7.1). Plaid has no API to query remaining Item
  quota, so a lifetime counter is maintained by the app itself —
  incremented on every successful new Item creation, never decremented on
  removal, since `/item/remove` doesn't free the Trial cap (§7). Both the
  TUI and the eventual desktop app show "Plaid Items: X/10 used"
  prominently, with a warning at 8/10 and a hard block on new Plaid
  connections at 10/10. Separately: Production API rate limits (5/min,
  30/hour per Item on `/accounts/balance/get`) were checked and are not a
  practical constraint for biweekly single-user runs — the only scenario
  worth a soft warning is many manual re-runs against the same Item within
  a short debugging session.
- **D9 — Test-driven development for core library logic** (§5): tests are
  written before implementation for everything deterministic and
  network-free — the `Provider` trait contract (via fakes), retry/backoff,
  PII scrubbing, schema serialization/migration, net worth calculation, the
  Item usage counter, and Sources config CRUD. Real third-party integration
  (Plaid Sandbox calls, the `fantoccini` browser-automation spike) is
  verified as a separate, lighter-weight integration tier rather than
  forced into the same test-first loop, since live external systems aren't
  a good fit for red-green TDD.
- **D10 — Retry logic uses the `tokio-retry` crate**, specifically `RetryIf`
  (§9, §15), instead of hand-rolling `tokio::time::sleep` + jitter or
  pulling in `backoff`. `RetryIf`'s condition closure is what gives fail-fast
  auth-failure behavior for free — the alternative was writing that branch
  by hand — while still satisfying the minimal-dependency principle (§4):
  it's a small, single-purpose crate, not a general-purpose framework.
- **D11 — `Asset` and `Liability` share a common `Account` trait** (§11),
  the same interface-based pattern already used for `Provider` (§10) rather
  than a single struct with a `category` enum field branched on throughout
  net worth calc and dashboard rendering. `net_worth_contribution()` on the
  trait centralizes the one piece of sign logic (positive for assets,
  negative for liabilities) that would otherwise be duplicated wherever
  category is checked. Purely a domain-layer abstraction — the on-disk JSON
  schema (§11.2) is unchanged, since storage serializes/deserializes the
  flat DTO shape, not the trait object.
- **D12 — Interactive prompting (webdriver credentials, manual-entry
  balance) is threaded through core via a `CredentialSource` trait**
  (§6.2, §8), rather than giving core a UI-crate dependency or having
  each front end duplicate the per-source orchestration logic. Plaid
  sources bypass this entirely, resolving their access token from
  Keychain internally (D2). This is the mechanism that keeps
  `core::snapshot::run()` — provider instantiation, concurrent per-source
  fetch, retry, PII scrubbing, snapshot assembly — identical between the
  CLI/TUI and the future desktop app, per §6.1's "same core, two
  interfaces."
- **D13 — Failure modes beyond per-source retry** (§9.1): total-outage net
  worth display (explicit "unavailable" state, never `$0`), best-effort
  (non-blocking) snapshot persistence, Plaid Keychain failures treated as
  a relink prompt rather than a generic error, a malformed `sources.yaml`
  surfaced as a clear parse error distinct from a single bad source entry
  (which stays per-source, per §9's isolation principle), WebDriver
  infrastructure errors kept distinct from login failures and not
  retried, and concurrent runs serialized via an OS-level advisory file
  lock (`fs2`/`fslock`, §15) rather than left to race on shared state.
- **D14 — Forward compatibility for the snapshot schema** (§11.3):
  alongside the existing backward-compatibility migration chain, the
  loader also tolerates snapshots written by a *newer* binary — unknown
  fields and account types are ignored rather than rejected, so a
  downgrade or a snapshot from a newer version doesn't hard-fail. Same
  "old snapshots must still render" spirit as FR14, extended in the other
  direction.
- **D15 — The account-key salt lives in `sources.yaml`, per source**
  (§11.1): generated once at add-time, not regenerated per run (would
  break run-over-run tracking) and not a single install-wide value (would
  let leaked snapshots from different installs be correlated). Rides on
  the same `0600` protection the file already has — a pragmatic choice for
  now, not necessarily permanent.
- **D16 — Balances stay `f64`** (§11, §12, §15): `rust_decimal`/cents-based
  integers were considered and rejected for v1 — this is a dashboard for a
  glance-at-it figure, not an accounting tool, so sub-cent float drift is
  an accepted tradeoff.
- **D17 — Storage path is fixed, not configurable, in v1** (§4): an
  override mechanism reopens the cloud-sync-folder validation question §4
  exists to close, so it's deferred rather than designed now. Named as a
  v0.4 stretch item (§16) rather than left as an unscoped "someday."
- **D18 — Plaid Link polling is a non-blocking background task, not a
  blocking loop** (§10.1): the 6-hour result-retrieval window is Plaid's
  own guarantee, not an expected completion time — the Hosted Link/QR-code
  flow means a user could genuinely take a while, so the TUI can't freeze
  while waiting. The pending session is cancelable from the Sources
  screen.
- **D19 — No in-TUI manual refresh in v0.1** (§14): getting new data means
  quitting and rerunning `obol`, which is an acceptable workflow for a
  single-user, on-demand v0.1 tool and avoids overlapping a fresh fetch
  with a screen that's mid-render. Named as a v0.4 stretch item (§16)
  rather than left unscoped. **Superseded by D43** (§14): the desktop app
  loads the most recent snapshot on launch and re-fetches only on an
  explicit Refresh, which is both safer than the TUI's fetch-on-entry
  behaviour and unavoidable in a window that would otherwise sit blank
  until every provider returned. This restriction stood for exactly as
  long as the TUI was the only interface.
- **D20 — This app's own Plaid `client_id`/`secret` live in Keychain**
  (§4), the same treatment as the per-Item access token (§8) — not an
  env var or config file for the shipped app. Driven by Plaid's own
  published security guidance ("store API keys in environment variables
  or a secrets manager," "don't hardcode secrets") and consistency with
  the access-token precedent already established. Env vars remain fine
  for local dev/testing only (this crate's `#[ignore]`d Sandbox
  integration tests read `PLAID_SANDBOX_CLIENT_ID`/`PLAID_SANDBOX_SECRET`
  this way) — never how the running app holds this credential.
- **D21 — Periodic dependency vulnerability scanning via `cargo audit`**
  (§4, `make audit`): `Cargo.lock` pinning protects against a compromised
  *update* landing silently, but doesn't catch a known CVE in a
  dependency that was already pinned before the CVE was disclosed. This
  is a deliberate, separate practice from pinning, not redundant with it.
- **D23 — A `Source` is one Plaid account, not one Item/login** (§10,
  §10.1): surfaced while implementing `PlaidProvider` (task 18) — §10's
  original "Chase checking + credit card" example implied one source
  could span both, but `SourceConfig`'s `category`/`type` fields are
  singular, and real Sandbox testing confirmed one Chase Item can return
  several accounts (checking, savings, a cash management account) in a
  single Link session. Resolved: one source per account, disambiguated
  via a `plaid_account_id` field in `provider_config` (matching by
  account type/subtype alone breaks if two accounts share a subtype).
  `PlaidProvider::fetch()` calls Balance once per Item and filters the
  response down to the one account matching this source's ID. One Link
  session can therefore produce multiple `sources.yaml` entries — the
  Sources screen's add flow (tasks 19/24/25) needs to let you pick which
  returned accounts to actually track, not assume one Link = one source.
  The Item counter (§7.1) still increments once per Item regardless of
  how many accounts/sources come from it — it tracks logins, not
  accounts.
- **D22 — Plaid integration uses the Balance product only** (§7, §15):
  built and Sandbox-tested Investments Holdings and Liabilities clients
  first (per the original plan), then tested whether the plain Balance
  endpoint alone returns usable current-balance data for investment- and
  liability-type Sandbox accounts too, without those products enabled.
  It does. Since this project only ever needs current balance — never
  security-level holdings detail or liability specifics like APR/due
  dates — Investments and Liabilities were dropped entirely: one Plaid
  product instead of three, no recurring per-account billing (Balance is
  pure per-call), and no uncertain raw-JSON response types left
  unresolved in the client. Confirmed separately that Plaid's free Trial
  plan (§7) does apply as originally assumed — this simplification isn't
  a response to a billing surprise, just a straightforward reduction in
  product surface and future cost exposure.
- **D24 — Storing a Plaid access token in Keychain is currently broken,
  and parked rather than fixed** (§4, §8, §15): discovered while
  finishing task 19 — an unsigned `cargo build`/`cargo test` binary hits
  `errSecMissingEntitlement` (-34018) the moment it calls `SecItemAdd`
  with the `SecAccessControl` needed for
  `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` (§4, §8's accessibility
  requirement). Reading/deleting an existing item are unaffected — only
  storing a new/updated one sets an ACL. The first fix attempted —
  ad-hoc self-signing (`codesign --sign - --entitlements
  entitlements.plist`, repo root) with a `keychain-access-groups`
  entitlement — made things worse: the process was killed outright by
  the kernel (AMFI) before any code ran, strongly suggesting `-`
  (ad-hoc) signing isn't authorized to grant that entitlement at all and
  a real signing identity is needed instead. **Explicitly parked, not
  resolved** — `entitlements.plist` and `make test-keychain` are left in
  the repo as a documented starting point, not a working recipe. Options
  on the table for whoever revisits this: (1) a free local Apple
  Development signing identity via Xcode ("Personal Team," no paid
  membership required), or (2) bypassing `SecAccessControl` entirely via
  a small amount of raw FFI to set `kSecAttrAccessible` as a plain
  attribute instead of an ACL object (untested theory — `security-framework`'s
  high-level API doesn't expose this). Relaxing the accessibility level
  instead (dropping `ThisDeviceOnly`) was ruled out: that would make the
  token eligible for iCloud Keychain sync, which §4/§8 explicitly
  require avoiding. Until this is resolved, `PlaidProvider`/the Link
  flow (`plaid_link.rs`) can't actually persist a usable access token
  end-to-end on this machine — the orchestration logic itself
  (exchange → store-per-account → increment-once → write sources) is
  implemented and unit-tested apart from the real Keychain write, which
  remains an `#[ignore]`d, currently-failing test.

  **Dev/testing bridges added while D24 stays open:** `engine.rs`'s
  `resolve_credentials` checks two escape hatches, in order, before
  falling back to Keychain — both mirror the precedent already
  established for this app's own Plaid `client_id`/`secret` (D20), fine
  for verifying real behavior, never how the shipped app holds this
  credential at rest:
  1. `provider_config.dev_access_token` in `sources.yaml` itself — a
     plaintext token that *persists across runs*, so multiple real
     institutions (each its own Item, its own token, D23) can be
     configured once instead of re-supplied every run. The most
     convenient option and the least secure one: a real, live credential
     sitting at rest, unencrypted, for as long as it's there.
  2. `PLAID_DEV_ACCESS_TOKEN` — one token for every Plaid source in the
     run alike, session-scoped only (nothing written to disk). Kept for
     quick one-off testing against a single Item.

  Both print a warning to stderr whenever used. This unblocks seeing
  real account data — including multiple real institutions at once —
  flow through the pipeline without waiting on D24, but doesn't replace
  it: the real "link once, every future run just works" experience
  (task 25) still needs a working persistent, secure store, and
  whenever D24 is fixed, any `dev_access_token` left in `sources.yaml`
  should be migrated into real Keychain storage and stripped back out —
  this was never meant to be permanent.
- **D25 — Vanguard isn't reachable via Plaid at all; Fidelity needs
  Compliance Center approval it doesn't have yet** (§7): confirmed via
  real Production testing once task 25's "Connect via Plaid" flow
  actually existed to test with. §7's original table assumed Plaid
  could reach both, flagging Vanguard's 529 sub-account handling and
  Fidelity's Compliance Center requirement as things to "verify during
  the spike" — the verification happened, and the results were worse
  than assumed for Vanguard specifically: not a nuance to work around,
  a flat lack of support. Resolved: Vanguard moves to browser
  automation (reactivating the fantoccini spike, §16 task 21, which now
  has a concrete real target rather than being parked for lack of one);
  Fidelity stays on Plaid pending Compliance Center approval requested
  through Plaid's dashboard, with browser automation as the fallback if
  that approval doesn't come through or doesn't unlock the account
  data. Morgan Stanley/E-Trade's Plaid support remains unconfirmed
  against real Production data — given two of three untested
  institutions failed differently, it shouldn't be assumed to work
  without testing either.
- **D26 — `create_link_token`'s `products` must include `"liabilities"`
  for credit card accounts to be included in the Item at all** (§7,
  §15): discovered while linking a real Chase credit card (task 25) —
  `products: ["auth"]` alone let the card show as *selectable* in
  Plaid's Hosted Link UI, but the resulting Item silently excluded it;
  two separate real Link sessions both produced an Item scoped to
  checking only (confirmed by both resolving to the same `account_id`
  via `/accounts/balance/get`), burning two Items to learn this rather
  than one. Matches Plaid's own Link customization docs: "account types
  and subtypes that are not compatible with the products used to
  initialize Link will be automatically omitted." This is a distinct
  concern from D22's decision never to *call* the dedicated Liabilities
  detail endpoint (Balance alone still reads a liability account's
  balance fine, once it's actually in the Item) — Liabilities as a
  *Link-time eligibility product* is still needed, separately from
  whether its own endpoint is ever used. Liabilities is normally a
  per-Item billed product but waived under the Trial plan (D22, §7), so
  requesting it at Link time doesn't reopen the cost question D22
  settled.
- **D27 — WebDriver automation hands off login to the human, then takes
  over the authenticated session** (§7, §8, §15, §16): decided while
  running the fantoccini spike (task 21) against Vanguard's real login
  page. Scripting the login itself hit real, expected friction —
  Vanguard's Angular-based form didn't register a WebDriver-simulated
  click on its submit button (traced to a duplicate DOM `id` shared
  between an outer `<c11n-button>` custom element and the real inner
  `<button>` — `getElementById` silently grabbed the wrong one) — but
  more fundamentally, a modern bank login form (plus whatever MFA/
  CAPTCHA it shows) is exactly the class of anti-automation-hardened
  surface this project has no need to fight at all, since a human is
  always present whenever this tool runs. The spike now opens a real
  browser window, prints instructions, and blocks (Enter key in the
  CLI) while the human logs in manually — including MFA — then
  continues automating the *same authenticated session* afterward (only
  reading a balance, not touching the login form). No bank credentials
  ever pass through this program at all in this design, not even
  transiently — they're typed directly into the real browser window.
  **Generalizes to the Tauri desktop app (§6.1, v0.3, D43)
  unchanged in mechanism** — the WebDriver-launched browser window is
  always a separate, real OS-level window regardless of which interface
  triggered it; only the "tell the app you're done logging in" signal
  changes shape (a terminal Enter key now, a button in the app window
  later), the same interface-agnostic split already established by the
  `CredentialSource` trait (D12) and Plaid Link's own polling-until-
  complete pattern (D18).
- **D28 — Vanguard/Morgan Stanley/Fidelity (and optionally Chase) gain a
  "statement dropbox" path as a parked/parallel alternative to WebDriver
  automation, not a replacement for it** (§6.3, §7): decided after D27's
  WebDriver spike proved viable in principle but before extending it to
  every remaining institution. A user-maintained directory of
  manually-downloaded (or Mail-rule-saved — that plumbing is out of scope
  here) PDF statements is scanned by a new `statement_import` `Provider`
  on every run, extracting only the current balance (and as-of date) via
  plain-text PDF extraction (`pdf-extract`, no OCR — these are digitally
  generated statements, not scans) and per-institution parsing logic
  behind a small `StatementParser` trait. Chase is built first as the
  reference implementation (simpler retail-statement layout);
  Vanguard/Morgan Stanley/Fidelity follow as repeatable, independent
  follow-on work — each is one new `StatementParser` impl plus one new
  match arm, no changes to the `Provider` trait, the snapshot engine, or
  storage. Explicitly does **not** touch §3's "not a transaction-level
  budgeting tool" non-goal — this provider extracts a single balance
  figure per statement, never per-transaction detail, and no
  categorization/trend abstraction is introduced anywhere in this
  design. The existing `webdriver` provider (D27) is retained as a
  parallel option per institution, not deprecated — `sources.yaml`'s
  `provider:` field lets each source independently choose `plaid`,
  `webdriver`, or `statement_import` as fits that institution best.
  **Addendum**: `VanguardStatementParser` and `FidelityStatementParser`
  were built as the planned follow-on work, checked against real
  statement structure (field labels and section headers only — no real
  balances, account numbers, names, or addresses were ever copied into
  code, comments, or test fixtures; only synthetic placeholder values
  appear anywhere in the parser or its tests). This also surfaced that
  `ExpectedAccount`'s disambiguator field needed a more general name and
  meaning than Chase's `last4: Option<String>` — renamed to
  `account_hint: Option<String>`, since Fidelity NetBenefits statements
  carry no account number at all, only a plan/employer name (matched as
  a case-insensitive substring). **Correction (see D32)**: this
  addendum originally claimed Morgan Stanley's §7 row turned out to be
  covered by a Fidelity NetBenefits statement, so no separate parser
  would be needed — this was wrong. Morgan Stanley (via E*TRADE, which
  it acquired in 2020) is a real, separate brokerage account with its
  own individual stock/RSU holdings, distinct from Fidelity NetBenefits
  entirely. `MorganStanleyStatementParser` was built for it in D32.
  **Addendum 2**: tasks 28–36 built the provider itself but left
  no way to actually create a `statement_import` source — the Sources
  screen's generic add/edit form (§10.1) only accepted `manual_entry`/
  `webdriver`, so a user could only configure statement import by
  hand-editing `sources.yaml`, contradicting FR5. Closed by task 37:
  `statement_import` added to the form's provider list, with a required
  `watch_dir` field and optional `account_hint` field prompted the same
  way `webdriver`'s `login_url` already was — GitHub issue #32.
  **Addendum 3**: testing against real statements (via D29's
  auto-discovery, once several real accounts were configured at once)
  surfaced two robustness bugs in `StatementImportProvider`, both fixed
  without changing its external behavior. First, `pdf-extract` doesn't
  just return `Err` for every malformed input — a real statement's
  unusual font encoding made it panic outright (`unexpected encoding
  "SymbolEncoding"`), which would otherwise crash the whole CLI process;
  `pdf_text::extract_text` now wraps the call in `catch_unwind` and
  turns a caught panic into an ordinary, skippable `ExtractError`.
  Second, `engine::run` instantiates one `Provider` per provider *type*
  (not per source) and fetches every source concurrently — so once more
  than one `statement_import` source existed, every one of them shared
  the same `StatementImportProvider` instance and the same
  `processed_files.json` ledger, and concurrent `fetch()` calls raced on
  its read-modify-write cycle (surfacing as a spurious "no such file or
  directory" when two writers' atomic-write temp files collided, and
  more subtly as a lost update even when they didn't crash).
  `StatementImportProvider` now holds a `tokio::sync::Mutex` around that
  one file's load→mark→save sequence; unrelated work (PDF parsing,
  other sources entirely) still runs fully concurrently.
  **Addendum 4**: `ChaseStatementParser` now also recognizes a real
  credit-card layout (verified against a real Chase Sapphire Reserve
  statement — field labels only, never a real balance/account number/
  name), alongside the original checking/savings layout — closing half
  of the gap the addendum 2/3 caveats flagged as unverified. Account
  identification uses `"Account Number:  XXXX XXXX XXXX ####"` (masked
  groups, last 4 real) rather than checking's unmasked `"Account ending
  in ####"`; both are now found via one shared "skip past masking
  characters, then capture the digit run" helper. Category detection's
  liability-keyword list gained `"Credit Access Line"` — this real
  statement's actual wording, which the original guessed list (`"Credit
  Limit"`) would have missed entirely, since it never appears verbatim.
  `"Credit Limit"` stays in the list too, for other Chase card products
  that may still use it. Still open: this same statement's newest PDF
  hits the pdf-extract panic from addendum 3's fix on the checking side
  (a different real file, unrelated font-encoding issue) — tracked
  separately, not fixed by this addendum.
  **Addendum 5**: real multi-account testing surfaced a further ledger
  correctness gap — `newest_unprocessed_pdf` only ever excluded files
  already recorded as processed *by content hash*, not files older than
  whatever had already been successfully processed. If two statements
  for the same account (e.g. April and May) both existed before the
  *first* fetch ever ran, the first fetch correctly picked the newer
  one, but the very next fetch — finding the older file still
  individually "unprocessed" — would process it too, silently
  regressing the reported balance to a stale statement. Fixed by
  tracking each source's last-processed file mtime
  (`SourceLedgerEntry.last_processed_mtime_secs`) and never selecting a
  candidate strictly older than it (ties allowed through, since two
  files can legitimately share a whole-second mtime).
- **D29 — Statement sources auto-discovered from `~/Statements/<Institution>/<Account>`**
  (§6.3, Phase K, tasks 38–41): task 37 made adding a `statement_import`
  source possible through the UI, but each one still had to be added by
  hand, one directory at a time. This decision adopts a fixed directory
  convention — one leaf directory per account, matching the existing
  one-`watch_dir`-per-source model exactly — and scans it once per
  process at CLI startup, `add_source`-ing a new `SourceConfig` for every
  leaf not already registered by `watch_dir`. Root path (`~/Statements`)
  is fixed, not configurable in v1, same precedent as `storage_dir` (D17).
  A directory added while obol is already running (mid Sources↔Dashboard
  loop) isn't picked up until the next invocation — same "one-shot
  synchronous CLI, no background watcher" reasoning as D28's decision to
  skip a `notify` dependency. Discovery never removes a source if its
  directory later disappears — same scope boundary as the rest of this
  module. **Category is determined from the statement's own content, not
  the directory name** (explicit user direction, since a directory name
  alone can't reliably say asset vs. liability) — `ParsedStatement` gained
  a `category` field; Vanguard/Fidelity hardcode `Asset` (no liability
  products in this app's scope, §7); Chase detects via generic
  credit-card terminology. **The Chase heuristic is explicitly unverified
  against a real credit-card statement** — only Chase's checking layout
  was ever confirmed against real statement wording (D28's addendum) —
  unlike the rest of this module's real-structure-verified parsing logic.
  A leaf whose statement can't be parsed, or whose institution has no
  registered parser, is skipped and warned about, not treated as fatal —
  one bad leaf must never block discovering the rest of the tree.
  **Addendum**: content stays the primary category signal, but when it
  lands on the uncertain `Asset` default, a small generic keyword check
  against the newest statement's filename (`credit`, `card`, `visa`,
  `mastercard`, `amex`, `loan`, `mortgage`) can push it to `Liability` as
  a tiebreak — this only ever pushes toward `Liability`, never away from
  a positive content match, and applies uniformly rather than
  institution-specific (harmless for Vanguard/Fidelity in practice, and
  arguably useful defense-in-depth if a statement is ever misfiled).
- **D30 — Apple Card (Goldman Sachs) covered via statement import,
  `ManualEntryProvider` never built** (§7, FR2, Phase L): FR2's original
  plan assumed Apple Card had no downloadable statement at all, so v1
  planned a `ManualEntryProvider` (task 15) purely for this one account.
  Corrected: the Wallet app exports a PDF statement, so it fits the
  existing `StatementParser` pattern exactly like every other
  institution — no new provider mechanism needed. `AppleCardStatementParser`
  is verified against a real Apple Card statement (field labels only,
  never a real balance/account number/name/email). Always
  `Category::Liability` (a credit card has no asset variant) — no
  content-based detection needed, unlike Chase. No card/account number
  appears anywhere in this layout (same situation as Fidelity
  NetBenefits) — the closest stable identifier is the `"Apple Card
  Customer"` line naming the cardholder, used as the raw
  `account_identifier` the same way Fidelity uses its plan-name line.
  One real parsing subtlety: the statement shows both a `"Previous Total
  Balance $X"` (prior period) and a standalone `"Total Balance $X"`
  (current) — since the former's text literally contains the latter as
  a substring, a naive search would silently grab the stale figure;
  `find_current_total_balance` explicitly excludes any match immediately
  preceded by `"Previous "`. With this, `ManualEntryProvider` (task 15)
  is no longer needed for any institution in this app's current scope —
  parked indefinitely rather than built, since nothing left requires it.
- **D31 — Holdings breakdown for Vanguard Brokerage, terminal-native bar
  chart, no schema-version bump** (FR22, §14, Phase M): every account
  today reports exactly one balance — accurate for net worth, but it
  hides composition. Scoped to Vanguard Brokerage only (the one account
  type that actually lists individual positions today); rendered as
  proportional horizontal bars, not a pie chart — ratatui has no native
  pie/donut widget, and a bar breakdown is the terminal-native
  substitute. `Holding { symbol, description, value }` is extracted as
  a flat list with **no asset-class label baked in** — classification
  (`crates/core/src/holdings.rs`'s `classify`/`bucket`) is a pure,
  independently-testable function computed at read-time over
  already-persisted data, not part of any parser or the schema. This is
  deliberate: it means reclassifying a holding later never needs a new
  statement parse or a schema migration, and it's what makes "eventually
  per-ticker" (flagging e.g. one stock being too large a share of the
  portfolio) free later — same underlying `Vec<Holding>`, just
  aggregated differently. `Asset` gained `holdings: Option<Vec<Holding>>`
  and `Account` gained a default-implemented `holdings()` method (so no
  other `Account` impl needed to change); `AccountRecord` gained the
  matching optional field with the same `#[serde(skip_serializing_if =
  "Option::is_none", default)]` precedent `error_message` already
  established — confirmed against `migration.rs` that a purely additive
  optional field needs no `CURRENT_SCHEMA_VERSION` bump. Holdings are
  deliberately **not** persisted into `ProcessedFilesLedger` — only ever
  available fresh off an actual statement parse, never carried forward
  on a "no new statement this run" fetch. A holdings breakdown
  temporarily not showing on such a run is a harmless, self-healing UI
  degradation, not worth extending the ledger's on-disk shape a second
  time in the same session `last_processed_mtime_secs` already needed a
  `#[serde(default)]` fix for.
  **Addendum**: `VanguardStatementParser`'s holdings extraction (the
  `"Sweep program"`/`"Mutual funds"` tables) is verified against a real
  Cash Plus/Brokerage statement (field labels/section headers only,
  never a real balance/account number/name). One real finding this
  corrected: the account turned out to hold Vanguard *mutual* index
  funds (e.g. `"VANGUARD BALANCED INDEX ADMIRAL CL"`), not ETFs or
  individual stocks — none contain the literal phrase `"index fund"` or
  `"etf"` the original classification heuristic looked for, only
  `"INDEX"` embedded in the fund's own naming convention. The heuristic
  was broadened accordingly, and the bucket's label changed from `"ETF"`
  to the more accurate `"Fund"` (covering both ETFs and mutual funds —
  the same signal either way for the concentration risk this feature
  exists to surface). Both tables show two dates' worth of balance per
  row/line; the *last* dollar amount is taken as current, following the
  same earlier-date-first, current-date-last ordering this statement
  uses everywhere else it shows a two-point comparison.
- **D32 — Morgan Stanley / E*TRADE statement parser; corrects D28's
  wrong Fidelity claim** (§7, FR1, Phase N): D28's addendum and Phase
  J's "Follow-on" note in `docs/tasks.md` both claimed Morgan Stanley's
  §7 row turned out to be covered by a Fidelity NetBenefits statement,
  so no separate parser was needed. **This was wrong** — Morgan Stanley
  acquired E*TRADE in 2020, and it's a real, separate brokerage account
  with its own stock/RSU holdings, structurally and institutionally
  unrelated to Fidelity NetBenefits. `MorganStanleyStatementParser` is
  verified against a real "Client Statement" (field labels/section
  headers only, never a real balance/account number/name). Balance
  comes from the `"BALANCE SHEET"` section's `"TOTAL VALUE $X $Y"` line
  (last of 2 amounts, the familiar earlier-then-current convention).
  Both `"morganstanley"` and `"etrade"`/`"e*trade"` dispatch to this
  parser, since both names appear on real statements. Always
  `Category::Asset` (same no-liability-products simplification as
  Vanguard — a margin debit balance could in principle make this
  wrong, but isn't handled).
  **Holdings extraction (spec D31) differs structurally from
  Vanguard's**: an individual stock row shows five dollar amounts
  (Share Price, Total Cost, Market Value, Unrealized Gain/Loss, Est Ann
  Income, in that column order) and Market Value — the one that
  matters — is the **third**, not the last. Verified against exactly
  one real holding with all five columns populated; a position with
  missing cost-basis data (shown as `"—"` per this statement's own
  disclosures) could shift this counting, a stated limitation rather
  than something guessed past. Deliberately excludes `"STOCK PLAN
  DETAILS"` (unvested/potential RSU shares) from holdings — the
  statement's own disclosure states plainly that those values aren't
  actual held assets and aren't SIPC-protected; counting them would
  overstate real current account value.
- **D33 — `pdftotext` fallback for `pdf-extract`'s unsupported font
  encodings** (§6.3, Phase O): a real Chase Checking statement's fonts
  use `SymbolEncoding`, which `pdf-extract` 0.12.0 — the latest release,
  confirmed against its own unreleased source too — has never supported
  at all (it only maps `MacRomanEncoding`/`MacExpertEncoding`/
  `WinAnsiEncoding` and hard-`panic!`s on anything else). Not a bug a
  version bump fixes. Rather than fork/patch `pdf-extract`,
  `pdf_text::extract_text` now shells out to the `pdftotext` CLI
  (poppler-utils) as a best-effort fallback whenever `pdf-extract` fails
  — by panic (already caught, D28's addendum) or by `Err`. `pdftotext`
  isn't a Cargo dependency: if it isn't installed, or fails for its own
  reasons, the fallback quietly returns nothing and the caller reports
  `pdf-extract`'s original error, so a machine without poppler installed
  still gets a sensible message. Verified against the real statement
  that surfaced this gap; not covered by an automated test (would
  require bundling or asserting on a real `pdftotext` install in CI) —
  same rendering-code-style carve-out as this module's terminal setup/
  teardown (§5/D9).
- **D34 — Chase Checking's real layout: full account number, split
  label/value, repeated per-page marker** (§6.3, Phase O): the same real
  Chase Checking statement that surfaced D33 also uses a third real
  Chase layout, distinct from both layouts `chase.rs` already handled.
  Three real findings, all fixed in `chase.rs`: (1) its `"Account
  Number:"` is followed by the **full, unmasked** account number, not a
  masked last-4 group like the credit-card layout — account-id
  extraction now always keeps the last 4 digits of whatever digit run
  it finds, which is a no-op for an already-4-digit run so both layouts
  still work unchanged; (2) its `"CHECKING SUMMARY"` table splits each
  row's label and dollar value onto separate lines/paragraphs (a
  pdf-extract column-order artifact, same category as Vanguard's
  fund-table quirk, D31's addendum) — balance extraction now falls back
  to finding `"Ending Balance"` and then the next `"$"` within a bounded
  window when the adjacent `"Balance $"` substring search finds nothing;
  (3) **a real, previously-unexercised bug**: this statement repeats
  `"Account Number:"` on every page, which every prior single-page
  synthetic fixture never exercised — without deduping by last4, each
  repeat was read as a distinct account and the whole statement was
  rejected as `AmbiguousMatch` even though every occurrence names the
  same one account. `extract_account_sections` now dedupes by last4,
  keeping the first occurrence whose balance can be found.
- **D35 — Recommendation tracking added as a new feature area** (FR23–FR28,
  §13), generalizing the specific recommendations from a June 2026 advisor
  plan (emergency fund, savings rate, retirement probability of success,
  estate documents, insurance) into a `Recommendation` abstraction with four
  distinct value sources (snapshot-derived, user-config, manually-tracked
  external, checklist) rather than one threshold model forced onto
  everything. Deliberately kept separate from the `Account`/`Provider`
  machinery (§10, §11) — a `Recommendation` reads from a completed
  snapshot's `Account` data (type A) or from its own config (types B–D), it
  is never itself an `Account` or fetched by a `Provider`. Two explicit
  decisions within this: **(a)** all thresholds and manually-entered
  figures are user-editable, never hard-coded, since financial plans are
  reviewed annually and any given plan revision's specific numbers are
  illustrative defaults, not constants; **(b)** rollout is phased by
  automatability (v0.5a–d, §16) rather than delivered as one large feature,
  starting with what's already computable from existing snapshot data
  (leaning on the same categorized `Account` types §7's real institution
  work already established) and ending with the hardest-to-automate,
  manually-tracked external metrics. Not yet verified against a second real
  advisor-plan revision — the editability requirement (a) exists precisely
  so that a future revision's different numbers don't require a code
  change, but that assumption itself is untested until one actually shows
  up.
- **D36 — Emergency fund coverage (v0.5a, Phase P): first slice of
  recommendation tracking, deliberately narrower than D35's full
  architecture** (§13.1 Type A): four scope decisions, each reversible/
  extendable later without rework. **(a)** No generic `Recommendation`/
  `ValueSource` enum yet — D35's §13.2 sketch has four variants but only
  Type A has real logic behind it this slice; a concrete
  `EmergencyFundThresholds`/`EmergencyFundStatus` pair avoids wrapping
  one metric in an otherwise-empty abstraction, matching this codebase's
  existing preference for "three similar lines over a premature
  abstraction." The generic enum is introduced in v0.5b once Type D
  (checklists) actually needs to be distinguished from Type A — no
  schema/migration cost either way, since this lives in memory/config,
  not the versioned snapshot schema. **(b)** A new Dashboard panel, not
  §14's dedicated Recommendations screen — that screen's add/edit/
  remove UI fits the general case once Type D exists and there's an
  actual growing, heterogeneous list to manage; v0.5a has exactly one
  always-present metric with nothing to add or remove.
  `draw_emergency_fund_coverage` mirrors `draw_holdings_breakdown`'s
  shape but, unlike it, is **always** rendered, not conditional — an
  unconfigured/no-data state is itself meaningful status worth always
  surfacing (same "not buried in a details view" instinct as the Plaid
  Item usage counter, §7.1). **(c)** Two data sources, handled
  differently: the cash total (checking + money-market balances) is
  fully automatic, already-fetched data — no new input. The target
  monthly-expense figure has no derivable value at all (§3's non-goal:
  no transaction-level budgeting), so rather than silently defaulting
  and only showing a "go edit a file" hint, the CLI **prompts for it
  interactively** the first time the Dashboard screen is entered with
  it unset, and persists whatever's entered so it's asked at most once.
  This prompt is plain `stdin`/`stdout` in `main.rs`, run *before*
  `dashboard::run()` enters raw/alternate-screen mode (ratatui can't
  easily do simple line-input mid-render) — and is wired only into the
  interactive Dashboard flow, never a future headless `obol snapshot`
  run, which can't block on stdin. One attempt per run: blank or
  invalid input skips and is asked again next run, no retry loop. The
  red/yellow/green band thresholds keep their spec-given defaults (6/9
  months, §13.1) — only the target figure has no sensible default, so
  only it gets a first-run prompt. **(d)** The config file is
  generically named and shaped — `rules.yaml`, not
  `emergency_fund_thresholds.yaml` — via a private `RulesFile {
  emergency_fund: EmergencyFundThresholds }` wrapper (same unwrapping
  precedent `sources.rs`'s private `SourcesFile` already sets), so a
  future rule type can add its own top-level section later without
  renaming or restructuring the file. The *file* is generic; the *Rust
  API* stays concrete per (a). Saving is a read-modify-write (load the
  existing file, replace just the `emergency_fund` field, write the
  whole thing back) rather than a blind overwrite — this matters once a
  second field is ever added to `RulesFile`, so a save doesn't reset it
  to a default. **Explicitly not yet solved**: `RulesFile` has no
  catch-all field, so an unrecognized top-level key in an externally
  hand-edited file is still dropped on the next save, same as any other
  typed-struct round-trip in this codebase — worth revisiting only if
  that ever matters in practice, not solved speculatively here. Finally,
  `rules.yaml` **fails soft**, unlike `sources.yaml`'s fail-hard
  treatment (§9.1): a malformed file logs a warning and falls back to
  defaults rather than exiting the process, since a broken rules file
  degrades one dashboard panel, not the whole run's ability to know what
  to fetch.
  **Addendum — future direction, not built now**: the target
  monthly-expense figure is currently manual entry, since it's the one
  number Obol genuinely can't derive from balance data alone. A future
  version could instead calculate actual monthly expenses by parsing
  transaction-level detail out of bank/credit-card statements — but
  that's a real reversal of an existing, explicit boundary, not a small
  addition: §3's non-goal ("Not a transaction-level budgeting tool")
  and D28's statement-import design both explicitly scope statement
  parsing to one balance figure per statement, "never per-transaction
  detail — no categorization or trend abstraction is introduced
  anywhere in this design." Revisiting this would mean deliberately
  narrowing or removing that non-goal, not just extending
  `StatementParser`, and should be a separate, explicit decision made
  when it's actually prioritized — noted here so the tension is visible
  in advance, same as D31's addendum flagged reusing `Holding` data for
  a future concentration-risk recommendation without building it early.
  **See D38** for the broader version of this same idea (full
  Simplifi-replacement spend categorization, not just this one target
  figure), explored and explicitly parked.
- **D37 — Checklist tracking (v0.5b, Phase Q): tri-state status, no
  precondition mechanism yet, `rules_storage.rs` extraction** (§13.1
  Type D): second slice of recommendation tracking, confirmed via
  direct conversation. **Tri-state, not binary**: `Complete` /
  `Incomplete` / `NotApplicable`, replacing the earlier binary
  complete/incomplete model — `NotApplicable` is excluded from both the
  numerator and denominator of the "X/N complete" figure, since an item
  marked "doesn't apply to me" shouldn't count against the ratio.
  **Type C stays parked** (not designed or built). The 7-item checklist
  list is fixed/hardcoded for this slice, not user-addable/removable.
  **No precondition/auto-hide mechanism** — an earlier draft described
  a per-item precondition that would hide an item entirely until
  relevant; this is deferred in favor of the simpler tri-state-only
  model, with `NotApplicable` as the manual escape hatch instead.
  Explicitly not mutually exclusive with a future automatic `Hidden`
  state, so auto-hide can be layered on later without a data-model
  rework. **`rules_storage.rs` extracted** from `emergency_fund_storage.rs`
  once `checklist` became a second real section of the same
  `rules.yaml` file (anticipated by D36) — sharing the load/save
  mechanics avoids two independent read-modify-write cycles racing on
  one physical file, a real correctness hazard, not just duplication;
  `RulesStorageError` replaces the narrower
  `EmergencyFundThresholdsStorageError` (breaking rename, fine
  pre-1.0). **The dedicated Recommendations screen is built this
  slice** (`recommendations_screen.rs`), inverting D36's panel-only
  decision — D36's own addendum named exactly this case (an actual
  growing, heterogeneous list of items to manage) as the trigger for
  building it, and Type D is that case. Dashboard gains an always-
  visible checklist panel (every item's description + `[x]`/`[ ]`/`[-]`
  status symbol, title bar carrying the "X/N complete" figure — not
  just a one-line count, revised once the initial summary-only version
  shipped and read as too little detail) alongside the emergency-fund
  panel, navigable via a new `'r'` key; the dedicated screen itself is
  where toggling actually happens, using `Space` to cycle the selected
  item's status and persist immediately (no batching), mirroring the
  existing `sources_screen.rs` list-navigation and
  `multi_select_accounts` toggle conventions rather than introducing
  new ones.
- **D38 — Transaction-level budgeting (replacing Quicken Simplifi):
  explored, explicitly parked, not built** (§3). **Superseded by D44**, which
  builds it, on SimpleFIN transactions and local categorization rather than the
  statement-parsing and Plaid-Transactions routes weighed here. Raised as a possible
  extension — using the already-parsed Chase and Apple Card statements
  to categorize spend the way Simplifi does today, rather than just
  extracting one balance figure per statement. This would directly
  reverse two things already written into this spec as explicit
  boundaries: §3's non-goal ("Not a transaction-level budgeting tool")
  and D28's statement-import design ("never per-transaction detail —
  no categorization or trend abstraction is introduced anywhere in
  this design"). Explored but **parked, not scoped for any upcoming
  phase**. Two findings from that exploration, worth keeping if this is
  ever revisited: **(1)** itemized-transaction parsing is a
  meaningfully larger surface than balance extraction — real statement
  text already confirms Chase's checking statement has a full
  `TRANSACTION DETAIL` table (dates, descriptions, amounts, running
  balance) that would need robust per-row parsing, not a single
  dollar-figure search, and every institution's layout differs.
  **(2)** categorization is the harder half of the problem — tools
  like Simplifi lean on an aggregator's pre-trained categorization
  (Plaid's separate *Transactions* product, distinct from the *Balance*
  product this app uses today, D22), not hand-rolled merchant-name
  rules with no training data behind them. If revisited: Chase could
  plausibly use Plaid Transactions (real Plaid access already
  established) for categorized data with comparatively little new
  parsing work; **Apple Card has no aggregator path at all** (the
  reason it's on statement-import in the first place, D30), so it would
  need real itemized-transaction PDF parsing with no categorization
  help from anywhere — the harder of the two by a wide margin. Any
  future work here should be scoped as its own project phase, not
  folded into the recommendation-tracking work D35–D37 cover.
- **D39 — Credit card spend trend chart (§13.4, Phase R): a narrower,
  cheaper proxy than D38's parked scope, not a reopening of it**:
  charts `Category::Liability` account totals (Chase credit card +
  Apple Card today) across recent snapshots as a "monthly spend" proxy,
  under the explicit assumption these cards are paid off each cycle —
  needs no transaction-level parsing at all, just a time series over
  balance figures already extracted every run. **(a)** `ThresholdBand`
  (previously living solely inside `emergency_fund.rs`) is extracted to
  its own `threshold_band.rs` — this feature's `band_for_spend` needs
  an inverted "higher is worse" comparison direction from
  `emergency_fund::band_for`'s "lower is worse," so the shared enum no
  longer belongs to either domain module specifically; a ~15-line,
  behavior-preserving move, same "generalize once a second real
  consumer exists" precedent as D37's `rules_storage.rs` extraction.
  **(b)** `HISTORY_LIMIT = 18` snapshots — obol has no scheduled runs
  until v0.4 (§16), so this reflects "recent runs," not calendar
  months; the chart's x-axis uses each snapshot's real timestamp rather
  than a simplified index specifically so that unevenness stays
  visible instead of being visually implied away. **(c)** Same panel +
  dedicated screen split as D36/D37: an always-visible Dashboard
  summary line (current period total + band, mirroring the
  emergency-fund panel exactly) plus a dedicated `'c'` screen for the
  chart itself — a chart needs real space to be legible, unlike a
  single status line. **(d)** `CurrentPeriodSpend` mirrors
  `EmergencyFundStatus`'s shape (`Computed { total, band }` /
  `NoLiabilityAccountData`) — the same "never a bare misleading number"
  instinct D36 already established, applied only to the single
  current-period figure; the historical series itself stays a plain
  `f64` per point, which reads fine in a multi-point chart. **(e)**
  `time`'s `"parsing"` feature was added to `crates/core/Cargo.toml`
  (previously only `"std"`/`"formatting"` — nothing before this parsed
  an RFC3339 string back into a real timestamp) to support
  `OffsetDateTime::parse` on each snapshot's `created_at`; `crates/cli`
  gained `time` as a new direct dependency (`"std"` only, no
  `"formatting"`/`"macros"`) since it needs to name
  `time::OffsetDateTime`'s type directly (it appears in
  `SpendPoint.timestamp`, a public field on a type re-exported from
  `obol-core`) and formats dates via plain `Month`/`day()` field access
  rather than the `format_description!` macro system, avoiding two
  extra feature flags for one simple `MM/DD` label. This is ratatui's
  first real use of its `Chart`/`Dataset`/`Axis`/`GraphType` widgets —
  everything built before this rendered as plain text, manual Unicode
  bars, or lists.
- **D40 — Four more checklist items, drawn from general financial-
  planning best practices, not this user's specific plan** (§13.1
  Type D): beneficiary designations current, trust funding confirmed,
  umbrella liability coverage, and POA/healthcare directives
  accessible. Brings `CHECKLIST_ITEMS` to 11. Purely additive — no new
  architecture, since Type D's tri-state model (D37) already handles
  an arbitrary fixed list. Part of a broader review of standard
  fiduciary/CFP-style planning categories (cash flow, risk management,
  investments, tax, retirement, estate) the user asked for in general
  terms; most of that list was triaged and explicitly **not** built
  here — several need data Obol has no source for (fund expense
  ratios, cost-basis/lot data, per-account tax treatment), and a few
  (withdrawal-rate sustainability, Social Security claiming strategy)
  edge into actuarial/planning judgment calls this app shouldn't
  automate even in generic form. The one item from that review that
  *is* being built is high-interest debt payoff prioritization — see
  the next decision.
- **D41 — High-interest debt payoff priority (§13.5, Phase T)**: the
  one item from D40's best-practices review judged buildable now,
  since it needs only one new manually-entered number (an interest
  rate) layered onto data Obol already has (liability balances). Five
  scope decisions, each following existing precedent rather than
  introducing a new pattern: **(a)** rates keyed by `source_id` (the
  stable, hand-typeable id from `sources.yaml`), not `account_key` (a
  salted hash) — same precedent `ChecklistStatuses` already set keying
  by `item.id`. **(b)** rates are a plain percentage number (`24.99`
  for 24.99% APR), documented explicitly to avoid unit ambiguity — a
  real bug class if left implicit. **(c)** bundled into one
  `DebtPayoffConfig { high_interest_at_or_above, interest_rates }`,
  one field on `RulesFile`, matching the existing
  one-cohesive-struct-per-section precedent
  (`EmergencyFundThresholds`, `ChecklistStatuses`,
  `MonthlySpendThresholds`) rather than a generic
  `Recommendation`/`ValueSource` type (§13.2's sketch stays deferred,
  same reasoning as D36/D37). **(d)** deliberately does not reuse
  `ThresholdBand` — this is a binary flag (meets/exceeds the
  threshold), not a three-color gradient, so forcing that fit would be
  wrong, not a simplification. **(e)** `DebtPayoffStatus` is
  three-state (`Flagged(Vec<FlaggedDebt>)` / `NoHighInterestDebt` /
  `NoRatesConfigured`), the same "never a bare misleading state"
  instinct as `EmergencyFundStatus` and `CurrentPeriodSpend` —
  `NoRatesConfigured` (the map is empty) is a real, distinct "you
  haven't set this up yet" state, not conflated with "checked and
  nothing's high." `Flagged` entries are sorted by rate descending.
  Only `Category::Liability`/`Status::Ok` accounts are ever
  considered — a stray rate entry for the wrong id, or an account
  whose fetch failed this run, can't produce a false flag. **Dashboard
  panel only, no dedicated screen** — same reasoning as D36/D39: this
  is read-only, derived data with nothing to toggle, unlike Type D's
  checklist (D37) which needed one. No new `Screen` variant, no new
  keybinding. Rates remain hand-edited in `rules.yaml` — no in-TUI
  editing UI exists yet for any recommendation type in this app.
- **D42 — Auto-extracted APR from Chase/Apple Card statements (§13.5,
  Phase U)**: surfaced live the same day D41 shipped — the user
  hand-typed `chase_credit_card` into `rules.yaml`, but the real
  `source_id` was `chase_sapphirereserve`, so nothing got flagged,
  silently (no false positive, by design, but also no feedback that
  the key was wrong). Real statements already show APR in plain text,
  so `StatementImportProvider` now extracts it and writes it straight
  into `debt_payoff.interest_rates`, closing the manual-entry step
  (and this class of typo) the same way balance already works — a
  user decision made explicitly (via `AskUserQuestion`) in favor of
  auto-populating over merely surfacing the value for manual copying.
  `ParsedStatement` gains `apr: Option<f64>` (percentage number, same
  unit convention as `DebtInterestRates`), `None` for every
  institution with no APR concept and for Chase layouts without an
  `INTEREST CHARGES` section. **Chase's real statement structure
  differs meaningfully from Apple Card's**: Chase shows a table of
  *separate* rates per balance type (Purchases, Cash Advances, Balance
  Transfers/My Chase Loan, each like `"19.49%(v)(d)"`) — only the
  Purchases row is extracted, since that's the rate that applies to an
  ordinary carried/revolving balance, found via a two-step marker
  search (`INTEREST CHARGES` section, then `PURCHASES` within it) that
  correctly skips past Cash Advances' rate later in the same table.
  Apple Card shows one flat rate (`"Annual Percentage Rate (APR) 14.49
  % (variable)"`, note the space before `%`, unlike Chase's adjacent
  format). No shared parsing-utility module between the two — matches
  this module's existing precedent of each parser file owning its own
  near-identical small helpers rather than a premature shared
  abstraction for two call sites. The write is **category-gated**
  (`Category::Liability` only, matching `evaluate_debt_payoff_priority`'s
  own filter) and **fresh-parse-only** (never the ledger-fallback
  "nothing new" branch — same precedent D31 established for holdings),
  **always overwrites** whatever's currently in `rules.yaml` for that
  `source_id` including a prior manual entry (the statement is treated
  as the source of truth, same stance already taken for balance), and
  is **best-effort/non-blocking** — a write failure is logged via
  `tracing::warn!` and never fails the fetch itself, mirroring §9.1's
  "snapshot persistence is best-effort, not blocking." A second,
  separate `tokio::sync::Mutex` (`rules_lock`, alongside the existing
  `ledger_lock`) guards `rules.yaml`'s read-modify-write inside
  `StatementImportProvider` — not reusing `ledger_lock`, since that
  guards an unrelated file and sharing one lock across both would
  serialize sources with no actual data dependency on each other.
  **Testing note**: extraction correctness (chase.rs/apple_card.rs) and
  storage correctness (debt_payoff_storage.rs) are both directly unit
  tested; the full `fetch()`-level integration is only exercised
  against the existing checking-layout PDF fixture (which has no APR,
  proving the gate never spuriously writes) since no real
  credit-card/Apple-Card binary PDF fixture exists in this repo yet —
  the positive "a real statement's rate gets written" path is verified
  by the manual end-to-end walkthrough against real statements instead
  of an automated fixture-based test.
- **D43 — The GUI is a native Tauri desktop app, not a local HTTP
  endpoint, and the `ratatui` TUI retires** (§6.1, §14, §15, §16 v0.3;
  **supersedes D7 and D19**, narrows D5 and FR19). Tracked as issue #36.
  The TUI caps what the dashboard can show — charts, subtotals and
  tri-state checklist cycling all fight a terminal grid — and the
  transaction categorization review queue (D38, issue #35) needs
  clickable, bulk-editable rows that `ratatui` cannot give at all. That
  queue is the deciding factor, not the cosmetics: it is the one screen
  this project genuinely cannot build in a terminal, so the frontend
  decision is made once, now, rather than after building it twice.
  **Why Tauri over D7's HTTP endpoint:** D7 accepted real local attack
  surface — a listening port, DNS-rebinding from a malicious page in
  another tab, and a session-token/`Host`-validation design that was
  never actually done — purely to avoid bundling a UI framework. A
  bundled `.app` has no listening port, so that entire mitigation list,
  and the §4 threat-model entry behind it, disappears rather than
  needing to be designed. The backend also stays Rust calling
  `obol-core` directly through Tauri commands, so there's no HTTP
  serialization layer for the `Provider`/`Snapshot` contract to drift
  across. Being honest about the reversal: D7's stated reason was
  simpler packaging, and that reason was sound when a native GUI meant
  shipping a toolkit; Tauri on WKWebView doesn't bundle a browser
  engine, so the packaging argument that justified D7 no longer holds.
  **Why Tauri over `egui`/`iced`,** which would have kept the repo 100%
  Rust: macOS Keychain writes currently fail with
  `errSecMissingEntitlement` (D24, issue #28), and the entitlement that
  fixes that is carried by a signed `.app` bundle — which Tauri produces
  as its normal build output. §15 notes the release binary cannot
  persist a Plaid access token until D24 is resolved, so this is not a
  side benefit but the strongest single argument for the bundle. It is
  verified by a spike before the port begins, not assumed; if a signed
  bundle turns out not to fix it, `egui` becomes the better choice and
  this decision should be revisited rather than defended.
  **Accepted cost, against §4's minimal-dependency principle:** the
  frontend is Svelte 5 + TypeScript + Vite, which brings an npm
  dependency tree into a repo that previously contained no JavaScript.
  This is a genuine regression on supply-chain surface in a tool that
  handles bank credentials, and is mitigated rather than waved away —
  no UI component library, no CSS framework, nothing loaded from a CDN,
  `package-lock.json` committed alongside `Cargo.lock`, and `npm audit`
  added to `make audit` beside `cargo audit` (D21). Svelte specifically
  because it compiles to plain JS and ships no framework runtime,
  keeping that tree near its floor. `egui` remains the fallback if the
  tree ever grows past what §4 tolerates.
  **The TUI retires; the CLI does not.** FR19/FR20 and D5 required a
  terminal interface for scheduled, headless runs — that is the `clap`
  dispatcher and `obol snapshot`, not the `ratatui` screens. The four
  screens (`dashboard.rs`, `sources_screen.rs`,
  `recommendations_screen.rs`, `monthly_spend_screen.rs`) are deleted
  only once the desktop app reaches parity, in a commit of their own, so
  a working interface exists at every point in between. Until that
  commit the TUI is still the usable one, which is why issue #30
  (Dashboard hangs on re-entry) stays open rather than closing as
  won't-fix. Keeping both long-term was considered and rejected: every
  feature after this would be built twice, and the review queue could
  only ever be built once anyway.
  **Charts stay `plotters`** (§15), rendered to an SVG string in the
  Tauri backend and handed to the frontend as data rather than drawn
  through `ratatui` widgets. Chart code stays in Rust where it's
  unit-testable, the Okabe–Ito palette stays defined in exactly one
  place, and no JavaScript charting dependency is added. The cost is no
  hover or tooltip interaction; revisited if that's actually missed,
  which won't be known until v0.3b puts a real chart in a window.
  **Rollout is sliced, not one port** (§16 v0.3a–d). v0.3a is net worth,
  per-account balances and the holdings bars (FR6, FR8, FR22) —
  everything whose only input is a `Snapshot` — and deliberately
  excludes every `rules.yaml`-derived panel, so it overlaps nothing the
  SimpleFIN migration (issue #37) is currently changing and can be
  developed against a fixture snapshot in parallel with it. The mock
  seam is an `OBOL_STORAGE_DIR` override pointed at a committed fixture,
  not a `MockProvider`: the view's only input is a snapshot, so there is
  nothing a fake provider would add beyond a thing to delete later.
- **D44 — Obol replaces Simplifi for budgeting: categorized transactions
  and a monthly spending plan** (§1, §3, §11.4, §13.6, §14, §16 v0.6;
  **supersedes D38**, withdraws §3's "not a transaction-level budgeting
  tool" non-goal). Prompted by screenshots of Simplifi's two features worth
  keeping — a categorized monthly transaction list, and a spending plan of
  income, bills, planned spend and other spend rolling up to "left this
  month" — whose arithmetic this spec now reproduces exactly (§13.6).
  **Why D38's reasons for parking no longer hold:** D38 found the two hard
  halves to be itemized-transaction parsing (per-institution PDF tables) and
  categorization with no training data. SimpleFIN removes the first: it
  delivers transactions as structured data (#38), so nothing is parsed from
  PDFs. The second is answered two ways — the user's own Simplifi history,
  exported once to CSV, seeds merchant rules from years of transactions
  they already categorized by hand; and categorization is deterministic
  local rules (#35), never an LLM or network call, so a wrong category is
  fixed once and stays fixed.
  **Shape of the design.** Transactions are a separate store from snapshots
  (§11.4), so FR12's PII-free snapshots are untouched; transaction files are
  a new sensitive class with the same `0600` protection and no logging.
  Categories are resolved at read time from rules, so an edit applies to
  the past as well as the future. Transfers between the user's own accounts
  — a card payment above all — are detected and excluded, since otherwise
  every purchase on a card is counted twice: once on the card, once as the
  payment. Bills and income share one recurring-series mechanism that obol
  suggests and the user confirms (§13.6). Pending transactions are excluded
  for now (#38), trading a 1–3 day lag for never showing an amount that later
  changes.
  **What's deliberately out of v0.6:** savings goals, subcategories,
  carrying an overspend forward, and per-transaction category overrides.
  Each is a real Simplifi feature; none is needed for the plan's arithmetic
  to be right, which is the bar for this slice.
  **Open-data seed, considered and deferred:** OpenStreetMap's Name
  Suggestion Index (3-Clause BSD) maps chain brands to OSM tags, which map
  onto budget categories (`amenity=fuel` → Auto & Transport). It is a good
  fallback below the user's own rules and is planned as a follow-up; the
  built-in lookup matches by word-prefix against a table precisely so a
  large generated table can replace the hand-picked one without a code
  change. Public MCC lists were rejected for now: SimpleFIN's standard
  schema carries no MCC (#35).