# Retired milestone M10 - Docs Custom Hostname Cutover

**Milestone.** M10
**Outcome.** completed
**Retired.** 2026-11-27
**Source status.** tabilet/memory-bank/status-M10.md
**Source specification.** tabilet/memory-bank/milestone.md#m10---docs-custom-hostname-cutover
**Evidence.** ba52786b7511fe999ff03e8e639452bc08cf2208
**Worktree.** includes uncommitted changes
**Review.** passed
**Review iterations.** 2
**Verification.** Class O gates reused from `ba52786b7511fe999ff03e8e639452bc08cf2208` with unchanged gate inputs (`status-M10.md` review-note edits only): `PYTHONPATH=.pylibs python3 -m mkdocs build --strict` PASS (1.572s), root `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go build ./...` PASS (0.326s), `go vet ./...` PASS (0.587s), `go test -count=1 ./...` PASS (6.341s wrapper), `go test -race -count=1 ./...` PASS (45.058s), and `git diff --check` PASS (0.008s). Preserved original `hcl/` local `GOPROXY=off` failure (`github.com/OpenUdon/uws v0.0.0-20261006181058-6a267306032e` missing in local cache); replaced for docs-only `M10` by owner approval `#1` (2026-11-27) with GitHub Actions CI run `46023579404` `hcl` job PASS on `9b086485b14e55958ad9335823c2ee6fd80c1bea`. Class R DNS/Pages/enforced-HTTPS cutover (`M10.3`, attempt 1/3) and live HTTPS/links/search/redirect checks (`M10.4`, attempt 2/3, 3.26s) PASS at `9b086485b14e55958ad9335823c2ee6fd80c1bea` / `origin/gh-pages` `c27a2e5954f43f139e8c66b75da85aab89c768aa`.
**Consolidated into.** [mkdocs.yml](../../../mkdocs.yml), [docs/CNAME](../../../docs/CNAME), [README.md](../../../README.md#L46), [tech-stack.md](../../memory-bank/tech-stack.md#documentation)

## Milestone specification

````markdown
## M10 - Docs Custom Hostname Cutover

**Stage/owner.** Implicit single stage; UWS (`M` lane).
**Planning approval.** Owner-approved requested-change proposal on 2026-11-27 (`approve as recommended`). Planning only; no execution, commit, push, DNS, Pages, or deployment authority is active.

**Depends on.** none
**Downstream impacts.** none
**Parallel-safe.** no
**Contracts read.** [mkdocs.yml](../../mkdocs.yml), [README.md](../../README.md), [deploy-docs.yml](../../.github/workflows/deploy-docs.yml), [test.yml](../../.github/workflows/test.yml), [docs/requirements.txt](../../docs/requirements.txt), and read-only DNS/GitHub Pages state.
**Write set.** `mkdocs.yml`, `docs/CNAME`, `README.md`, `tabilet/memory-bank/tech-stack.md`, `tabilet/memory-bank/status-M10.md` (plus `tabilet/memory-bank/milestone.md` at closure/retirement and `tabilet/memory-bank/architecture.md` if needed). Preserves `versions/**`, `schemas/**`, Go packages, `.github/workflows/**`, and Cloudflare `*.kinet.com` wildcard and other existing records.

**Scope.** Cut over the UWS MkDocs documentation site from `https://openudon.github.io/uws/` to `https://uws.kinet.com/`, keeping `https://openudon.github.io/uws/` redirecting cleanly to `https://uws.kinet.com/`. Prepare repository configuration (`site_url` in `mkdocs.yml`, `docs/CNAME` containing `uws.kinet.com`, `README.md` docs-site link, and `tech-stack.md` documentation facts), verify local strict MkDocs builds, and then execute the separately authorized external cutover (OpenUdon org domain verification, exact DNS-only Cloudflare CNAME `uws.kinet.com -> openudon.github.io`, `main` push/deploy via `.github/workflows/deploy-docs.yml`, and `OpenUdon/uws` Pages custom-domain binding with HTTPS enforced) and live verification.

**Acceptance.**

- `mkdocs build --strict` and `git diff --check` pass; `versions/**` immutability and Go root/`hcl/` build, vet, and tests remain passing and unchanged in behavior.
- `mkdocs.yml` sets `site_url: https://uws.kinet.com/`, `docs/CNAME` contains `uws.kinet.com`, `README.md` points to `https://uws.kinet.com/`, and `tabilet/memory-bank/tech-stack.md` records the custom domain.
- `uws.kinet.com` is verified in the `OpenUdon` GitHub organization, Cloudflare has an exact DNS-only `CNAME uws.kinet.com -> openudon.github.io` (preserving `*.kinet.com` and all other records), `.github/workflows/deploy-docs.yml` deploys `CNAME` and updated canonical URLs/sitemap to `gh-pages`, and `OpenUdon/uws` GitHub Pages binds `uws.kinet.com` with HTTPS enforced.
- Live checks verify HTTPS on `https://uws.kinet.com/` (no longer serving the wildcard Apache default page), root and deep links, canonical URLs/`sitemap.xml`, MkDocs navigation and search, and redirects from `https://openudon.github.io/uws/` (root and a deep path) to `https://uws.kinet.com/`.

**Verification.**

- **Class O prep & readiness (`M10.1`–`M10.2`):** `M10.1` is the required cheap readiness probe: inspect current DNS (`uws.kinet.com`), OpenUdon org verification status, and `OpenUdon/uws` Pages settings read-only, and verify local `mkdocs-material==9.7.7` availability. Under the owner's 2026-11-27 approval (`Q2`), `M10.1` is authorized to install `docs/requirements.txt` into gitignored `.pylibs/` if missing locally so `mkdocs build --strict` can run without altering global Python packages. `M10.2` runs `mkdocs build --strict`, `git diff --check`, `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go build ./...` and `go vet ./...` in root and `hcl/`, and required whole-unit closure gates before the whole review.
- **Class R cutover & live verification (`M10.3`–`M10.4`):** Uncounted local diagnostic loop is local `mkdocs build --strict` and built-HTML/sitemap inspection (`site/`). Counted Class R steps require explicit human authorization before dispatch and follow the [verification-attempt gate](#verification-attempt-gate): `M10.3` executes OpenUdon org domain verification, Cloudflare DNS-only CNAME creation, `git push` to `main` (triggering `deploy-docs.yml`), and Pages custom-domain binding + HTTPS enforcement; `M10.4` verifies live HTTPS, root/deep links, navigation, search, and `openudon.github.io/uws/` redirects.

```yaml
AUTHORIZATION_REQUIREMENTS:
  git.commit:
    via: goal-policy
    executor: assigned-agent
  cli.local:
    via: goal-policy
    executor: assigned-agent
    scope:
      repository: /home/peter/Workspace/uws
      task: declared-implementation-and-verification
  git.push:
    via: explicit
    executor: coordinator
    scope:
      repository: /home/peter/Workspace/uws
      remote: git@github.com-tabilet:OpenUdon/uws.git
      ref: refs/heads/main
      mode: fast-forward
  external.live:
    via: explicit
    executor: coordinator
    scope:
      cloudflare_dns: "Add exact DNS-only CNAME uws.kinet.com -> openudon.github.io (and org verification TXT if required); preserve *.kinet.com and all other records"
      github_org: "Verify uws.kinet.com in OpenUdon organization"
      github_pages: "Bind uws.kinet.com and enforce HTTPS in OpenUdon/uws Pages settings"
      live_https_verify: "Verify HTTPS, root/deep links, navigation, search, and old-URL redirects on https://uws.kinet.com/ and https://openudon.github.io/uws/"
```

**Tasks/review.** [status-M10.md](status-M10.md), 4 pending rows, review `0/10`.
````

## Status record

````markdown
# M10 — Docs Custom Hostname Cutover

**Stage/owner:** Implicit single stage; UWS (`M` lane).
**Planning approval:** Owner-approved requested-change proposal on 2026-11-27 (`approve as recommended`). Planning only; no execution, commit, push, DNS, Pages, or deployment authority is active.
**State:** Approved planning; 4 pending rows; review `0/10` not started.
**Specification:** [milestone.md](milestone.md#m10---docs-custom-hostname-cutover)
**Dependencies:** none
**Authorization:** See [`AUTHORIZATION_REQUIREMENTS`](milestone.md#m10---docs-custom-hostname-cutover). External actions (`git.push`, Cloudflare DNS, OpenUdon org verification, `OpenUdon/uws` Pages settings, and live HTTPS checks) require separate explicit human authorization before execution.

## Status rules

Verification follows [test-policy.md](test-policy.md) and the row checks and
required gates in [tech-stack.md](tech-stack.md#verification-commands).

A row whose acceptance depends on a class R check, or on an explicit grant
budget, records its attempt count here under the
[verification-attempt gate](milestone.md#verification-attempt-gate). A class O
gate under the [test policy](test-policy.md) records the command, the full source
revision plus a saved diff/hash for uncommitted work (and artifact identity when
one is qualified), PASS or FAIL, the elapsed wall-clock time and one log link in
ignored scratch; a reused result says its inputs are unchanged and keeps its
original time. A row's focused verification is recorded the same way, and says
so when its result came from the toolchain's cache. A row that fixes a carried
review finding says "fixes FND-nn" in its notes (see
[Open review findings](milestone.md#open-review-findings)). Task and milestone
reviews follow the [review procedure](milestone.md#milestone-review-procedure)
and the project 10-iteration ceiling; preserve existing counters and reviewed
state.

For interactive Goal/Next, persist [required gate recovery](milestone.md#required-gate-recovery)
state beside review counters, before dispatch, using this checkpoint shape
(replace placeholders; keep one entry per gate/key/waiter, not a dated log):

```text
Review iterations: <consumed>/<effective limit>; approval: <source>
REVIEW_MAX_GATE_ITERATIONS: <effective positive integer; default 3>; approval: <source>
Gate: <milestone + command + cwd + variant + required scope>
Gate keys: <package-qualified test or stable failure ID>: charged <n>, remaining <n>
Gate runs: <per run: failing keys and their signatures>
Gate chain: <distinct signatures since last clean pass>; ceiling: <effective limit; default 3>
Gate chain approval: <source for any explicit extension; preserve seen keys>
Gate assessment: <read-only reviewer findings and proposed correction; none charged>
Gate recovery proposal: <diagnosis/evidence, exact edits, usage, proposed limits/remaining attempts, risks/permissions>
Gate recovery approval: <pending question or actual human approval source and old/new limits>
Gate attempt: <ID>; state: <started|PASS|FAIL|interrupted>; known key: <key or unknown>
Gate inputs/evidence: <full HEAD + saved diff/hash, result log, elapsed time>
Diagnostics: <finding/key>: <0..2 since the last charged attempt>; none charge an attempt
Waiter: <stable file/symbol identity>; original T: <value>; current: <value>
Waiter doublings: <0..3>; ceiling: <8T or stricter approved value>
Waiter prior evidence: <recovered active/retired status links and stable identity/aliases>
Waiter maintained reference: <entry in tech-stack.md Test waiter ceiling references>
Waiter evidence: <measured completion, independent assessment, approval source>
Waiter exact edits: <old -> new per charged attempt; whole-review brief link>
Updated expectations: <test/fixture; cited spec or repair line; whole-review brief link>
Runner timeout: <old -> new, once per gate; progress evidence; hard limit>
```

A clean complete gate pass resets gate keys and chain state, never waiter
ceilings or original values. Preserve evidence and interrupted reservations;
compaction, resume and repairs never reset counters. Every resume summary shows
this state beside review counters. Exhaustion leaves affected work `[!]` pending
a concrete recovery proposal and renewed human approval; retain the active,
incomplete goal and resume its checkpoint after approval, preserving usage.
Routine focused checks and Python API paths
do not acquire these interactive counters.

After the milestone's review, consolidation, and downstream reconciliation
pass, follow [the retirement procedure](milestone.md#long-term-memory-and-retirement).
Preserve this complete document and the full milestone specification in its
retired record; earlier rows, notes, and original path context must survive.
Retirement follows the governing commit policy and never changes the task
markers or permits reuse of this milestone ID.

## Tasks

| Item | State | Notes |
|---|---|---|
| M10.1 — Readiness probe: inspect DNS, org/Pages state, and local strict-build toolchain | `[+]` | Verified at `325c3411b95db561e255ff0944407ac08150f23a`: `dig uws.kinet.com +noall +answer` returns `104.21.67.207` and `172.67.180.152` (no exact CNAME yet); `gh api repos/OpenUdon/uws/pages` shows `status: "built"`, `cname: null`, `source: gh-pages /`, `https_enforced: true` (`gh` account `tabilet` has `gist, read:org, repo` scopes; org domain verification and Cloudflare DNS require external authority at M10.3). Installed `docs/requirements.txt` (`mkdocs-material==9.7.7`, `mkdocs==1.6.1`) into gitignored `.pylibs/` per 2026-11-27 owner approval; `PYTHONPATH=.pylibs python3 -m mkdocs build --strict` PASS in 0.69s (log: [m10-1-mkdocs.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-1-mkdocs.log)). |
| M10.2 — Update `mkdocs.yml`, `docs/CNAME`, `README.md`, and `tech-stack.md` (Class O) | `[+]` | Updated `mkdocs.yml` (`site_url: https://uws.kinet.com/`), created `docs/CNAME` (`uws.kinet.com`), updated `README.md` docs-site link, and updated `tech-stack.md` (`## Documentation`). Verified at `17468547c3a1d46db5c9b1f3ef0eaa9a3f967106` + diff `0007ffb7207c09af83cbe8848aaec3b634bd6582ecbe130e38fb0e3fdec91ba5` ([m10-2.diff](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-2.diff)): `PYTHONPATH=.pylibs python3 -m mkdocs build --strict` PASS (1.56s, [m10-2-mkdocs.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-2-mkdocs.log); `site/CNAME` = `uws.kinet.com`, canonical = `https://uws.kinet.com/`, 37 sitemap URLs, 0 `openudon.github.io` URLs); `git diff --check` PASS; root `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go build ./... && go vet ./... && go test -count=1 ./schemas` PASS (2.23s; `./schemas` 0.557s). Note: separate `hcl/` module failed `GOPROXY=off` build (`github.com/OpenUdon/uws v0.0.0-20261006181058-6a267306032e` not in local module cache; [m10-2-go.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-2-go.log)) — surface for closure gate resolution. |
| M10.3 — Execute org verification, Cloudflare DNS CNAME, `main` push/deploy, and Pages HTTPS cutover (Class R) | `[+]` | Owner executed external cutover (attempt 1/3). Verified at `9b086485b14e55958ad9335823c2ee6fd80c1bea` (`origin/gh-pages` `c27a2e5954f43f139e8c66b75da85aab89c768aa`): `dig uws.kinet.com +noall +answer` resolves `CNAME openudon.github.io.` (`185.199.108–111.153`), and `dig wildcard-probe.kinet.com +noall +answer` confirms `*.kinet.com` A records remain intact (`104.21.67.207`, `172.67.180.152`; [m10-3-wildcard.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-3-wildcard.log)); `Deploy docs`, `pages-build-deployment`, and `test` CI runs passed; `gh api repos/OpenUdon/uws/pages` confirms `status: "built"`, `cname: "uws.kinet.com"`, `html_url: "https://uws.kinet.com/"`, `protected_domain_state: "verified"`, `https_certificate.state: "approved"` (`expires_at: "2027-02-25"`), and `https_enforced: true`. |
| M10.4 — Verify live HTTPS, root/deep links, navigation, search, and old-URL redirects (Class R) | `[+]` | Verified live at `9b086485b14e55958ad9335823c2ee6fd80c1bea` / `origin/gh-pages` `c27a2e5954f43f139e8c66b75da85aab89c768aa` (Class R attempt 2/3, 3.26s; [m10-4-live.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-4-live.log); attempt 1/3 failed on an inline script `"Apache"` substring matching the UWS `"Apache 2.0"` footer, corrected in-script and passed on attempt 2/3): `http://uws.kinet.com/` -> `301 https://uws.kinet.com/`; `https://uws.kinet.com/` -> `200` (45,923 B, Udon Workflow Specification, canonical URL, nav links); deep links (`/workflow-authoring/`, `/01-OpenAPI-Operation-Binding/`, `/hcl-presentation/`, `/big-fixture/`, `/CNAME`, `/sitemap.xml`) -> `200` with `https://uws.kinet.com/` canonicals and 0 `openudon.github.io` URLs in sitemap; `/search/search_index.json` -> `200` (248 docs); `https://openudon.github.io/uws/` -> `301` -> `200 https://uws.kinet.com/`, `https://openudon.github.io/uws/01-OpenAPI-Operation-Binding/` -> `301` https://uws.kinet.com/01-OpenAPI-Operation-Binding/, `http://openudon.github.io/uws/` -> `301 https://uws.kinet.com/`. Updated `tech-stack.md` (`## Documentation`); `architecture.md` remains accurate. |

## Closure gates

Recorded at `ba52786b7511fe999ff03e8e639452bc08cf2208` (inputs to `go build`/`go vet`/`go test`/`mkdocs` are unchanged by edits to `status-M10.md` alone):

- `PYTHONPATH=.pylibs python3 -m mkdocs build --strict`: `ba52786b7511fe999ff03e8e639452bc08cf2208` — **PASS**, 1.572s ([m10-gate-mkdocs.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-gate-mkdocs.log)).
- `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go build ./...` (root): `ba52786b7511fe999ff03e8e639452bc08cf2208` — **PASS**, 0.326s ([m10-gate-build-vet.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-gate-build-vet.log)).
- `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go vet ./...` (root): `ba52786b7511fe999ff03e8e639452bc08cf2208` — **PASS**, 0.587s ([m10-gate-build-vet.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-gate-build-vet.log)).
- `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go test -count=1 ./...` (root): `ba52786b7511fe999ff03e8e639452bc08cf2208` — **PASS**, 6.341s combined wrapper / all 12 packages ok ([m10-gate-go.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-gate-go.log)).
- `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go test -race -count=1 ./...` (root): `ba52786b7511fe999ff03e8e639452bc08cf2208` — **PASS**, 45.058s ([m10-gate-race.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-gate-race.log)).
- `git diff --check`: `ba52786b7511fe999ff03e8e639452bc08cf2208` (and rechecked on working tree) — **PASS**, 0.008s ([m10-gate-build-vet.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-gate-build-vet.log)).
- `hcl/` module (`GOWORK=off GOPROXY=off GOTOOLCHAIN=local go build ./...`): original local check at `17468547c3a1d46db5c9b1f3ef0eaa9a3f967106` + diff `0007ffb7207c09af83cbe8848aaec3b634bd6582ecbe130e38fb0e3fdec91ba5` — **FAIL** (missing cached `github.com/OpenUdon/uws v0.0.0-20261006181058-6a267306032e` under `GOPROXY=off`; preserved in [m10-2-go.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-2-go.log)).
  - **Approved gate replacement (human approval `#1`, 2026-11-27):** For docs-only `M10` (no Go or `hcl/` files modified), local `hcl/` `GOPROXY=off` gates are replaced by GitHub Actions CI run `46023579404` `hcl` job (`GOWORK=off go test ./...`, `go test -race ./...`, `go vet ./...`) — **PASS** on `9b086485b14e55958ad9335823c2ee6fd80c1bea` (inputs to `hcl/` unchanged at `ba52786b7511fe999ff03e8e639452bc08cf2208`).

## Review

Review gate iterations: 2

- **Iteration 1 (`2026-11-27T15:24:45Z`–`2026-11-27T15:28:05Z`, reviewed `ba52786b7511fe999ff03e8e639452bc08cf2208`):** Independent read-only review found `F-01` (P1, blocking: unrecorded closure gates, missing `go build`/`go vet`/`git diff --check` logs at `ba52786b...`, and unrecorded human-approved Rule 7 `hcl/` gate replacement), `F-02` (Lower: M10.4 Class R attempt count `1/3` vs `2/3` and log detail), and `F-03` (Lower: missing post-cutover `*.kinet.com` wildcard DNS query). All three fixed before Iteration 2.
- **Iteration 2 (`2026-11-27T15:28:40Z`–`2026-11-27T15:30:27Z`, narrowed scope on `ba52786b7511fe999ff03e8e639452bc08cf2208` + saved diff `b86ce143a22173b19e19c87d1f9f91b1f7c9258f5c689b70ad0d13523eb76d8b`):** Independent read-only review **PASS** — `F-01`, `F-02`, and `F-03` verified fixed; zero blocking, P2, or Lower findings.

Task reviews: complete for M10.1–M10.4. Whole-milestone review: 2/10, passed. Follow the package's existing persisted review and closure procedure; planning markers and local builds do not establish live acceptance.
````
