# C13 — Versioned HCL-input retirement and replacement projection

**Stage/owner:** STG-13; UWS.
**Planning approval:** Owner-approved full rescope on 2026-10-25 (approval: “I aapaprove”), following the earlier whole-stage approval. Planning only; no execution, commit or grant activation.
**State:** Withdrawn; every untouched row is `[X]`; no work delivered. Review 0/10 remains unchanged.
**Specification:** [milestone.md](milestone.md#stg13-c13).
**Original dependencies (withdrawn; no active edges):** [Kinet:M60](../../../kinet/tabilet/memory-bank/status-M60.md)
**Source baseline:** `84cd33a5b8db14e88b3e4dd93dcc1cb0fe83e958`; existing dirty planning/history was inspected and preserved. Reconcile live source and exact accepted producers before implementation.
**Ownership:** Withdrawn; no executable task owner. Original serial ownership and task boundaries are historical.
**Authorization:** None from this withdrawn record. Original requirements are retained only as historical text in the specification; no old or proposed publication grant transfers.

**Lineage:** Fresh successor to withdrawn UWS:C11, under Kinet STG-13; no old inventory/deployment triggers or publication grants are reactivated.

**Withdrawal disposition:** Withdrawn by the owner-approved 2026-10-25 rescope: retain supported HCL in Ramen/Udon and the supporting UWS codecs. This obligation is undelivered, not accepted. HCL removal and legacy-wrapper retirement move to separate unnumbered Candidate Directions; no replacement is scheduled and no active milestone depends on this row.

**Review provenance.** Kinet Stage 13 plan review (`kinet-stage13.md`), 2026-10-25; source commit baseline not supplied. H2/H3 (High/local P1): current Ramen/Udon readers and writers depend on UWS HCL. The owner selected preservation. Original task wording and review counters are retained below.

## Status rules

Verification follows [test-policy.md](test-policy.md) and the row checks and
required gates in [tech-stack.md](tech-stack.md#verification-commands).

A row whose acceptance depends on a class R check, or on an explicit grant
budget, records its attempt count here under the
[verification-attempt gate](milestone.md#verification-attempt-gate). A class O
gate under the [test policy](test-policy.md) records the command, the full source
revision plus a saved diff/hash for uncommitted work (and artifact identity when
one is qualified), PASS or FAIL, the elapsed wall-clock time and one log link in ignored scratch; a reused
result says its inputs are unchanged and keeps its original time. A row's focused verification is recorded
the same way, and says so when its result came from the toolchain's cache.
A row that fixes a carried review finding says "fixes FND-nn" in its notes (see
[Open review findings](milestone.md#open-review-findings)). Task and milestone
reviews follow the [review procedure](milestone.md#milestone-review-procedure)
and the project 10-iteration ceiling; preserve existing counters and reviewed
state. This preamble changes no withdrawn disposition or task authority.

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

## Tasks

| Item | State | Notes |
|---|---|---|
| C13.1 — Freeze versioned retirement and migration contract | `[X]` | Use accepted Kinet:M60 readiness, identify all public HCL/wrapper entry points and choose the next compatible version boundary from current source. Add fresh migration/refusal fixtures while preserving published baselines. **Withdrawal:** Withdrawn by the owner-approved 2026-10-25 rescope: retain supported HCL in Ramen/Udon and the supporting UWS codecs. This obligation is undelivered, not accepted. HCL removal and legacy-wrapper retirement move to separate unnumbered Candidate Directions; no replacement is scheduled and no active milestone depends on this row. |
| C13.2 — Add bounded JSON/YAML canonical projection | `[X]` | Provide the replacement complete-value comparison API with cancellation/resource bounds and exact numeric/extension preservation. Establish separate presentation-module adaptation before removing its old import dependency. **Withdrawal:** Withdrawn by the owner-approved 2026-10-25 rescope: retain supported HCL in Ramen/Udon and the supporting UWS codecs. This obligation is undelivered, not accepted. HCL removal and legacy-wrapper retirement move to separate unnumbered Candidate Directions; no replacement is scheduled and no active milestone depends on this row. |
| C13.3 — Remove core HCL input and legacy wrappers | `[X]` | Retire UWS HCL parsing and deprecated expression wrappers in the new version, with clear errors and migration guidance. Preserve JSON/YAML, old files and independent Render/Verify behavior. **Withdrawal:** Withdrawn by the owner-approved 2026-10-25 rescope: retain supported HCL in Ramen/Udon and the supporting UWS codecs. This obligation is undelivered, not accepted. HCL removal and legacy-wrapper retirement move to separate unnumbered Candidate Directions; no replacement is scheduled and no active milestone depends on this row. |
| C13.4 — Qualify separate closures and publish handoff | `[X]` | Prove root and presentation dependency/compiled closures separately; run focused/full required checks and review. Prepare authorized exact publication for APItools/Udon/OpenUdon/Browsertools/Ramen/Kinet; local tests do not prove consumer adoption. **Withdrawal:** Withdrawn by the owner-approved 2026-10-25 rescope: retain supported HCL in Ramen/Udon and the supporting UWS codecs. This obligation is undelivered, not accepted. HCL removal and legacy-wrapper retirement move to separate unnumbered Candidate Directions; no replacement is scheduled and no active milestone depends on this row. |

## Original acceptance and verification — withdrawn, undelivered

A separately versioned UWS compatibility change removes UWS HCL input and deprecated expression wrappers, retaining JSON/YAML and an independent HCL presentation module.

- Compatibility/version choice follows the current published implementation and UWS retirement rules; frozen versions, schemas and old fixtures remain immutable.
- UWS core no longer accepts HCL or legacy wrappers and has no HCL module/compiled dependency. Bounded context-aware JSON/YAML projection replaces hcl.Import for complete-value comparison.
- Preserve large integers, decimal/exponent spelling, signed zero and extension fields. HCL display remains separate; no global HCL-free claim covers native executors or Terraform.

Original planned verification (not scheduled or performed): Focused JSON/YAML ingestion/refusal and complete-value projection tests, numeric lexemes/extensions, separate HCL Render/Verify tests, standalone root and hcl-module tests/vet plus module/compiled-dependency inspection. All evidence is pending. Preserve existing package limits. Use disposable fixtures/fake providers; identify executed, mocked, compile-only and deferred proof separately.

## Review

Review gate iterations: 0

Task reviews: not started; withdrawal is not acceptance. Whole-milestone review: 0/10, not started. Follow the package's existing persisted review and closure procedure; planning, terminal rows and successful builds do not establish acceptance.
