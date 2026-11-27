# M11 — Documentation Currency and Post-1.8 Coverage Refresh

**Stage/owner:** Implicit single stage; UWS (`M` lane).
**Review intake:** `UWS Docs Site Review — v1.8 to v1.13.0 Coverage & Currency` (2026-11-27; source priority `not supplied`; stated baseline and revalidation `6d049a0c2909b3b0c956e379083c4e3ae5bfaefb`, clean working tree; owner-approved reconciliation on 2026-11-27). Confirmed P2 findings `F01`–`F04`; `F05` (Lower) deferred to Candidate Directions. Ordinary review intake, not an active closing review-fix iteration.
**State:** Approved planning; 4 pending rows; review `0/10` not started.
**Specification:** [milestone.md](milestone.md#m11---documentation-currency-and-post-18-coverage-refresh)
**Dependencies:** none
**Authorization:** Planning baseline `0423304d30cc499a22422f1ffc73da0f0874f499` (clean; also captured as `M11` integrated closure baseline). Interactive goal run confirmed (`commit and remediate #2`, 2026-11-27): `COMMIT_POLICY: task`, `EXTERNAL_MUTATIONS: none`, `cli.local` and `git.commit` via `goal-policy`; `hcl/` module cache populated (`HCL_OFFLINE_OK`).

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
| M11.1 — Refresh stale version claims, `1.13.0` links, and mid-milestone phrasing (`F01`, `F02`) | `[+]` | `UWS Docs Site Review` (`2026-11-27`; source priority `not supplied`; local P2; revalidated at `6d049a0c2909b3b0c956e379083c4e3ae5bfaefb`, clean). Refreshed stale current-version claims (`1.12`/`1.9`) and `versions/1.12.0.md` links across `docs/01`–`03`, `06`–`07`, `09`, `content-trust.md`, `expression-reference.md`, and `future-source-profiles.md`; replaced stale M08/C08/C09 in-flight wording in `10-Interchange-Formats.md`, `expression-reference.md`, and `binding-reference.md`; added M09 bounded lexer/depth-100 summary in `hcl-presentation.md`. Verified at `0423304d30cc499a22422f1ffc73da0f0874f499` + diff `b5b31f578ccdb270dbf4efff73b7dcf3e092deacc152a53c2825531ab84e9b48` ([m11-1.diff](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-1.diff)): `PYTHONPATH=.pylibs python3 -m mkdocs build --strict` PASS (4.01s, [m11-1-mkdocs.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-1-mkdocs.log)), `git diff --check` PASS, root + `hcl/` `go build ./... && go vet ./...` PASS (3.60s, [m11-1-go.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-1-go.log)), and targeted stale-claim grep clean (`STALE_GREP_CLEAN`). |
| M11.2 — Add `1.12` `effect`/`pending` and `1.10`–`1.13` authoring examples (`F03`) | `[+]` | `UWS Docs Site Review` (`2026-11-27`; source priority `not supplied`; local P2; revalidated at `6d049a0c2909b3b0c956e379083c4e3ae5bfaefb`, clean). Documented operation `effect` in `docs/01-OpenAPI-Operation-Binding.md` and `pending` step contracts in `docs/02-Six-Structural-Constructs.md`; refreshed `docs/workflow-authoring.md` Quick Start and checklists to cover `1.10`–`1.13` (`effect`, `pending`, `$response.body.<path>`, `$batchIndex`, sibling failure cancellation, and verified HCL presentation note). Verified at `7a3d9f2dafe27af83db7a707b1533a8834e12a22` + diff `f70eede3366f34275aff23883a64b38b0589fcf0392ab97c92936de61f34586a` ([m11-2.diff](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-2.diff)): `PYTHONPATH=.pylibs python3 -m mkdocs build --strict` PASS (1.46s, [m11-2-mkdocs.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-2-mkdocs.log)), `git diff --check` PASS, and root + `hcl/` `go build ./... && go vet ./...` PASS (1.60s, [m11-2-go.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-2-go.log)). |
| M11.3 — Add Browser `1.5`–`1.10` & Auth `1.1` authoring guide and align `index.md`/`mkdocs.yml` (`F04`) | `[+]` | `UWS Docs Site Review` (`2026-11-27`; source priority `not supplied`; local P2; revalidated at `6d049a0c2909b3b0c956e379083c4e3ae5bfaefb`, clean). Created `docs/browser-profiles.md` covering Browser Capability Profiles (`1.5`–`1.10`) and Browser Authentication (`1.1`); updated `mkdocs.yml` `nav` (`Browser Capability Profiles: browser-profiles.md`, retaining `browser-capability-goal.md` under Reference); aligned `docs/index.md` Reference/Start Authoring links (`browser-authentication.1.1`, `hcl-presentation.md`, `expression-reference.md`, `binding-reference.md`). Verified at `752c4f64e761c00e5f65a5799bb710df68e8290b` + diff `ce2be246a90de245ef3bf05d693b85d590bc8112cd3cd8682377677030923de6` ([m11-3.diff](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-3.diff)): `PYTHONPATH=.pylibs python3 -m mkdocs build --strict` PASS (1.55s, [m11-3-mkdocs.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-3-mkdocs.log); `site/browser-profiles/index.html` and sitemap built), `git diff --check` PASS, and root + `hcl/` `go build ./... && go vet ./...` PASS (1.40s, [m11-3-go.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-3-go.log)). |
| M11.4 — Audit docs links/examples and run required verification (`F01`–`F04`) | `[+]` | Verified at `98b6eb217fc15b9b9dfaa8d9f806b8b1bf12f412`: docs audit PASS (`38` docs, `23` repo blob targets, `0` stale claims, `0` missing relative/blob links; [m11-4-audit.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-audit.log)); `PYTHONPATH=.pylibs python3 -m mkdocs build --strict` PASS (1.415s, [m11-4-mkdocs.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-mkdocs.log)); `git diff --check` PASS (0.007s, [m11-4-build-vet.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-build-vet.log)); root `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go build ./...` PASS (0.318s), `go vet ./...` PASS (0.642s), `go test -count=1 ./...` PASS (4.932s combined / 12 testable packages ok, [m11-4-root-go.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-root-go.log)), `go test -race -count=1 ./...` PASS (11.515s, [m11-4-root-race.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-root-race.log)); `hcl/` `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go build ./...` PASS (0.126s), `go vet ./...` PASS (0.229s), `go test -count=1 ./...` PASS (1.757s combined, [m11-4-hcl-go.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-hcl-go.log)), `go test -race -count=1 ./...` PASS (8.353s, [m11-4-hcl-race.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-hcl-race.log)). |

## Closure gates

Inputs to root Go and `hcl/` Go are unchanged after `98b6eb217fc15b9b9dfaa8d9f806b8b1bf12f412` (subsequent edits touch only `docs/browser-profiles.md`, `docs/index.md`, and `tabilet/memory-bank/status-M11.md`, none of which are read by root Go or `hcl/` Go builds/tests). Inputs to `mkdocs` changed in `docs/browser-profiles.md` and `docs/index.md` for Iteration 1 fixes and were re-verified:

- `PYTHONPATH=.pylibs python3 -m mkdocs build --strict`: `e5e85dce42422d13328a400a94b8f14664160712` + docs diff `311009da30fc747fbbfb14d72675184fd0db2db223a702f7a276588a813e1869` ([m11-iter1-fix-docs.diff](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-iter1-fix-docs.diff)) — **PASS**, 1.858s ([m11-iter1-fix-mkdocs.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-iter1-fix-mkdocs.log)).
- `schemas.ValidateBrowserSourceProfile` (`docs/browser-profiles.md` `uws.browser.1.10` YAML block via `check_profile.go`): `e5e85dce42422d13328a400a94b8f14664160712` + docs diff `311009da30fc747fbbfb14d72675184fd0db2db223a702f7a276588a813e1869` — **PASS** (`block 0 (uws.browser.1.10): VALID`).
- Root `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go build ./...`: `98b6eb217fc15b9b9dfaa8d9f806b8b1bf12f412` (inputs unchanged) — **PASS**, 0.318s ([m11-4-build-vet.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-build-vet.log)).
- Root `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go vet ./...`: `98b6eb217fc15b9b9dfaa8d9f806b8b1bf12f412` (inputs unchanged) — **PASS**, 0.642s ([m11-4-build-vet.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-build-vet.log)).
- Root `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go test -count=1 ./...`: `98b6eb217fc15b9b9dfaa8d9f806b8b1bf12f412` (inputs unchanged) — **PASS**, 4.932s wrapper / 12 testable packages ok ([m11-4-root-go.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-root-go.log)).
- Root `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go test -race -count=1 ./...`: `98b6eb217fc15b9b9dfaa8d9f806b8b1bf12f412` (inputs unchanged) — **PASS**, 11.515s ([m11-4-root-race.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-root-race.log)).
- `hcl/` `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go build ./...`: `98b6eb217fc15b9b9dfaa8d9f806b8b1bf12f412` (inputs unchanged) — **PASS**, 0.126s ([m11-4-build-vet.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-build-vet.log)).
- `hcl/` `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go vet ./...`: `98b6eb217fc15b9b9dfaa8d9f806b8b1bf12f412` (inputs unchanged) — **PASS**, 0.229s ([m11-4-build-vet.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-build-vet.log)).
- `hcl/` `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go test -count=1 ./...`: `98b6eb217fc15b9b9dfaa8d9f806b8b1bf12f412` (inputs unchanged) — **PASS**, 1.757s wrapper / `hcl` ok ([m11-4-hcl-go.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-hcl-go.log)).
- `hcl/` `GOWORK=off GOPROXY=off GOTOOLCHAIN=local go test -race -count=1 ./...`: `98b6eb217fc15b9b9dfaa8d9f806b8b1bf12f412` (inputs unchanged) — **PASS**, 8.353s ([m11-4-hcl-race.log](file:///home/peter/.gemini/antigravity-cli/brain/c896a815-30f6-417a-9909-ea8bca0eddec/scratch/m11-4-hcl-race.log)).
- `git diff --check`: `e5e85dce42422d13328a400a94b8f14664160712` + working tree (re-checked after final edits before Iteration 1 fix commit) — **PASS**, 0.007s.

## Review

Review gate iterations: 1

- **Iteration 1 (started `2026-11-27T16:01:30Z`, ended `2026-11-27T16:06:55Z` at `e5e85dce42422d13328a400a94b8f14664160712`):** Whole-milestone and integrated closure review of `0423304d30cc499a22422f1ffc73da0f0874f499..e5e85dce42422d13328a400a94b8f14664160712` via read-only subagent `ab776281-a2fe-4577-afa9-1f0533d9b102`.
  - **Findings:** `0` `P1`; `1` `P2` (schema-invalid `Minimal uws.browser.1.10 Example` in `docs/browser-profiles.md`: `role: main`, `method: css`, missing `type: integer`, `fallbackReason`, `validation`) — **fixed** (`role: region`, `source: css`, `type: integer`, `fallbackReason: no_a11y_region`, `validation: { type: integer, minimum: 0 }`) and validated with `schemas.ValidateBrowserSourceProfile`; `3` `Lower` (`docs/index.md` minimal example `"uws": "1.12.0"` -> updated to `"1.13.0"`; `docs/browser-profiles.md` `loginStateRequired` phrasing -> clarified as optional; `git diff --check` revision note -> refreshed).
  - **Integrated closure lenses (`M11` alone):** (1) Recoverability/discoverability — product non-applicable (docs-only `M11`), ledger verified; (2) Persistence/crash boundaries — non-applicable (no state/persistence changes, tests/race pass); (3) Earlier format compatibility — non-applicable (`versions/**`, `schemas/**`, Go, `hcl/` untouched; doc defaults accurate); (4) Unrelated-item isolation — non-applicable (`mkdocs build --strict` builds unrelated/historical pages cleanly); (5) In-flight task protection — non-applicable (single-owner serial docs milestone).

Task reviews: complete for M11.1–M11.4. Whole-milestone review: 1/10, fixes applied for Iteration 2 re-review. Follow the package's existing persisted review and closure procedure; planning markers and local builds do not establish implementation acceptance.
