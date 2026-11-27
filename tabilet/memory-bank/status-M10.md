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
| M10.3 — Execute org verification, Cloudflare DNS CNAME, `main` push/deploy, and Pages HTTPS cutover (Class R) | `[+]` | Owner executed external cutover (attempt 1/3). Verified at `9b086485b14e55958ad9335823c2ee6fd80c1bea` (`origin/gh-pages` `c27a2e5954f43f139e8c66b75da85aab89c768aa`): `dig uws.kinet.com +noall +answer` resolves `CNAME openudon.github.io.` (`185.199.108–111.153`); `Deploy docs`, `pages-build-deployment`, and `test` CI runs passed; `gh api repos/OpenUdon/uws/pages` confirms `status: "built"`, `cname: "uws.kinet.com"`, `html_url: "https://uws.kinet.com/"`, `protected_domain_state: "verified"`, `https_certificate.state: "approved"` (`expires_at: "2027-02-25"`), and `https_enforced: true`. |
| M10.4 — Verify live HTTPS, root/deep links, navigation, search, and old-URL redirects (Class R) | `[+]` | Verified live at `9b086485b14e55958ad9335823c2ee6fd80c1bea` / `origin/gh-pages` `c27a2e5954f43f139e8c66b75da85aab89c768aa` (Class R attempt 1/3, 3.26s; [m10-4-live.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m10-4-live.log); initial probe had a script substring mismatch on the UWS `"Apache 2.0"` footer, corrected in-script): `http://uws.kinet.com/` -> `301 https://uws.kinet.com/`; `https://uws.kinet.com/` -> `200` (45,923 B, Udon Workflow Specification, canonical URL, nav links); deep links (`/workflow-authoring/`, `/01-OpenAPI-Operation-Binding/`, `/hcl-presentation/`, `/big-fixture/`, `/CNAME`, `/sitemap.xml`) -> `200` with `https://uws.kinet.com/` canonicals and 0 `openudon.github.io` URLs in sitemap; `/search/search_index.json` -> `200` (248 docs); `https://openudon.github.io/uws/` -> `301` -> `200 https://uws.kinet.com/`, `https://openudon.github.io/uws/01-OpenAPI-Operation-Binding/` -> `301 https://uws.kinet.com/01-OpenAPI-Operation-Binding/`, `http://openudon.github.io/uws/` -> `301 https://uws.kinet.com/`. Updated `tech-stack.md` (`## Documentation`); `architecture.md` remains accurate. |

## Review

Review gate iterations: 0

Task reviews: not started. Whole-milestone review: 0/10, not started. Follow the package's existing persisted review and closure procedure; planning markers and local builds do not establish live acceptance.
