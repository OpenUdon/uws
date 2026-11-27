# M11 — Documentation Currency and Post-1.8 Coverage Refresh

**Stage/owner:** Implicit single stage; UWS (`M` lane).
**Review intake:** `UWS Docs Site Review — v1.8 to v1.13.0 Coverage & Currency` (2026-11-27; source priority `not supplied`; stated baseline and revalidation `6d049a0c2909b3b0c956e379083c4e3ae5bfaefb`, clean working tree; owner-approved reconciliation on 2026-11-27). Confirmed P2 findings `F01`–`F04`; `F05` (Lower) deferred to Candidate Directions. Ordinary review intake, not an active closing review-fix iteration.
**State:** Approved planning; 4 pending rows; review `0/10` not started.
**Specification:** [milestone.md](milestone.md#m11---documentation-currency-and-post-18-coverage-refresh)
**Dependencies:** none
**Authorization:** Planning only; see [`AUTHORIZATION_REQUIREMENTS`](milestone.md#m11---documentation-currency-and-post-18-coverage-refresh). No implementation, commit, or push authority is active.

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
| M11.1 — Refresh stale version claims, `1.13.0` links, and mid-milestone phrasing (`F01`, `F02`) | `[ ]` | `UWS Docs Site Review` (`2026-11-27`; source priority `not supplied`; local P2; revalidated at `6d049a0c2909b3b0c956e379083c4e3ae5bfaefb`, clean). Update stale current-version claims (`1.12`/`1.9`/`1.7.0`) and `versions/1.12.0.md` links in `docs/01`–`03`, `06`–`07`, `09`, `content-trust.md`, `expression-reference.md`, and `future-source-profiles.md`; replace stale M08/C08/C09 in-flight wording in `10-Interchange-Formats.md`, `expression-reference.md`, and `binding-reference.md`, and document M09 bounded HCL lexer/depth-100 hardening in `hcl-presentation.md`. |
| M11.2 — Add `1.12` `effect`/`pending` and `1.10`–`1.13` authoring examples (`F03`) | `[ ]` | `UWS Docs Site Review` (`2026-11-27`; source priority `not supplied`; local P2; revalidated at `6d049a0c2909b3b0c956e379083c4e3ae5bfaefb`, clean). Document operation `effect` in `docs/01-OpenAPI-Operation-Binding.md` and `pending` step contracts in `docs/02-Six-Structural-Constructs.md`; update `docs/workflow-authoring.md` Quick Start and checklists to cover `1.10`–`1.13` (`effect`, `pending`, `$response.body.<path>`, `$batchIndex`, sibling failure cancellation, and verified HCL presentation note). |
| M11.3 — Add Browser `1.5`–`1.10` & Auth `1.1` authoring guide and align `index.md`/`mkdocs.yml` (`F04`) | `[ ]` | `UWS Docs Site Review` (`2026-11-27`; source priority `not supplied`; local P2; revalidated at `6d049a0c2909b3b0c956e379083c4e3ae5bfaefb`, clean). Create user-facing Browser Capability Profiles (`1.5`–`1.10`) & Browser Authentication (`1.1`) guide, update `mkdocs.yml` `nav` (retaining `docs/browser-capability-goal.md` as historical B01 reference), and align `docs/index.md` Reference/Start Authoring links (`browser-authentication.1.1`, `hcl-presentation.md`, `expression-reference.md`, `binding-reference.md`) and `tech-stack.md` if needed. |
| M11.4 — Audit docs links/examples and run required verification (`F01`–`F04`) | `[ ]` | Verify all updated `docs/` pages, anchors, and examples against `versions/1.13.0.md`, `versions/browser.1.10.md`, and `versions/browser-authentication.1.1.md`; run targeted stale-claim grep, `PYTHONPATH=.pylibs python3 -m mkdocs build --strict`, `git diff --check`, and Go verification (`tech-stack.md`, noting local `hcl/` cache disposition), then run whole-milestone review (`0/10`) and retire `M11`. |

## Review

Review gate iterations: 0

Task reviews: not started. Whole-milestone review: 0/10, not started. Follow the package's existing persisted review and closure procedure; planning markers and local builds do not establish implementation acceptance.
