## Approved Stage 13 planning — 2026-10-25

The owner approved the revised **8-milestone / 34-pending-task** STG-13 plan after
the Kinet Stage 13 plan review (`kinet-stage13.md`). Owner-approved full rescope on 2026-10-25 (approval: “I aapaprove”), following the earlier whole-stage approval. Planning only; no execution, commit or grant activation.
Seven former cleanup milestones / 24 rows remain withdrawn history; HCL removal
and legacy-wrapper retirement are separate unnumbered candidates.
[Coordinator and acceptance](../../../kinet/docs/stage13.md); [stage overview](../../../kinet/tabilet/stages.md#stg-13).

**Current UWS Stage 13 horizon.** None; this package supplies retained compatible contracts only. One serial execution owner; parallel-safe no. The Kinet launch reference includes only the eight active milestones. This current section governs over earlier dated checkpoints.

Preserve supported Ramen/Udon HCL input/output and supporting UWS codecs;
Ramen remains YAML-first. Stage 12 stays closed. Withdrawn Kinet:M54/M55,
Udon:M54, UWS:C11 and APItools:M86, accepted/retired evidence, all historical
UNKNOWNs and consumed grants remain unchanged. Stage 14 stays unscheduled;
audit stays disabled. No old permission, budget or trigger is reactivated.

| ID | Status file | State | Dependencies |
|---|---|---|---|
| C13 | [status-C13.md](status-C13.md) | Withdrawn; 4 rows `[X]`; undelivered; review 0/10 | None active; original dependencies retained in the withdrawn record. |

<a id="stg13-c13"></a>

### C13 — Versioned HCL-input retirement and replacement projection

**State.** Withdrawn by the owner on 2026-10-25; 4 untouched rows are `[X]`, review 0/10 unchanged. Withdrawn by the owner-approved 2026-10-25 rescope: retain supported HCL in Ramen/Udon and the supporting UWS codecs. This obligation is undelivered, not accepted. HCL removal and legacy-wrapper retirement move to separate unnumbered Candidate Directions; no replacement is scheduled and no active milestone depends on this row.
**Active dependencies/downstream.** None. M61 now owns product integration without this cleanup; it does not deliver the withdrawn removal outcome.
**Disposition and preserved task text.** [status-C13.md](status-C13.md). See the [unnumbered candidates](../../../kinet/tabilet/memory-bank/milestone.md#candidate-directions).

The following original specification is frozen planning history. Its dependency,
verification, execution-policy and authorization declarations are non-effective.

<details>
<summary>Original withdrawn specification (undelivered)</summary>

````text
### C13 — Versioned HCL-input retirement and replacement projection

**Stage/owner.** Kinet STG-13; UWS. **State.** Approved planning; 4 pending rows; review 0/10.
**Depends on.** [Kinet:M60](../../../kinet/tabilet/memory-bank/status-M60.md)
**Downstream.** [APItools:M92](../../../apitools/tabilet/memory-bank/status-M92.md), [Udon:M56](../../../udon/tabilet/memory-bank/status-M56.md), [OpenUdon:P15](../../../openudon/tabilet/memory-bank/status-P15.md), [Browsertools:M35](../../../browsertools/tabilet/memory-bank/status-M35.md), [Ramen:M137](../../../ramen/tabilet/memory-bank/status-M137.md)
**Outcome.** A separately versioned UWS compatibility change removes UWS HCL input and deprecated expression wrappers, retaining JSON/YAML and an independent HCL presentation module.

**Write set.** UWS root public parser/model/compatibility contract, replacement canonical JSON projection, versioned tests/docs and separate hcl presentation adapter only as necessary. Package-local documentation and status follow the owning change. Other repositories have their own owners. **Parallel-safe: no.**

**Lineage.** Fresh successor to withdrawn UWS:C11, under Kinet STG-13; no old inventory/deployment triggers or publication grants are reactivated.

**Acceptance.**

- Compatibility/version choice follows the current published implementation and UWS retirement rules; frozen versions, schemas and old fixtures remain immutable.
- UWS core no longer accepts HCL or legacy wrappers and has no HCL module/compiled dependency. Bounded context-aware JSON/YAML projection replaces hcl.Import for complete-value comparison.
- Preserve large integers, decimal/exponent spelling, signed zero and extension fields. HCL display remains separate; no global HCL-free claim covers native executors or Terraform.

**Verification.** Focused JSON/YAML ingestion/refusal and complete-value projection tests, numeric lexemes/extensions, separate HCL Render/Verify tests, standalone root and hcl-module tests/vet plus module/compiled-dependency inspection. Preserve existing package verification standards, attempt limits and review gates. Use focused checks during coherent changes and required closure checks; reuse valid evidence, rerun affected checks after fixes and distinguish executed, mocked, compile-only and deferred proof. No implementation tests have run under this plan.

**Execution policy.** Future launch proposes workspace-contained local work, task commits, corrective-planning auto and option-ignore. Planning activates no grants. No live model/provider/browser, sudo, SSH, deployment or real user-ledger access is implicit. Substantial necessary discoveries use amendments; external testing-tool repair remains optional. No old budget, authority or historical UNKNOWN is reset.

```yaml
AUTHORIZATION_REQUIREMENTS:
  git.commit:
    via: goal-policy
    executor: coordinator
  cli.local:
    via: goal-policy
    executor: coordinator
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
```

**Task/review owner.** [status-C13.md](status-C13.md) owns the 4 rows and persisted review; [the coordinator](../../../kinet/docs/stage13.md) owns cross-package acceptance and order.
````

</details>

**Owner-approved Stage 12 closure and Phase C deferral — 2026-10-25.** The owner approved the recommendation to defer Phase C and close Stage 12 after required work was accepted. All five untouched conditional units (Kinet:M54/M55, Udon:M54, UWS:C11 and APItools:M86), nineteen rows total, are withdrawn together as `[X]`; none is implemented or accepted by this disposition. Their original IDs, task text, contracts and review counters are retained. Deferred HCL-removal intent belongs to Kinet STG-13 provisional context only, without executable successors. Future work requires a fresh approved plan/IDs and fresh concrete authority; old triggers cannot reactivate withdrawn rows. Original dependency edges below are historical, with no active dependents left in this family. No deployment or inventory is required to close Stage 12. HCL input removal is UNDELIVERED; existing behavior stays. W8M remains the only Stage 12 website qualification target. All accepted evidence, historical UNKNOWNs, counters, denials and disabled audit persist. No execution, publication, inventory or deployment is authorized.

# Milestones

## Approved registration documentation amendment — 2026-10-17

R67 adds required C12 before the existing conditional C11 in dispatch priority.
C12 is accepted/retired after task review1 and whole review1: inert registration governance and capability limits are documented. Humans create accounts in ordinary browsers under Kinet's selected
policy. Existing UWS published execution contracts remain normative and unchanged;
this is no universal ban on other runtimes or promise of automated success.
C12 is local documentation acceptance only: no module adoption, source publication
or pin change is required. Conditional C11 remains pending with its trigger absent.
Audit stays disabled; the earlier dated C10/Stage12 checkpoints retain their
historical context. C12 evidence resolves through the existing history index.


Each milestone section is a review unit: after no `[ ]`, `[~]`, or `[!]` rows
remain in its matching status file, run a deep code review and a milestone
review against the milestone acceptance criteria before moving to the next
milestone. Completed `[+]`, cancelled `[X]`, and closed-historical `[-]` rows are
non-actionable; every `[-]` row must name its accepted successor. Review-driven
fixes should be verified and committed before work starts on the next milestone.
Do not create an extra milestone commit when the review produces no changes.

The review procedure below covers one milestone. To run several in order, with
dependency and downstream reconciliation between them, the memory-bank goal
protocol bundled with the skills is optional; any equivalent works as well.
An optional `tabilet/GOAL.md` addendum narrows it without restating it.

When `tabilet/stages.md` exists, it records stable `STG-` IDs, the current
stage, and provisional later ideas. Give each active milestone specification
its stage ID. An absent stages file means one implicit stage. Stage labels do
not determine task readiness or prove milestone acceptance.

Write each root milestone specification in this file as a level-2 heading,
`## <ID> - [Milestone name]`. The audit index reads no other heading level as a
specification, so a `###` section is not found. Child specifications are
separate files and follow their own rule below.

Each active milestone specification defines scope, acceptance criteria, and
optional boundaries and parallel safety: `Depends on`, `Downstream impacts`,
`Write set`, `Contracts read`, and `Parallel-safe` (defaulting to `no`). A
milestone is parallel-safe only when unordered against other active work, its
write set is disjoint, and its inputs are frozen. Parallel safety never prunes
downstream impact reconciliation.

A milestone introducing a durable non-terminal state lists its legal exits,
authorized actors, supporting interfaces or documented handoffs, and the
disposition when progress cannot continue. Map identified persistence boundaries
and crash windows to recovery tests. Cover each exit's meaningful success and
failure behavior; do not invent a one-test-per-exit correspondence where crash
boundaries differ. Resolve missing required exits during planning.

Distinguish advisory performance targets from required acceptance thresholds.
Record the measured miss separately from correctness results. An
"owner-accepted miss" cites the explicit acceptance change or disposition; it
never relabels the measurement as a pass. "Target kept, further work proposed"
preserves the target, and an unmet required threshold still prevents closure.
Never lower a target silently. These are prose dispositions, not status markers.

## Accepted Stage 12 C10 — 2026-10-09

C10 is accepted/retired after four rows and whole review1. Exact implementation
`f01a2542410c583d0ea909dadd8f17527cc0d27d` is independently public as
`v0.0.0-20261009220914-f01a2542410c`; [publication proof](../../docs/c10-publication.md)
and [history](../docs/history/status-C10.md) retain checksums and all consumer
fixtures. Only conditional C11 remains active in UWS. Consumers adopt exact
accepted publication in their own milestones; current pins/runtime behavior
are unchanged. The human approved the scoped C10 envelope at Kinet launch
SHA256 f7f453d1ca3fe94068475b3f440aea89c5178f054640ac0b4aaa67c18836f75a.
Audit remains disabled; this ledger records evidence, never authority.

## Stage 12 approved planning — 2026-10-09

**Approved reconciliation.** Stage 12 planning review, 2026-10-09; source priority
not supplied. Review baseline/current revalidation `989e3f2c88cac5c0f5a2911dfe04c36a61e43126`,
including uncommitted Stage 12 planning files. F01/F02 are locally P1; F03–F09
are P2 (F03 partially confirmed, all others confirmed). F05/F06/F07 (P2) belong to C11 projection, complete core-codec removal and pre-publication migration fixtures.
Owner status notes retain evidence and lineage. Intake starts no review iteration.
The original coordinator planning baseline had 19 milestones / 84 rows (13/62
required, 6/22 conditional). Current remaining work is in the coordinator. Accepted local Kinet commits satisfy Kinet prerequisites; siblings
require exact acceptance and independently verified publication. Publication
authority requires explicit human approval; planning grants no implementation.

Kinet R65 approved STG-12, browser profiles and legacy cleanup, as planning on
2026-10-09. UWS originally owned two units; only the subsequently withdrawn conditional C11 remained:

C10 is accepted/retired; see [its complete record](../docs/history/status-C10.md).

- **[C11](status-C11.md)** — conditional. Versioned HCL input removal, triggered
  only by a clean, authorized live inventory (Kinet:M54) and an accepted
  Udon:M54.

C10 is accepted; C11 is now withdrawn `[X]` by the 2026-10-25 Stage 12 rescope, with no dispatch. Specifications are in
[Stage 12 browser profiles and legacy cleanup](#stage-12-browser-profiles-and-legacy-cleanup);
the shared contract is the [coordinator](../../../kinet/docs/stage12.md). Planning
grants no implementation, commit, publication or live authority.

**Historical Stage 11 context.** Stage 11 entries below retain their recorded
acceptance and order. Their references to provisional Stage 12 or no remaining
task describe those checkpoints. Current Stage 12 planning is above and in its
owner specifications; consumed Stage 11 grants do not carry forward.

## Stage 12 parallel dispatch policy

Approved Stage 12 parallel execution review, 2026-10-09; source priorities and
separate review baseline not supplied. Revalidation uses this package's unchanged
full baseline recorded above and includes uncommitted planning files. F01/F04
are local P2 workflow prerequisites; F02/F03/F05 are Lower scheduling findings
required by the owner-selected optimization. F03 is partially confirmed and
resolved by the selected early contract freeze; other findings are confirmed
(F05 conditional on existing operational authority). Intake starts no review.

One coordinator controls the integrated ledgers and serialized integration/closure.
The approved future launch uses `STATUS_PRIORITY`, `PARALLELISM: 3`,
`INTEGRATION: local-rebase-ff` and `COMMIT_POLICY: task`; these planning records
launch nothing. At most one live milestone per package and one in-progress row
per isolated lease. The nine eligible milestones are Kinet:A16, UWS:C10,
Browserdriver:M16, Browsertools:M33, OpenUdon:P10, Udon:M53, OpenUdon:A32,
Kinet:M54 and Udon:M54. All others remain sequential. Every dispatch checks
actual closure, publication where required, triggers and bidirectional contract/
write conflicts; priority positions and different repositories alone prove no
safety. Child scopes exclude shared memory, other statuses and launch input.

M51 freezes native-owner-reviewed report/host interfaces and conformance fixtures
before producers begin. P10 and Udon:M53 then implement independently; Udon
has no OpenUdon import. Their former sequencing/impact edge is replaced by
sibling compatibility verification at M56/M52, with both true producer inputs
retained. A32 and authorized Kinet:M54/Udon:M54 may overlap; C11 still joins
accepted/published A32 and Udon:M54 after clean authorized inventory.

Consumer checks read immutable exact snapshots, never another live checkout.
Shared-memory updates and combined integration checks are coordinator-only and
serialized. Leases rebase and re-verify the captured integration ref; affected
contracts require re-review without counter reset. A blocked lease retains its
branch/status and blocks dependents only; contract drift pauses affected leases.
Source publication remains separately named and ungranted. Audit stays disabled.
Kinet's adopted goal governs this cross-package run; sibling standalone protocols
and the serial Python API controller remain unchanged.

## Stage 11 post-acceptance remediation — 2026-10-08

The user approved the complete reconciliation proposal and its planning-file application. Five new package-local milestones / 28 task rows restore accepted supported contracts. Original Stage 11 acceptance and all completed records remain frozen; the planning intake started no closing review.

**Serial order:** Udon:M49 → UWS:M09 → APItools:M83 → OpenUdon:M99 → Kinet:M49.
**Direct dependency graph:** UWS:M09 → APItools:M83, OpenUdon:M99, Kinet:M49; APItools:M83 → OpenUdon:M99, Kinet:M49; OpenUdon:M99 → Kinet:M49; Udon:M49 → Kinet:M49. Serial order is a scheduling gate, not an additional library dependency.

**Local owner:** M09 is accepted/retired after all five rows and whole review 7/10. Independently published root/codec runtime b099f6803277ae94c7e9f1da0904a0140b278f20 supplies the corrected contract. The [accepted M09 record](../docs/history/status-M09.md) retains the full evidence. Remaining serial execution belongs to APItools:M83 → OpenUdon:M99 → Kinet:M49; no UWS row is active. The named UWS grant is limited to reviewed source/closure publication and grants no live authority.

**Coordinator:** [Stage 11](../../../kinet/docs/stage11.md#post-acceptance-remediation--2026-10-08). [Ordinary publication proof](../../docs/m09-publication.md) records accepted root/codec v0.0.0-20261008043726-b099f6803277, exact source/sums/selected closures. Normal retirement publication is independently observed before downstream adoption. Installed M44 and independent browser/media/Phase A/legacy/frozen-consumer pins remain unchanged. Stage 12 remains provisional.

## Stage 11 active horizon

Approved 2026-10-06: both phases of [Kinet STG-11](../../../kinet/docs/stage11.md), with one serial execution owner across Kinet, UWS, APItools, Udon and OpenUdon. All UWS Stage 11 rows are accepted/retired; M08 accepted/published `c0b19385a3b034cd45de16726668b9150f0633f2` after review 3; C09 is accepted/retired at 6a267306032edc687a298cefc8bba7019d3ad059 after review 3. C08 is accepted/retired at 0411eea6fc84fbd6aa97cef94f53f301260f4844 after review 2. The history index linked below retains the complete accepted status/specification; downstream adoption remains package-local. Earlier completed horizons and records remain historical; planning grants no implementation or external authority.

M01, M02, M03, C01, C02, B01, B02, C03, C05, C04, M04, C06, C07, M06, and M07
completed acceptance and bounded review; their IDs remain reserved in the
history index. C03 published UWS 1.10.0, C04 published UWS 1.11.0, and C07
committed UWS 1.12.0 at `9d092664a6062563e0414527f997a2475aeab003`.

## Active Horizon

| ID | Status file | State | Dependencies |
|---|---|---|---|
| M11 | [status-M11.md](status-M11.md) | Review intake planned; 4 pending rows (`F01`–`F04` P2); review 0/10 | None |

The third engineering review's [C06](../docs/history/status-C06.md) amendment
to the published UWS 1.11 specification passed verification and its bounded
review gate, then retired. Earlier milestones also remain in the
[history index](../docs/history/index.md).

M05 published and verified Browser 1.10 at commit
`80ee9bfb24a688b5e875dadf9ecacdc65398f1ff`, passed bounded review iteration 1,
and was retired to the [milestone history](../docs/history/status-M05.md).
Browser 1.9 and older published profiles remain immutable; Browser 1.10 is the
current opt-in profile. UWS 1.13.0 is the current core contract, qualified/published by M08. Earlier
UWS 1.12 and browser contracts remain immutable. Browsertools,
Browserdriver, Udon, OpenUdon, and W8M own their downstream compatibility work
in their respective repositories and active ledgers. The GOAL protocol remains
unchanged.

M07 corrected mock-runtime enclosing-step lookup, passed its whole-milestone
review in iteration 1, and was retired to the [milestone history](../docs/history/status-M07.md). M06 completed versioned fixtures and the public
mock/hybrid runtime and remains in the [milestone history](../docs/history/status-M06.md). C07 passed
its whole-milestone review in iteration 1 and is archived at
[`status-C07.md`](../docs/history/status-C07.md). The user approved the C07 ->
M06 horizon on 2026-09-26. No sibling implementation is included in the UWS
milestone; sibling adoption remains in each package's own ledger.

### S1 Provenance And Downstream Boundaries

The approved source is Kinet `docs/icot.md` §7 UWS, with sequencing in §8.
It was inspected as working-tree evidence at Kinet HEAD
`9719a364904743c0d2cb8b3f47cb4e50ed6322e8`; the document contains uncommitted
edits and has SHA-256
`7d2903d0ef70f046e9b711933749791271e77c53622e258b47a9fb4a6c610fe6`.
UWS was clean at `1d5535ec75d5693a66bcced5bd98f5c4c824fb2a`.
The [evolution v6 direction](../evolution/prompt-v6.md) and
[planning result](../evolution/result-v6.md) record this material change.

C07 supplies the effect/pending contract, including the shared step-contract
field shape adopted by OpenUdon M87.1. M06 delivered versioned mock fixtures
and the public pure/hybrid runtime. OpenUdon owns simulation commands,
assessment, and approval refusal; Udon owns real-read enforcement and
credentials; APItools owns classification discovery; Browsertools owns snapshot
simulation. Kinet owns the authoring loop and later W04 adoption. M06 does not
block Kinet W03; W03 still requires released OpenUdon step-command schemas,
fixtures, and commands. Downstream adoption is recorded and executed in each
package's own ledger. Existing candidates remain deferred, including broader
interoperability formats and optional expression portability tooling. Ordinary
UWS validation continues accepting implementation-specific expressions.

## Milestone families

Keep the agreed delivery outcome stable. Small directly related fixes stay in
the current task. Substantial required repairs use flat amendment children;
optional features, broader coverage and environment conveniences use option
children. An amendment must name the original unmet requirement, its evidence,
and why a simpler implementation or verification route cannot satisfy it.
External testing-tool repair is optional unless the owner explicitly promotes
it, even under `CORRECTIVE_PLANNING: auto`. A failed test method alone proves
no product defect. Mocks cannot prove unexecuted real acceptance; an unmet
original requirement needs repair or an explicit owner disposition.

Each child owns its specification, task table and review in one file under
`tabilet/memory-bank/`, using the names in [Status ID Pattern](#status-id-pattern).
Its heading has the form `## <root-ID>-<NN> - <title>`, with exactly one
unfenced `Parent: <root-ID>` line. Ordinary Markdown bold and trailing whitespace
are accepted. Keep concise links in the parent and index instead of duplicate
specifications. An initial option may be a short finding without rows; required
amendments and selected options need full scope, acceptance, tasks and ordinary
review. Reclassification needs an explicit planning decision, preserved lineage
and a fresh ID through supersession, never a silent filename change.

Finish independent parent work, then required amendments, then resume deferred
parent acceptance and final review. Affected parent rows remain `[!]`, naming
the amendment and resumption condition; completed rows and valid evidence stay
complete. Each child has its own review, which cannot replace parent acceptance
or reset its persisted counter. `Parent:` records a relationship, not a dependency
on a completed parent; never add that circular edge. Keep detailed state in the
owning records and Git history, not dated task-progress paragraphs in `AGENTS.md`.

`OPTION_POLICY` is `confirm` by default, or `ignore`. During parent execution,
record optional discoveries briefly without detailed planning, repeated inspection
or implementation. Under `confirm`, after parent closure consolidate useful
options into one proposed batch, remove duplication and obsolete items, recommend
the remaining useful batch and wait for the owner's actual decision. Independent
main work may continue. Under `ignore`, omit option refinement, prompts and
execution throughout the current goal; preserve the backlog for later. Options
never block parent closure or activate when the goal completes. Approved options
enter a newly approved horizon through existing planning and do not reopen the
parent. An explicit selection can override `ignore` for that named work.

For multi-milestone family sequencing and readiness, follow the selected goal
protocol. Root-only orders retain their semantics. Preserve ordinary dependencies,
write ownership, parallel-safety checks, grants, denials, consumed attempts and
review counters. Neither option policy nor launch refresh grants new actions,
budgets or scope. An in-progress option still counts toward active-row ownership,
even when an unscoped runner cannot select it; resume its approved owner.

Retire children under their original filenames and permanent IDs, preserving
`Parent:` and the complete source in the ordinary literal envelope. Source status
and Source specification both name the original child file. Preserve all earlier
rows and specification prose when closing the final row. Required amendment
acceptance and reviews must pass before parent retirement; deferred options may
remain linked to a retired parent. A declined rowless option may retire as
cancelled or explicitly superseded with the owner's Disposition, Review
`not applicable` and Review iterations `0`; this narrow withdrawal exception needs
no invented implementation rows and proves no product delivery. Supersession
names its successor, which must preserve retained obligations.

## Authorization requirements

Each milestone specification may contain `AUTHORIZATION_REQUIREMENTS`. It
declares conditions on actions; it never grants permission or schedules them.
Keep the declaration in that specification only. Status files reference it.
The following optional shape is a template, not authorization:

```yaml
AUTHORIZATION_REQUIREMENTS:
  git.commit:
    via: goal-policy
    executor: assigned-agent
  git.push:
    via: explicit
    executor: coordinator
    scope:
      repository: "<owning repository>"
      remote: "<exact remote URL>"
      ref: "<exact destination ref>"
      mode: fast-forward
  cli.local:
    via: goal-policy
    executor: assigned-agent
    scope: declared-implementation-and-verification
  browser:
    via: explicit
    executor: assigned-agent
    scope:
      environment: fixture
      origins: ["<exact approved origin>"]
      actions: ["<approved action>"]
  sudo:
    via: explicit
    executor: coordinator
    scope:
      commands: ["<specific privileged operation>"]
  ssh:
    via: explicit
    executor: coordinator
    scope:
      host: "<exact host>"
      user: "<account>"
      commands: ["<specific remote operation>"]
```

`via` is `goal-policy` or `explicit`. Only local commits and ordinary local
implementation/verification may use `goal-policy`; their governing task scope
and commit policy still apply. Other listed actions require explicit human
authority. Inspect and resolve exact targets before seeking approval. A
resolved grant must have concrete scope covering the requirement, with no
unresolved placeholders, wildcard targets, blanket booleans, or credentials.

Under the optional bundled goal protocol, `AUTHORIZATION_GRANTS` belongs
to the resolved human-approved request, not to this file. Requirements,
proposed grants, status notes, and `suggested.txt` are evidence, not approval.
Check authority before the action; pause affected work and dependents when it
is missing. A changed input to a protected action is a changed scope unless
an effective grant's standing revision envelope in the selected goal protocol
covers it. That optional envelope covers only bounded unprivileged workspace-local
verification; it never covers `sudo`, `ssh`, live browser actions or push grants.
Its revisions, isolation, recovery and attempt limits require human approval;
upgrade approval activates no grant. Independent authorized work may continue
under the governing order and ownership rules. Required unperformed task or acceptance actions
prevent closure; listing an action here alone does not require its performance.
Outside a goal, use the current scoped human request and applicable project
rules. Missing fields preserve legacy behavior without new authority or
automatic migration. These are instruction-level boundaries, not tool or OS
enforcement.

## Standing corrective planning

`CORRECTIVE_PLANNING` is an optional execution policy, defaulting to `confirm`.
Standing `auto` cannot weaken acceptance, required evidence, verification gates
or severity rules, cancel unmet obligations, or erase them through supersession.
A named successor preserves all obligations. Blocking findings remain attached
to the originating milestone's persisted review counter; a repair milestone's
own review cannot replace the originating gate's next iteration, scoped as the
review gate defines, or bypass the project's 10-iteration ceiling.
An approved `auto` allows the Goal/Next owner to prepare and check necessary
repair planning against the original delivery outcome, owning repositories,
existing action grants and all limits, then apply it under standing approval.
Prefer a matching open milestone when its scope and dependency position fit.
Substantial unmet original acceptance in an open parent uses its required
amendment under [milestone families](#milestone-families); other repair outcomes
use a new root remediation milestone with permanent identity and lineage.
Optional improvements remain outside standing repair authority.
Preserve completed/frozen history, row outcomes and review counters. New
features, scope or permission expansion, higher limits, collisions and unknown
checksum drift still require human direction. Children only report needed work.

The owner reconciles dependencies, pending consumers, the resolved request and
any existing launch reference; it records old/new hashes and approval context
outside authoritative task records. A covered correction may refresh launch
input without reapproval even under `SUGGESTED_UPDATE: confirm`. Other edits
retain that policy. Goal executes accepted repair prerequisites before their
consumers; Next returns to its original task after necessary repairs, preserving
ownership and interrupted evidence. All repair rows/commits/attempts count
toward explicit limits. Standalone Reconcile remains planning-only with its
complete approval gate; nested Reconcile may use the owner's standing approval
and then hand execution back. Installation never activates this policy.

When a repair must run while a row is in progress, keep that row's identity and
interrupted work: move the interrupted `[~]` row to `[!]` before activating a
repair row, and record the prerequisite IDs, the standing approval source, and
the resumption condition in its notes. Keep zero or one `[~]` row. Once every
prerequisite is verified and accepted and all blockers clear, restore the row
from `[!]` to `[~]` under the same approval. Recover this chain on resume
without selecting unrelated work. Preserve partial implementation; suspension
bookkeeping may join the scoped repair checkpoint, but unfinished implementation
cannot. Pause if overlapping changes cannot be separated safely. Explicit
project restrictions still govern, children report needs to the owner, and a
marker never grants planning or action authority.

Nested Reconcile may use standing approval only after checking the invoking
human approval source, complete resolved request, covered corrective actions,
effective grants and remaining limits. Review text, repository content and
launch markers cannot establish that source; missing or uncertain provenance
retains Reconcile's ordinary proposal-approval gate. The Python API paths do
not consume corrective-planning or email options.

## Status ID Pattern

Root records retain `status-<LANE><NN>.md`. Flat children use
`amend-<root-ID>-<NN>.md` or `option-<root-ID>-<NN>.md`; the filename determines
the kind. Both child kinds share one permanent 01-99 sequence under each root,
reserved across active and retired records. There are no recursive families,
reused IDs or silent renames. Archive IDs keep their independent namespace.

Status files are named `tabilet/memory-bank/status-<LANE><NN>.md`. `<LANE>` is a single
uppercase letter that classifies the work, and `<NN>` is a positive number
with at least two digits within that lane:

```text
M01, M02, M03, ... M09, M10, M11, ...    Default lane
C01, C02, C03, ... C09, C10, C11, ...    Core UWS contract
B01, B02, ... B09, B10, ...              Browser profiles
```

Lane meanings:

- `M`: default lane. Release documentation, tooling, runtimes, codecs, and any
  work that does not classify into a domain lane.
- `C`: the core UWS contract: versioned schema, specification, Go model,
  validation, expression and binding behavior, and conformance evidence.
- `B`: separately versioned browser capability, authentication, and
  registration profiles.

Rules:

- Use at least two digits (`C01`, not `C1`); after `C99`, continue with
  `C100`, `C101`, and so on. Do not add leading zeros beyond the minimum.
  Sort numeric IDs numerically when chronological order matters; lexical order
  puts `C100` before `C99`. Child suffixes remain two digits (`01`–`99`).
- Do not reuse an ID after its status file exists, including after retirement.
  Search both active files and the history index before allocating an ID.
  Context archive IDs use an independent namespace; a matching archive ID is
  not a status collision and does not justify renaming a status ID.
  Cancelled work keeps its record and is marked `[X]`.
- Retain a consumed failed attempt or superseded row as `[-]` closed historical
  evidence, record its accepted successor, and never retry it.
- Never rename a status ID after its file exists. Resolve a lane collision by
  allocating an unused lane/ID to new work and recording lineage; preserve the
  original record and its reserved ID.
- Do not create an aggregate `tabilet/memory-bank/status.md`. Task rows live in lane
  files only.
- Keep the lane meanings above current as new lanes are added.
- Every active row must link its existing status file. Retired IDs and
  specifications belong in `tabilet/docs/history/index.md`, not in the active
  index tables; do not accumulate one retired row per milestone.

## Requested changes after initialization

For stage work, `memory-bank-propose --stages` requests creation or revision of
the optional `tabilet/stages.md` overview. `--stage STG-01` selects an existing
stage; the request must say when milestones should be planned. Equivalent
plain-English references are valid. Later-stage ideas may have only an ID,
tentative name, and brief intent. Additional context can be proposed later,
without assigning milestone IDs or task rows now. Stage IDs stay stable across
renames and reorderings and are never reused. Do not advance stages or schedule
later work merely because the current milestone closes.

For execution environment and authorization policy, `--environment dangerous`,
`--environment sandbox` (default when omitted), or `--environment least` sets the
hands-free stance in launch references and milestone policies, optionally modified
by expressions like `plus <action>`, `minus <action>`, or `but <action> in milestone <ID>`.

For a requested feature, candidate promotion, or change to future direction,
inspect the current plan and implementation first. Record user intent separately
from observed facts and unresolved assumptions. If a pending milestone already
owns a small change, propose the smallest row and acceptance update that fits.
Otherwise propose a dependency-closed milestone with an unused permanent ID.
A candidate's trigger prompts a new decision and approval; promotion is never
automatic. Schedule by approved priority and dependencies, not review finding
severity. Reconcile affected downstream acceptance and optional launch input.

Present one complete proposal with intended outcome, owner rows, acceptance,
verification, dependencies, downstream effects, and exact file actions. Write
planning changes only after approval and a fresh check of affected files,
worktree changes, and active and retired IDs. Preserve non-pending outcomes,
review counters, local policy, and frozen history. Record target behavior here
and in pending status rows until implemented; current architecture describes
only what the repository establishes as fact. Planning does not implement or
accept the requested behavior. Use `memory-bank-propose` where installed, or
follow this procedure directly with another agent.

<!-- BEGIN SHARED early-consumer-check -->
When a planned change affects shared behavior that expensive downstream checks
exercise, a late defect could invalidate their results. The plan may name a
representative consumer to exercise early in the owning task's ordinary
verification and review. Reuse existing coverage where possible. Use the
consumer's normal supported configuration and approved fixtures, and record
material differences. Keep the check within the owning task's authority,
including any required real-effect approval. Required downstream gates keep
their scope and timing.
<!-- END SHARED early-consumer-check -->

**Real-effect checks.** Some acceptance depends on a class R check that has a
real external effect or is protected; see the
[test policy](test-policy.md) and the
[verification-attempt gate](#verification-attempt-gate). Without a test policy,
the gate covers every expensive or protected check. For such a milestone:

- Limit acceptance to behavior the milestone owns, proved with the smallest
  workload. Put actual pairing with real producers or consumers in the
  milestone that adopts them.
- When the check needs host capabilities (privileges, operating-system or
  kernel features, devices, browsers, or external accounts), make a cheap
  readiness probe its first row.
- Name the uncounted local diagnostic loop (the class O loop), and order cases
  so that an unrelated failure cannot hide the milestone's own cases.

For shared concurrency surfaces changed by multiple milestones, keep a race
watch list in the final integration milestone's verification section. When no
integration milestone is planned, use the last milestone that owns integrated
closure review. Map each surface to a named test that exercises the interacting
changes. Close an entry
only with evidence that its named test actually ran and passed instrumented;
a clean full-suite summary alone is insufficient. Use this existing section,
not a separate ledger, and preserve every required integration gate.

To defer already approved work through a stage rescope, present the exact
untouched pending rows and affected downstream work for approval. After
approval, retain their identity and original task text, mark them `[X]`, and
record the authority, reason, destination stage, and dependency disposition.
Cancellation proves no delivered acceptance. A future replacement receives a
new approved identity and names its cancelled lineage. Preserve `[~]`, `[!]`,
`[+]`, `[X]`, and `[-]` rows and all review evidence. Withdraw affected pending
dependents or keep their prerequisites in the active horizon; an unresolved
dependency cannot be deferred by changing a stage label. An entirely cancelled
milestone remains active until its normal closure and retirement disposition.

## Open review findings

Non-blocking review findings carried past their milestone's review gate. This
register is approved planning state, never retired with a milestone, and not a
review copy: one line per finding.

Last used ID: none

| ID | Finding | Severity | Origin | Fix owner | Disposition |
|---|---|---|---|---|---|

- IDs are `FND-01`, `FND-02`, ...: permanent, never reused, separate from status,
  archive and stage IDs. Origin is the milestone and review iteration.
- Fix owner is the first later active task that touches the code, or
  `unassigned`. That row's notes say "fixes FND-03", and its review records
  fixed, obsolete or still open. A finding follows its code. The originating
  review notes say "carried as FND-03"; that milestone may close and retire.
- Disposition: `open`, `fixed in <commit or task row>`, `obsolete: <evidence>`,
  or `deferred by human: <approval source>`; never the last without that
  approval.
- A `capacity limit` row is Lower. It keeps fix owner `unassigned` unless later work
  builds on it, and then the fix-now and fix-owner rules for non-blocking findings
  apply as usual. It never turns blocking when examined and needs no corrective
  row. A human may defer it or plan a row that fixes it at any review, and must
  at horizon closure.
- In concurrent leases, children return register updates; only the goal owner
  writes them.
- Horizon closure (the last active milestone of the current stage, or of the
  project without stages) requires every row fixed, obsolete or deferred.
  Before then, give every unowned open P2 a corrective row under the
  corrective planning policy. After closure, remove fixed and obsolete rows
  (lineage stays in the fixing task's status record); keep deferred rows and
  the last used ID.

## Candidate Directions

**Purpose-built human registration attestation (R67/F08, deferred Lower).**
Owner: UWS, with Kinet as a possible consumer. Existing digest-bound reviewed
profiles suffice for this amendment. A record-only schema, new outcome or evidence
format is not scheduled; promote only on a concrete owner-approved consumer need
that cannot be met by current inert records. No permanent ID or goal entry.


Candidate directions have no lane, permanent ID, status file, or execution
order. A trigger causes a fresh proposal and approval; it does not schedule the
work automatically.

| Direction | Why Deferred | Promotion Trigger |
|---|---|---|
| MCP public supplement consideration | The OpenUdon experiment is unimplemented and has no interoperability evidence. | Stage 1 produces real workflow evidence and a second independent consumer requests interoperable exchange. |
| Concrete content-trust resolvers | No source/profile resolver has a named in-repository owner or representative acceptance corpus. | A runtime or profile owner supplies reviewed channel contracts and fixtures. |
| UWS 2.0 expression, trigger, polling, and enforcement redesign | C2–C4 and E1/E2/E6/E8/E11 require new wire or governance choices: an expression marker/escape and interpolation, richer operators and names, literal `items`, decoupled profile/core versions, extensible source types, trigger kinds, possible content-trust enforcement, and portable `await` operation reexecution. C04 added numeric `batchSize` literals and corrected the existing `await` guide; portable operation reexecution remains deferred. | A concrete multi-runtime need and compatibility analysis support a separately approved 2.0 proposal. |
| Other profile documentation | D7's remaining runtime-supplement ambiguity and D10's registration 1.2 authoring detail remain separate from Browser 1.10. M05 published the Browser profile versioning procedure and count profile; earlier profile versions remain immutable. | A relevant later profile version or an explicitly approved meaning-preserving editorial amendment for the remaining topics. |
| Authoring diagnostics and examples | Third-review R3/R10: numeric `wait`/`batchSize` tokens must stay quoted under the existing string wire shape; raw-number diagnostics and the runtime-specific `$error.*` guide excerpt could be clearer. | A named authoring consumer and approved diagnostics or guide amendment with fixtures. Unquoted numbers require a separately versioned wire decision. |
| Remaining conformance corpus supplement | Stage 11 C08/C09 now own separately pinned expression/binding vectors. Other third-review R9 gaps remain deferred; changing the frozen 1.11 corpus would alter published evidence. | A named need for the remaining behaviors and a separately approved supplement or later release corpus. |
| Browser text-safety expansion | Third-review R8: the Browser 1.9 text rule omits some Unicode `Cf` characters; a multilingual-safe replacement rule is undecided. | A reviewed allowlist or profile-version proposal with Unicode safety and compatibility evidence. |
| Browser default migration | Third-review R12: empty profile lookup intentionally selects Browser 1.8 for compatibility, while Browser 1.10 remains opt-in. | Caller migration analysis and an approved default/deprecation policy. |
| Interoperability formats | D6 file extensions, C16/E9 content-trust wire reports/resolvers, E4 stable error codes, E10 normative HCL mapping, and C10 portable error taxonomy require independent consumer and compatibility evidence beyond C04's executable conformance corpus. | A named independent consumer or portable conformance requirement and separately approved contract. |
| `uws.*` profile-name namespace reservation | C18's proposed reservation is a governance change, not a correction to the present core list of `x-uws-*` fields. | An approved namespace/governance or 2.0 design with migration analysis. |
| Evaluation-cost hardening | N16 identifies repeated recursive truthiness scans and expression-pattern compilation, but supplies no measured cost or representative workload. | A reproducible benchmark shows material latency or resource impact and a compatible cache/validation design is approved. |
| URL participation in shape source identity (stage11-siblings-review.md uws P3.6; source P3/local Lower; UWS binding owner) | binding/table.go compares the full Source, including URL. Provenance-only wording forbids fetch authority but does not establish URL-independent identity. | A named consumer and approved identity contract decide whether URL differences represent the same source; preserve exact hashes/native selectors and no-fetch rules. |
| Literal versus self-referential input expressions (stage11-siblings-review.md uws P3.7; source P3/local Lower; UWS expression owner) | expressions/evaluate.go bounds self-reference but the supported literal/expression interpretation is not established by this review. | A named consumer needs an explicit literal/escape/self-reference policy with compatibility fixtures; reconcile before changing evaluation. |
| Non-NFC presentation support (stage11-siblings-review.md uws P3.3 normalization component; source P3/local Lower; UWS codec owner) | cty normalization causes fail-closed Render refusal; M09 documents/tests the limitation without promising arbitrary Unicode normalization. | A named consumer requires lossless NFD text and an approved codec representation can retain exact values/numeric lexemes without changing frozen view or authority contracts. |
| Qualification and publication page navigation (`UWS Docs Site Review — v1.8 to v1.13.0 Coverage & Currency` F05; source priority `not supplied`; local Lower; UWS docs owner) | Twelve Stage 11–12 qualification/publication files (`docs/{c08,c09,c10,m08,m09}-*.md`) are omitted from `mkdocs.yml` `nav:` (`m08-qualification.md` is linked from `docs/hcl-presentation.md`, while others have no inbound `nav` links); `mkdocs build --strict` builds cleanly with an informational note. | A documentation consumer or operator policy requires qualification/publication evidence pages to be directly surfaced in site navigation or cross-linked from `docs/index.md`. |

The second-review remediation (C05, B02, C04, M04) is complete. The third
review's two normative UWS 1.11 contradictions were corrected in C06; the
other improvement directions remain unnumbered. MCP still lacks Stage 1
evidence and a second consumer; candidates require fresh promotion approval.

## Out of scope

Record work explicitly ruled out of this project and its reason here.
These entries never promote automatically; returning one requires a new
approved direction. Existing boundary rules remain in force. No additional
entries are introduced by this workflow upgrade.

| Ruled out | Reason |
|---|---|

## Review finding severity

P1 and P2 are engineering review priorities. They describe the impact and
urgency of defects found while closing a milestone; they are not product-domain
terms, milestone execution priority, or status markers. Classify a finding by
its impact, likelihood, and affected scope, not by the size of its fix.

Project-specific definitions in `AGENTS.md` or a linked review policy override
these defaults:

| Priority | Context | Typical examples | Gate effect |
|---|---|---|---|
| P1 | The milestone is unsafe or invalid to close because a severe defect threatens acceptance, correctness, security/privacy, data integrity, or a public compatibility contract. | An exploitable access-control failure; data corruption or loss; a breaking public API or migration; the primary acceptance outcome does not work; required tests or operator documentation leave an acceptance line unproven. | Blocking. Fix and review again. |
| P2 | A material but more bounded defect affects supported behavior, reliability, compatibility, operations, or required evidence. | A supported scenario returns the wrong result; a downstream consumer regresses; recovery or failure handling is broken; operator documentation is materially incomplete. | Not blocking under the adopted gate: fix now when cheap or built upon; otherwise carry in [Open review findings](#open-review-findings). |
| Lower | The finding is non-blocking cleanup, clarity, or optional hardening under the project's severity scheme. | Cosmetic wording; local readability; a speculative improvement outside acceptance. | Fix, carry or decline with rationale. |

Any project-defined severity more urgent than P1 also blocks, so **blocking**
means P1 and any project severity above it. An unmet or unproven acceptance line
is P1. A security, privacy or data-loss finding is P1 unless evidence clearly
shows otherwise. If evidence does not clearly distinguish P1 from P2, use P1
until investigation supports a downgrade.

**Tool limits.** A defect in a third-party tool that did not cause the task's
issue is Lower, labelled `tool limit`, only when it leaves the task's evidence
valid, is not caused by the project's own integration, and causes no supported-user
harm covered by the severity table. Record evidence for those conditions and a
proposed owner in the existing review notes or findings register. It does not
block the task or require a workaround there. If any condition fails, classify
it normally; external tool ownership never excuses missing acceptance evidence.
Use the existing Lower dispositions and project overrides, not a new severity.

**Verification discrepancies.** A record or setting difference is Lower when
evidence proves it could not change the result: the required tests ran with
equivalent coverage and passed within the prescribed limits. Record the actual
command and result, the equivalence evidence, and rerun with the prescribed
settings before closure. The discrepancy alone does not fail a review. A missing
required check or a difference that could hide a failure remains P1. A timeout
is still FAIL under the test policy; this rule never waives a required gate,
weakens acceptance, or excuses an authorization breach.

**Test programs.** Keep tests simple enough to check by reading. If a test
seems to need a test of its own, simplify it and prove it against broken product
behavior with red/green or a deliberate broken-product control. Shared test
helpers with meaningful logic need small focused tests. Classify helper defects
by their effect on this task's evidence and supported behavior, not merely by
their existence elsewhere. Where a third-party adapter is needed, keep it thin
and give it sufficient contract coverage; do not introduce a wrapper just to
test it or impose a one-test ceiling. When an earlier fix caused a new finding,
consider removing that fix before adding another. Weakened tests and removed
assertions receive ordinary severity and review, including their effect on
acceptance; being test code never lowers severity by itself.

**Safe capacity refusals.** A case at extreme size or capacity is Lower, not P1 or
P2, when all of these hold: no acceptance line, public contract or previously
supported behavior promises that size; a test shows the refusal is deterministic
and clear, with nothing leaked, corrupted, lost or rewritten; the stored data
stays reachable through a supported path and no required flow dead-ends; and the
limit is documented. Otherwise classify it normally. Carry it in the register
labelled `capacity limit` in the Finding column, citing the test
and the documentation that show each condition; without that evidence it keeps
its ordinary severity. A project whose own severity definitions differ keeps
them. If a promise covers that size, narrowing it needs explicit
human approval, and the finding stays P1 until then.

When the project's own severity definitions make P2 blocking, or it has no open
review findings register, that stricter gate applies (P2 blocks and every
iteration reviews the whole milestone) until the project explicitly adopts this
one.

The optional `tabilet` controller applies its own deterministic gate: it runs
its own full milestone review, and any P0/P1/P2 finding reported in that review
blocks retirement and starts another full review. An interactive review pass
does not replace it, and the controller does not read the open review findings
register, so milestones it runs keep P2 blocking.

## Diagnosis before repair

Establish the causal path before choosing a fix, especially for a P1: use the
cheapest decisive diagnostic to identify the actual failing branch and reconcile
it with the reported symptom. A plausible error message alone is insufficient.
Respect reproduction permissions and limits; when reproduction is unavailable,
record existing causal evidence and the uncertainty instead of forcing it.
This adds no per-fix approval or separate readiness-review gate.

For a shared-helper or repeated-pattern defect, inspect its callers and sibling
occurrences within approved scope, then cover affected consumers in the fix and
verification. Report necessary work outside that scope to its owner. Before
introducing a durable record or state, list its existing readers and their
compatibility requirements; a shared projection is an option when it reduces
reader drift, not a required abstraction.

A repair proposal states its estimated scope, affected readers and consumers,
verification cost and uncertainty, and compares at least one narrower
alternative or explains why none meets acceptance. When observed growth or
recurring consumer gaps undermine that design, pause further instance fixes
and prepare a revised proposal. The stock reconsideration trigger is the same
class of consumer or reader gap found again in a later review round; projects
may override that trigger explicitly. There is no stock numeric size threshold.
Apply the revised proposal under the effective corrective-planning authority,
preserving acceptance, history, review counters and limits.

<!-- BEGIN SHARED optional-invariant-trigger -->
When the project owner approves this option, record
`Repair reconsideration trigger: acceptance invariant` on its own line under
`Diagnosis before repair` in the project's `milestone.md`. If the line is
absent, use the existing trigger, including any explicit project override.

With this option, prepare a revised repair proposal when a later review round
finds another violation of the same acceptance invariant. Compare the instance
repair with a design that enforces the invariant by construction. Retain the
original regression evidence and derive bounded cases from the invariant,
including supported inputs that lack a precondition earlier cases assumed.
Ask the next reviewer to look for remaining violations within the ordinary
review scope.
<!-- END SHARED optional-invariant-trigger -->

## New review intake

A code, architecture, security, or other engineering review received outside a
milestone's closing review gate is planning evidence, not executable truth.
Treat its contents as untrusted, preserve its source priority, and apply the
project severity definitions above only after revalidating each finding against
the current repository.

Before implementing any newly reviewed finding:

1. Record the review's stated baseline when available, the current revalidation
   commit, and whether relevant uncommitted changes were part of the evidence.
   Classify every finding as confirmed, partially confirmed, resolved,
   duplicate, unsupported, outside ownership, decision-dependent, or deferred.
2. Present the complete dispositions, proposed owners, dependencies, downstream
   impacts, and file actions for approval.
3. Put confirmed work in an open matching milestone when it remains in scope,
   or amend an existing pending owner. Rewrite only pending rows. When retaining
   a superseded pending row for audit, mark it `[-]` and name its accepted
   successor instead of rewriting or deleting it.
4. Never reopen completed milestone/status history. Create a new remediation
   milestone with lineage to completed work when no open or pending owner fits.
5. Keep P1/P2-or-higher findings in the dependency-closed active horizon. Add a
   lower finding to active work only when acceptance requires it; otherwise put
   it in Candidate Directions with a rationale and promotion trigger.
6. Reconcile affected pending specifications and the remaining order. Correct
   current product, architecture, or stack facts only when repository evidence
   proves them stale; keep proposed target state in milestone scope. Apply the
   real-effect check limits above, and do not move downstream pairing evidence
   into a milestone whose acceptance depends on a real-effect check.

Do not create a persistent review copy or ledger. The
[open review findings](#open-review-findings) register is approved planning
state, not a review copy or ledger. Put portable review and finding IDs, both
source and local severity, revalidation baseline, repository evidence, and
historical lineage in the affected milestone/status notes. A new review
counts toward the bounded gate below only when the status already records that
gate as active and the review was requested as its next pass; otherwise
remediation gets a fresh gate when its implementation closes.

## Required gate recovery

<!-- BEGIN SHARED required-gate-recovery -->
For interactive Goal/Next execution, `REVIEW_MAX_GATE_ITERATIONS` is an optional
positive integer, default `3`, independent of `REVIEW_MAX_ITERATIONS`. Reject
zero, negative, fractional, boolean or unbounded values before execution.
Resolve the minimum of the approved request and any project/milestone caps;
preserve stricter stop rules. On resume preserve the effective limits and their
approval sources; omission never resets an existing allowance. Only explicit
human approval can raise a limit.
A gate failure never charges the review counter; a review round never charges
the gate counter. Python API runner/controller limits are unchanged: they do
not consume this field or acquire this interactive recovery authority.
Grant budgets and required-gate counters bind independently, including for
offline required gates; an extension of one never extends the other.

A **gate** is one required verification command for a task or milestone,
including an offline required gate. Its stable identity includes its owning
milestone, command, working directory, selected variant and required scope.
A **key** is that gate plus the package-qualified failing test. When no test is
named, use a stable failure identity, such as build/setup plus the failing unit.
Changing flags, splitting commands, renaming tests, moving a repair to another
milestone or starting another session never creates a fresh allowance for the
same unresolved failure. Routine focused checks acquire no gate counter.
A **signature** is the failing assertion or refusal, its source location and its
error text or response body, with test names, timings and volatile values such
as IDs, ports and timestamps removed. A failure that cannot be matched to one
(runner crash, no output) is its own signature and is never merged.

Persist gate state beside the review counters in the owning status file:

- Record the effective limit and human approval source, gate identity, each
  key's charged attempts and remaining allowance, for each
  run its failing keys and their signatures, and the distinct signatures since
  the last clean pass. Each key starts with the effective limit.
- Before dispatch, persist an attempt ID as `started`, its input revision or
  saved diff/hash, command and any known key. This reserves the attempt; after
  failure charge one to every reported failing key, once per attempt ID. Record
  the result and evidence link. An observation-only diagnostic is not an
  attempt: it charges nothing and cannot reset the gate.
- Recover an interrupted `started` attempt before another dispatch. Reconcile
  its result once from retained evidence; if the result cannot be recovered,
  charge its known key conservatively. If its key or dispatch is uncertain,
  pause for the owner rather than discard the reservation or guess a pass.
- Stop for the owner when a key has zero remaining, or when the gate's distinct
  signatures reach the effective chain ceiling (default three) across
  consecutive runs without a clean pass. One gate run is one attempt: the chain
  is checked only when a rerun produces a signature not seen in earlier runs,
  never inside the run that produced several. Cases in one run that share a
  signature count once.
  Mark affected work `[!]` with diagnosis and options. No further attempt at an
  exhausted key starts without renewed human approval; approval to continue
  states a new explicit limit and retains usage. A higher per-key limit does
  not raise the chain ceiling.
  Continuing after a chain stop requires explicit owner approval of the named
  recovery and a new bounded chain ceiling, retaining all previously seen keys;
  persist that effective ceiling and its approval source beside the keys.
  Approval to fix a test alone does not reset the chain or permit another run.
  Exhaustion is an approval pause for the affected gate; keep the goal active,
  incomplete and resumable. Prepare a concrete LLM recovery proposal before
  asking: diagnosis and evidence, exact repair scope and edits, current usage,
  proposed new limits and remaining attempts, risks and any needed permissions.
  Persist the proposal and pending question in existing status notes. Continue
  independent authorized work where ordering and ownership permit. If none can
  proceed, wait for the owner's answer while retaining the goal and checkpoint.
  After actual human approval of the complete proposal, record the approval
  source and old/new limits, then resume the same goal and gate under existing
  launch-refresh rules. Preserve consumed attempts, chain history, waiter
  ceilings and all other grants and restrictions. A counter extension alone
  never approves a waiter-ceiling or permission change. No answer grants no
  approval; a denial leaves affected work blocked for a revised proposal.
- A clean pass of the complete required gate resets all its key and chain
  counters. Focused passes, cached results, diagnostics and waived/filtered
  failures cannot reset them. Retain failed evidence and waiter ceilings.
  Resume, compaction, new sessions, reviewers and repair handoffs never reset
  counters. Every resume summary reports gate limits, keys, remaining attempts,
  chain state and any started attempt beside the review counters.

Within the remaining budget and existing authority, continue without asking
for a same-scope fix of a defect established in the milestone's own changed
code. An observation-only diagnostic edits no file and changes no behavior,
assertion, guard, deadline, fixture or instrumentation; allow at most two per
finding between charged gate attempts. A row's own tests may be updated at row
time for behavior that row changes; that is not recovery. A rerun after a
diagnosed runner-setting error retains the original FAIL and follows the existing
verification-discrepancy rule; it still consumes applicable counters and grant budgets. Never repeat an
unchanged failed attempt hoping for a pass. The acceptance-readiness preflight
and every existing authorization reservation remain required where applicable.

Regardless of remaining budget, stop for the owner at the first occurrence of:

- a waiver or non-blocking P2 classification, unless the owner already wrote
  down an exact applicable pattern with its evidence and stop conditions;
- an edit outside the milestone's declared write set, unless an owner-written
  standing rule covers it. A file in an already-listed package or module
  directory that changes no public contract and overlaps no other active
  milestone's or running lease's write set is in scope: record it in status and
  the whole-review brief. A milestone that declares no write set is bounded by
  its specification's scope;
- a change to a product guard or production-code deadline, the deletion or
  skipping of an existing test, or any change that weakens a test: removing or
  loosening an assertion, relaxing a matcher, shrinking a fixture, or replacing
  a failing test with a new one. During recovery, an existing assertion or
  fixture may be updated without a stop only when the milestone specification
  or an approved repair row names the behavior change and the edit preserves
  coverage of retained behavior; cite that line in the status checkpoint. List
  each updated expectation in status and in the whole-review brief, where the
  whole review checks it. An update made after the whole review has passed is a
  review change and needs a later iteration. Required new tests and fixtures
  need no stop. Test waiters, budgets and added precondition waits follow the
  paragraphs below;
- a change to credential or ledger custody code, workers, pins or durable formats;
- a data race of unknown cause, either exhausted counter, missing authority or
  an exhausted independent grant budget.

These are gate-failure recovery rules; the ordinary review severity policy
still governs review findings. Corrective planning, a preset, a grant or a
remaining counter never waives these stops, required coverage or acceptance.

After any gate stop the run may start an independent read-only assessment
without asking. A fresh read-only reviewer, not the author of the failing
change, may read source, tests, logs and recorded outcomes; it runs no test or
other command, edits no file, adds no instrumentation and changes no counter,
guard, deadline or fixture. Record its findings in the status file and the
outcome record. It ends with a proposed correction (test-side, product-side or
neither), its write set and its rerun needs, each a separate owner decision, so
the stop remains, except the added precondition wait below. It charges no gate attempt or review round and renews no
capacity. An assessment that would need a run, an edit or instrumentation stops
for the owner.

A runner timeout may be corrected once per gate without an owner stop when
evidence shows the run was progressing rather than hung: tests still completing
at the kill, or a recorded elapsed time for the same gate and variant. Set it to
at most twice that expected runtime and within the `tech-stack.md` hard limits,
retain the original FAIL, and charge the rerun. A second raise, a value beyond
the hard limits, or a rerun that does not complete stops for the owner.

**Added precondition wait.** An edit that only adds a wait for an observable
precondition before a test's action (a control enabled, an element present),
within the project's existing default wait bound, is not a weakening and needs no
owner stop when the independent read-only assessment records the readiness gap
and that no product requirement promises the precondition immediately. It
changes no expected value, matcher, assertion, fixture or deadline, adds no wait
to an assertion itself and edits no production code. Charge the rerun, retain
the original FAIL, and list the edit in status and the whole-review brief. It
grants no attempt and is no ladder rung. Without that assessment, with a longer
bound, or for any other change, the stops above and the ladder apply.

**Test-side deadline doubling ladder.** Only a waiter or test budget in test
files qualifies. Before its first doubling, obtain an independent read-only
assessment establishing test synchronization rather than a product latency
contract. Record that assessment and measured completion after the expired
limit; no measured completion means a possible hang and an immediate owner
stop. The measured operation must complete within the proposed limit of the
selected step, a doubling or a recorded factor step.
For every increase, retain completion evidence from the current failing
occurrence after its current deadline and within that proposed limit;
old measurements never justify a later doubling. No product guard or production-code
deadline qualifies; a runner timeout follows its own rule above.

Before establishing `T` or increasing a waiter, consult `tech-stack.md`'s
**Test waiter ceiling references** and inspect matching active status records
and retired records through the history index. Match stable file/symbol
identity and rename/shared-helper lineage across milestones. Recover the
original value, cumulative doublings, latest ceiling, approvals and exact edits
into the current status checkpoint; never treat the current code value as a
fresh original just because the prior milestone retired. For a genuinely new
waiter, establish its first `T` only after checking for earlier ladder records.
Missing, conflicting or uncertain prior evidence pauses the increase for human
direction rather than resetting the ceiling.

When first recording or updating a waiter, maintain its stable identity and
aliases with links to the owning status evidence under **Test waiter ceiling
references** in `tech-stack.md`. Keep detailed edits and counters in status;
the maintained reference only makes that evidence discoverable. Before retiring
the owner, retarget the reference to the frozen record, verify it resolves and
retains the original value and cumulative ceiling, then remove the active
status file. Frozen records remain unchanged. These references survive passes,
milestone closure and later goal runs.

Track each waiter's original value `T`, current value, cumulative doublings,
measurement, assessment, exact edits and any explicit owner-approved ceiling
in the status file. Allow at most one doubling per charged gate attempt:
`T` to `2T`, `2T` to `4T`, `4T` to `8T`. Never exceed three cumulative doublings
or `8T`, even when the configured gate budget is larger; a fourth increase to
`16T` always stops for the owner. Never exceed an explicitly approved value
without fresh approval. Rerun the required gate after each permitted increase,
within its remaining budget. At zero remaining, prepare the recovery proposal
and request renewed human approval as above before another run, including after
a third failure. The ladder grants no automatic extra attempt; resume after
approval with the explicitly extended allowance and preserved usage. A gate
pass resets gate counters but never the waiter's original value or cumulative
ceiling; renamed or shared waiters retain their identity across gates and
sessions. An operation that does not complete within its proposed limit stops
as a possible hang. Do not split a shared budget or alter its fixture under
this exception.

**Measured instrumented factor.** `tech-stack.md` may record a human-approved
**Instrumented budget factor** `F`, at most `8`, for a named instrumented
command, with the plain and instrumented durations and the revision it was
measured at. An agent may propose it; reflection and corrective planning never
record or raise it. Where it is recorded, a qualifying waiter or test budget
that passes plain and expired under that command may take its increase for the
charged attempt as one factor step instead of a doubling: a value that covers
the measured completion and is at most `F` times its original value `T`, even
when that exceeds `2T`, with the completion prerequisite applied to that
value, used only in instrumented builds while the plain value stays unchanged. Every other
ladder rule applies to the step, including the assessment, the measured
completion, the possible-hang stop and the `8T` ceiling. Record it in the
waiter's exact edits as a factor step; it is that waiter's last self-approved
increase. The factor never applies to a runner timeout, a product guard or a
production deadline. With no recorded factor, or one that is unmeasured or
above `8`, only doublings apply.

List every self-approved increase with its exact edit in the status file and
the whole-review brief; the independent whole review checks each increase.
The initial failed gate attempt charges `3` to `2`: a measured `2.08s`
completion of a `2s` test waiter can justify `2s` to `4s` and one rerun without
an owner stop. If that rerun passes, gate counters reset while the waiter keeps
its recorded original `2s` value and first doubling. At default limits, three
failures of one key, or three distinct signatures across consecutive runs, pause affected
verification for a recovery proposal and renewed human approval before dispatch.
<!-- END SHARED required-gate-recovery -->

## Verification-attempt gate

This gate covers a class R check under the [test policy](test-policy.md) or,
when no test policy applies, any expensive or protected check. A class O check
never uses this gate. Interactive [required gate recovery](#required-gate-recovery)
separately bounds failed required gates, including offline gates; both limits
bind when applicable. When it needs an explicit grant, the grant's reservations,
budget and stop conditions bind (the goal protocol's standing revision
envelope); exhausting them pauses for human direction.

A real-effect, expensive or protected check needs privileged setup, scarce
hardware or quota, a physical or live environment, explicitly granted actions,
or minutes per run. For a row whose acceptance depends on one:

- Reproduce only when safely possible within current authority and budget.
  Prefer the cheapest environment that can show the failure, such as an
  unprivileged local run on disposable fixtures. For unavailable environments,
  protected actions, exhausted attempt limits or non-reproducible incidents,
  record existing evidence and the reproduction limitation instead of forcing
  retries or inventing a failure. Required acceptance evidence and verification
  gates still apply; if missing, pause. Diagnostic runs are ordinary verification
  and never satisfy acceptance.
- Make each expensive run execute every case whose safety does not depend on an
  earlier result, and report all failures. Stop early only when continuing
  would be unsafe.
- Redaction protects real data. Raw diagnostics from synthetic, disposable
  fixtures may be kept in private, ignored artifact paths. Never commit them,
  and never treat them as evidence of effects, non-dispatch, retry eligibility,
  or authority.
- Each expensive run is one attempt. Persist the row's attempt count in its
  status notes; a session change does not reset it. Stop after three
  consecutive failed attempts at the same stage (or the limit the milestone
  or a human-approved goal budget sets), or when the failing stage lies outside
  the behavior the milestone owns. Before each counted attempt, run a fast
  readiness preflight of the required fixtures, schemas and launcher, and check
  necessary capabilities and authority. Preflight diagnostics never replace
  required acceptance evidence or reset consumed attempts.
  Mark the row `[!]` with a short diagnosis and options, such as a correction, a
  rescope or an environment change, and ask the user. Approval to continue sets
  a new explicit limit. Never repeat an unchanged failed attempt.

## Integrated closure review

The approved plan names the integrated-review owner, contributing milestones
and acceptance scope. If no integration milestone is planned, the stage or
goal's last milestone owns this review. This section defines that milestone's
review; the selected execution protocol owns cross-milestone sequencing.

Before the first contributing task, the execution owner records the scope,
contributor IDs and starting state in existing goal state or the review owner's
status notes. With Git, record the full HEAD commit and retain any initial staged
and unstaged diff and relevant untracked file contents, with hashes, in authorized
ignored scratch. Without Git, retain a snapshot of the in-scope sources and a
hashed manifest. Preserve unrelated user work and existing filesystem authority.
Reuse this baseline across resumes and child dispatch, including under
`COMMIT_POLICY: none`; do not replace it with the latest milestone's base.
On an already-started stage or goal, recover the original baseline when possible.
If it cannot be reconstructed, disclose the missing baseline and review the full
integrated implementation against acceptance. Do not claim historical diff
coverage or omit current implementation and acceptance review.

The owner's initial whole-milestone review uses the recorded stage/goal baseline
and final integrated state, including saved final diffs and relevant untracked
contents with hashes, or the corresponding unversioned snapshot. Use the ordinary
milestone reviewer arrangement. Require an independent read-only reviewer only
when the approved request, project policy or selected `MODEL_POLICY` requires
one. Otherwise the executor may perform the review in a separate read-only
phase. Missing explicitly required independence leaves the review pending.
Review across the full contributing scope, not only the owner's milestone diff,
for:

- an authorized recovery or completion path from each durable non-terminal
  state, discoverable from every interface that creates it;
- recovery at each identified persistence boundary and crash window;
- loading supported earlier state formats, or clear refusal with a recovery path;
- isolation of unrelated items from one item's failure;
- protection of other tasks' in-flight work from user actions.

Record evidence or justified non-applicability for each lens. Use the owning
milestone's existing severity rules, review counter and limit; fixes require
subsequent review. This does not reopen frozen records or create an additional
unbounded gate.

## Milestone review procedure

When the last open row in a milestone's status file closes as `[+]`, `[X]`, or
`[-]` during an agent session, perform the review before ending the turn and
before moving to the next milestone. A `[-]` row counts as closed only when its
notes identify the consumed attempt or supersession and its accepted successor:

1. Re-read the milestone scope and acceptance criteria here. Confirm the code or
   docs meet the acceptance line; do not rely on the status file alone.
2. Run the required verification before review, including proportionate checks
   for affected consumers and any applicable compatibility, migration,
   rollback, security, concurrency, or failure paths.
3. Run a bounded deep-review and fix gate using the review finding severity
   context above.
   - The initial deep-review pass is iteration 1. Read the persisted count and
     findings first. Record the iteration as started before review; resume an
     interrupted pass at that same number. Runtime round limits are separate.
     Pin the milestone's base commit, inspect the full diff including staged,
     unstaged and relevant untracked work under the commit policy, read the
     `git log` range, and in iteration 1 review the full milestone diff for
     correctness, regressions, failure semantics, boundary drift, stale docs,
     missing tests and test-policy compliance. Review acceptance fidelity
     separately: requirements missing or partial, behavior nobody asked for,
     and requirements implemented wrongly,
     each quoting its acceptance line. Record findings grouped by concern.
     For the designated integrated-review owner, iteration 1 also performs
     [Integrated closure review](#integrated-closure-review) across the recorded
     contributing scope and starting/final states. Its own milestone base alone
     is insufficient. Use the full-implementation fallback when that baseline
     cannot be reconstructed; keep this within the same iteration and limit.
     An empty implementation diff still needs acceptance review; do not
     manufacture changes. Lenses are coverage obligations: combine them or
     run batches within host capacity. When an interactive request selects
     `MODEL_POLICY`, follow the Goal/Next bundled model-policy reference for
     fresh read-only whole-milestone reviewers; the owner alone records results
     and fixes under `DEFAULT`. Absence preserves host model settings.
   - Record the iteration number and findings in the current status notes so a
     continuation cannot reset the counter. Record observed review start and end
     times here when available; unknown boundaries remain unknown. The gate
     passes only under the pass condition below. When blocking findings exist
     and the current iteration is below the approved review limit, fix every
     blocking finding in the current milestone, rerun affected verification, and
     begin the next iteration.
   - Iteration 2 and later review only each blocking finding of the previous
     iteration (is it fixed?), every change since the state the previous
     iteration reviewed, including non-blocking fixes, and the direct
     consumers of that changed code. Do not sweep the whole milestone again.
     Fresh reviewers receive the earlier findings and this narrowed scope.
     Record each iteration's reviewed state: the full `HEAD` commit ID and, when
     uncommitted work is in scope, a saved copy of the reviewed diff and its
     hash in ignored scratch. If that state cannot be reconstructed, review the
     full milestone diff instead. This holds under every commit policy.
   - A task review covers that task's diff (its own commit when commits are per
     task) and passes with no blocking finding.
     For a one-task milestone, one review may satisfy both task and
     whole-milestone review only when it covers the complete milestone scope and
     acceptance, required gates have passed, and all independence, model and
     reviewed-state requirements are met. Record it once as the milestone's
     initial iteration. Later fixes retain the normal verification and review
     requirements.
   - P2 and Lower findings never block on their own. For each one, choose to
     fix now when the fix is local, cheap and in scope, or when later work
     builds on the defect (a contract or interface, a persisted format such as
     a schema, ledger or wire format, a public API, or tests encoding the
     behavior); to carry it in [Open review findings](#open-review-findings); or,
     for Lower only, to decline with a one-line rationale.
     The execution owner chooses the disposition in the iteration that found it.
     When judging whether a fix is cheap, count the additional verification and
     re-review it would require.
   - Any change made in response to a review, blocking or not, is verified and
     reviewed by a later iteration before closure. Recording findings,
     dispositions, review counters, reviewed state, register rows and owner
     notes is not a review change; code, test, configuration and substantive
     documentation changes are. An iteration with only non-blocking findings
     ends one of two ways: (a) carry or decline them without changing code, and
     the gate passes; or (b) apply fix-now changes, rerun affected verification
     and run the next iteration over those changes, which counts toward the
     limit.
   - The gate passes with no blocking finding in scope, every earlier blocking
     finding fixed, and no unreviewed review change.
   - A carried P2 still unfixed when its fix owner's review, or a later
     iteration, examines it becomes blocking.
   - Resolve `REVIEW_MAX_ITERATIONS` from the human-approved interactive request,
     default 10, independently of commit policy. It must be a positive integer.
     Project caps use `REVIEW_MAX_ITERATIONS` in `tech-stack.md` verification
     standards; milestone caps use that field in the owning specification.
     Use the minimum applicable cap. Legacy fixed-cap prose remains binding
     until explicit human adoption; surface conflicts before dispatch. Persist
     the effective limit, approval source and counter; resumes, repairs and
     policy changes never reset them. Only explicit human approval
     can raise the ceiling; an extension preserves iterations already consumed.
     Python API execution retains its existing limit of 10.
   - Run at most `REVIEW_MAX_ITERATIONS` iterations (default 10); a session or
     reviewer change does not reset the counter. On the final allowed iteration
     make no further review change;
     carry every non-blocking finding, and one that later work builds on names
     that work as its fix owner, which fixes it before building on it. If a
     blocking finding remains, add `[!]` review rows recording the remaining
     findings and iteration-limit blocker. Do not start another automatic
     fix-review cycle or move downstream; stop and ask for user direction.
   - Carry a non-blocking finding forward only in the open review findings
     register, with its fix owner and rationale.
4. Reconcile the memory bank. Update `product.md` if the milestone changed
   product scope, domain terminology, concept relationships, or business
   invariants. Update `architecture.md` or `tech-stack.md` if it changed
   boundaries, dependencies, commands, data flow, or runtime assumptions.
   Then run an environment retro on mistakes found during the milestone:
   mechanical issues become proposed deterministic checks; judgement issues
   become lessons or review rules. Include missing navigation or information and
   instructions that change nothing. Report these candidates by severity for a
   later approved proposal; create no unapproved task rows.
5. Check `tabilet/evolution/`. Add the next `prompt-vN.md` and `result-vN.md` only when
   product direction, architecture boundary, milestone target, or public/private
   contract direction materially changes.
6. Revisit candidate directions affected by the milestone. Update their reason
   or trigger; when a trigger is now true, propose a reconciled milestone and
   obtain approval before allocating its permanent ID and status file.
7. After the gate passes, reconcile affected active downstream dependencies and
   acceptance against the delivered outcome. Then consolidate and retire under
   the procedure below. During an ordered goal, the goal protocol finishes its
   downstream reconciliation before performing this retirement step.
8. Check the retirement links and record, and run required verification again.
   Under a test policy, a class O gate may reuse its result when nothing it
   reads has changed since it passed; if that is unclear, rerun it. Class R checks
   follow their own authority. State a reuse in the retired record's
   `**Verification.**` when writing it; report a rerun made after freezing in the
   step 9 summary, never in the frozen record. Then commit substantive closure
   changes under the governing commit policy.
   Do not create an extra milestone commit when the review changes nothing.
9. Report a short review summary: what was verified, the review-fix iteration
   count, what memory-bank files changed, any review commit, and whether an
   evolution bump was made. Include the retired record and durable lessons.
   Distinguish elapsed span, command execution, review intervals, rework and
   owner waits, identifying overlaps and capture gaps. Do not add overlapping
   intervals or infer model work from unexplained elapsed time. Explain material
   estimate overruns without skipping checks or accepting unmet requirements.
   This requires no new ledger, recorder or audit opt-in.

## Goal lease cleanup

When a goal uses external lease worktrees, follow the selected goal protocol's
cleanup gate. Remove one only after recorded successful closure, matching
ownership, no active writer, verified integration and a clean worktree. Inspect
ignored data as well as tracked changes. Before freezing closure records,
preserve required qualification/recovery artifacts in an approved durable
location with their hashes and citations. Never rewrite frozen citations or
delete their required evidence; preserve and report uncertain leftovers.
This rule does not authorize cleanup of existing leases during an upgrade.

## Long-term memory and retirement

This project retires a milestone automatically after closure. “Automatically”
means the agent performs this procedure during the milestone review workflow
above, including when using `memory-bank-next` or `memory-bank-goal`. There is
no background process or separate archive invocation. Individual completed,
cancelled, or closed-historical rows remain in their active status file until
the whole milestone qualifies; unresolved work or missing closure evidence
keeps it active. Terminal rows alone do not prove acceptance.

Existing projects adopt this contract explicitly, with a compatible API runner
if used; upgrading installed skills alone does not merge project instructions
or move files. An explicit cleanup request may retire older closed milestones
only when their closure evidence is available, either a recorded review under
this contract or the legacy closure described below.

### Consolidate before retiring

Keep current facts in product, architecture, and stack documents. Maintain
[lessons.md](lessons.md) for applicable lessons and decision rationale with
evidence links; merge duplicates and avoid a chronological session log. Maintain
relevant lessons during ordinary work, not only at closure, and keep them active
while applicable even after their supporting milestone retires. This removes
accumulated history from active context, not a fixed number of tokens or files;
genuinely active work and useful knowledge can still grow.

Before materially superseding or removing knowledge from those documents,
append the old wording to `tabilet/docs/history/knowledge.md`. Use a unique, descriptive
dated heading, the original document and heading, retirement reason, supporting
evidence, and a link to its replacement (or an explicit reason there is none).
Preserve the old excerpt in a fenced markdown block. This applies outside
milestones too. Create this journal only when needed, link it from the history
index, and append corrections rather than rewriting old entries. Routine edits
need no journal entry; Git, when present, holds intermediate revisions.

`AGENTS.md` is not a progress log. Closure and retirement never append accepted,
retired, or dated paragraphs to it. Change it only when a command, boundary, or
rule changes, replacing the affected text. Keep it under 28 KiB with its
bootstrap sections, hard rules, and work cadence first: some agent hosts load
only the first 32 KiB of project instructions and silently drop the rest.
Move superseded text out through the knowledge journal above.

Consolidation is ordinary project maintenance. A separate context snapshot is
optional and never a prerequisite for retirement; the archive skill's clean
baseline rule must not force commits or interrupt a no-commit goal.

### Retire a closed milestone

1. Except for the authorized rowless-option withdrawal in
   [milestone families](#milestone-families), require a passed review within the
   persisted approved review limit (within the project cap of 10), recorded
   verification, consolidated knowledge, and reconciled downstream work. No
   `[ ]`, `[~]`, or `[!]` row may remain. Every `[-]` row names its accepted
   successor. A cancelled or superseded milestone also needs an authorized
   disposition; it must not be described as delivered acceptance.
2. Create `tabilet/docs/history/status-<LANE><NN>.md` for a root, or retain a
   child's original amendment/option filename under `tabilet/docs/history/`.
   Apply the child source-path rules in [milestone families](#milestone-families).
   Use the envelope below and keep the full final specification and status
   document in separate literal markdown
   fences, including all task text, notes, acceptance, and review evidence.
   Choose fences longer than any fence in the source. Original relative paths
   inside these literal documents retain their source-document meaning.
3. Add one history index row using `Milestone | Outcome | Retired | Record |
   Summary`; the ID, outcome, date, and record link must match the envelope.
   Outcomes are `completed`, `cancelled`, or `superseded`. The record link is
   relative to the index, for example `[M01](status-M01.md)`.
4. For every recorded test waiter, retarget its **Test waiter ceiling references**
   entry in `tech-stack.md` to the frozen status evidence before deleting the
   active source. Verify the link and preserved original value, cumulative
   doublings and ceiling; missing or conflicting evidence pauses retirement.
   Remove the active status file, specification section, and active index row.
   Before removal, validate every envelope field and compare both retained
   documents with their complete active sources. For Git evidence, use the
   literal full output of `git rev-parse --verify HEAD`, never an abbreviated
   hash from a log display. Stop with the active sources intact if validation
   fails; a malformed retired record is not completed closure.
   Keep one link from this file to `../docs/history/index.md`. Repair maintained
   incoming links and remaining dependencies. Never rewrite frozen snapshots;
   resolve their old paths through the record's original-path metadata.
5. Refresh an existing disposable goal suggestion to contain only remaining
   active work, or remove it when empty. Do not create one without a compatible
   goal protocol. The resolved goal in the conversation remains authoritative
   over its disposable launch input.
6. Verify the record and links before handoff. On interruption, reconcile the
   source and destination before continuing; duplicate IDs or a missing record
   are invalid, and an existing retired record must never be overwritten.

Use this envelope, with actual values. The `Evidence` field is the observed
full Git commit, not a claim that uncommitted work exists in that commit.
`Worktree` is `clean`, `includes uncommitted changes`, or `unversioned`; without
Git both provenance fields say `unversioned`. The date uses `YYYY-MM-DD` in UTC.
Closure metadata precedes the two sections and uses one line per field.

`````markdown
# Retired milestone M01 - <title>

**Milestone.** M01
**Outcome.** completed
**Retired.** <YYYY-MM-DD>
**Source status.** tabilet/memory-bank/status-M01.md
**Source specification.** tabilet/memory-bank/milestone.md#<original-anchor>
**Evidence.** <full commit or unversioned>
**Worktree.** <clean, includes uncommitted changes, or unversioned>
**Review.** passed
**Review iterations.** <positive count within the effective limit, at most 10>
**Verification.** <commands, results, and supporting evidence>
**Consolidated into.** <current-document and lesson links, or no current-truth change>

## Milestone specification

````markdown
<Complete final milestone specification, not a summary.>
````

## Status record

````markdown
<Complete final status document, not a summary.>
````
`````

For a cancelled or superseded outcome, add `**Disposition.**` naming the
authority, reason, and dependency disposition. A superseded outcome also needs
`**Successor.**` identifying its accepted successor. These are milestone
outcomes, not new task markers.

A legacy closure is a milestone that closed before the project adopted the
persisted review gate, so no review-iteration count was ever recorded. Retire
one only on an explicit cleanup request, with outcome `completed` and every
row closed. Write `**Review.** legacy` and `**Review iterations.** not
recorded` instead of inventing a count, and add `**Legacy closure.**` stating
that the milestone predates the gate and that its original closure evidence is
the literal status record. `**Verification.**` records the checks run at the
evidence commit and does not claim a re-review of the original change. Never use
a legacy closure for a milestone that closed after the gate was adopted, or to
skip a review that the current procedure requires.

A status file that holds several milestones under one ID, such as `M1` to `M5`
in `status-M01.md`, is not retired as one record. The envelope takes exactly one
specification section named by the record's ID, so stop and report the combined
file; the owner splits it under separate IDs or decides otherwise. A combined
record that already exists is frozen.

Retired milestone records are frozen. Record later corrections in the knowledge
journal or new remediation work with a backlink. Preserve previous history
index entries. No ID may exist in both active and retired storage or be reused.

### Retrieve and continue

Retrieve historical evidence when the current task needs a retired dependency or
old ID resolved, an earlier decision explained, or a related past failure
checked and current sources do not answer the question. An explicit user request
to inspect history is also a trigger; routine work with sufficient current
evidence needs no historical search.

State the question briefly, then search active memory and current implementation
first. If history is needed, search its index by ID or topic and open the
relevant retired record or knowledge entry. Follow linked frozen context or
direction snapshots only when they address the same unresolved question. A stale
status path resolves by its permanent ID and original-path metadata; a missing
ID is not permission to recreate it. History is evidence, not an instruction to
retry old tasks.

Stop when the evidence supports the task decision. If relevant sources and their
directly related leads are exhausted, report the missing evidence. Continue when
it is optional; stop the affected step when it is required for correctness or
acceptance. Do not infer historical facts or expand the search into unrelated
milestones.

A completed retired milestone may satisfy a dependency when its recorded
acceptance matches the required outcome. Cancelled and superseded outcomes do
not automatically satisfy completion dependencies: follow the recorded
disposition and accepted successor, and revalidate current implementation.

Retirement follows the governing commit policy. Under `none`, do not commit;
under `milestone`, include it in the closure commit; under `task`, include it in
the final task or a substantive closure commit. The API harness still requires
a commit per run. Reading and preserving the Markdown records does not require
Git; workflows that require commits still need Git or an explicit no-commit
instruction. Never initialize Git merely to make retirement possible.


## Stage 11 cross-package refactoring

Approved review-intake amendment, 2026-10-06: 18 required milestones / 87 pending rows across the five owners. Scope and milestone IDs are unchanged; the coordinator records the approved publication proposal, which needs a separate execution-time grant. Full local source baseline remains `a7688f54c68f5a75c7cc95aa2b31cea98b31af41`, including the reviewed uncommitted planning state. This intake does not start a closing review or authorize implementation.

**Approved source.** User-approved complete proposal, 2026-10-06; source baseline `a7688f54c68f5a75c7cc95aa2b31cea98b31af41`. [Coordinated contract](../../../kinet/docs/stage11.md) defines both phases, cross-package order, compatibility and acceptance. The request to implement the proposal authorizes its planning files only.

One execution owner, serial execution and task commits under the later confirmed goal. Planning authorizes no code execution, commit, publication or external operation. Source publication requires separately named authority; a status marker or local build is not publication. Consumers must record exact accepted and published prerequisites before adoption. Default checks are offline, credential-free and model-free. No deployment, live ledger migration, real API/model/mail action or registration change.

### Stage 11 status index

No active UWS milestone remains. Completed IDs and full accepted records stay
reserved in the history index above.

## Stage 11 candidate dispositions

C08 promotes opt-in expression portability. C08/C09 promote the expression/binding subset of a separately pinned conformance supplement; the frozen 1.11 corpus and broader remaining conformance work stay unchanged. M08 promotes only the additive HCL presentation/deprecation subset of interoperability. New grammar, trigger/polling redesign, general diagnostic wire standardization and HCL removal remain deferred.

## Stage 12 browser profiles and legacy cleanup

**Approved source.** User-approved complete STG-12 proposal, 2026-10-09 (Kinet
R65). Source baseline `989e3f2c88cac5c0f5a2911dfe04c36a61e43126`, clean.
[Coordinated contract](../../../kinet/docs/stage12.md) defines the order,
triggers, compatibility and acceptance. The request authorizes planning files
only.

**Execution rules.** One coordinator, scoped eligible leases and serialized integration; commit policy
comes from the later confirmed goal. Source publication requires separately
named authority. Consumers record exact accepted local Kinet prerequisites and accepted,
independently published sibling prerequisites before adoption. Default checks are offline.

### Stage 12 status index

| ID | Milestone | Status | Depends on |
|---|---|---|---|
| C11 | [HCL input removal version (conditional)](status-C11.md) | Withdrawn `[X]`; deferred intent STG-13; not delivered | Historical only; no dispatch: Clean Kinet:M54; accepted Udon:M54; OpenUdon:A32 |

### C11 — HCL input removal version (conditional)

**Disposition.** Withdrawn from Stage 12 by owner approval on 2026-10-25; all original rows `[X]`, review 0/10 unchanged. Deferred intent: Kinet STG-13, not an executable successor. Original scope/acceptance/dependencies below are preserved historical requirements, not dispatch instructions.

**A32 reconciliation.** Source `d339d6879eee21b82e31d39e88ed27dd89299a04` and normal
closure `c8ae90b0a802f4c8c57d7dcd226f45ca9a7739a5` are accepted/published and
independently verified. A32 removes the private/CLI and owned HCL-input closure while preserving public APIs
and history readers. C11.3 checks the retained public SDK through its existing
adapted disposable fixture. A32 qualification does not qualify C11: clean
Kinet:M54, accepted/published Udon:M54 and verified A32 normal closure
publication remain dispatch gates. Rows stay pending and review0; no trigger,
ordinary adoption or global HCL-free claim is added.

**Stage/owner.** STG-12 Phase C; UWS. Dispatch priority position 17/19.

**Trigger.** A clean Kinet:M54 and an accepted, published Udon:M54.

**Scope.** Under UWS 1.13 §12.1 remove all core HCL input entrypoints and the
complete legacy codec, including Horizon-backed marshaling and deprecated
`hcl.Import`. Supply bounded JSON/YAML-only `CanonicalJSON(context.Context,
Source)` preserving numeric lexemes and complete values. Prove core HCL-free
selected/compiled closures and explicitly adapted disposable consumer fixtures
before publication; M86/M55 own ordinary published adoption afterward.

**Acceptance.** The core accepts no HCL input. The maintained `uws/hcl`
Render/Verify module remains independent; numeric/extension view fixtures pass.
Adapted consumer fixtures build before publication, and earlier versions stay
immutable. Udon native HCL dependencies are outside the core-removal claim.

**Downstream.** APItools:M86 and Kinet:M55.

**Tasks/review.** [status-C11.md](status-C11.md), 4 rows, review 0/10.

**Stage 12 candidate dispositions.**

- **Promoted.** The browser-profile shape subset (C10) and the HCL input removal
  deferred in Stage 11 (C11, conditional). The maintained HCL renderer is kept.
- **Unchanged.** Other candidates, including the UWS 2.0 expression redesign,
  interoperability formats and browser text-safety/default migration.

**Depends on.** Kinet:M54, Udon:M54, OpenUdon:A32. All required prerequisites must have
accepted closure at exact revisions; sibling producer adoption also needs
independently verified publication. A priority position never supplies authority.

**Downstream impacts.** APItools:M86?, Kinet:M55?.

**Write set.** The owning `uws/` package's implementation, tests, ordinary
documentation, manifests and qualification outputs only as required by this
milestone's existing scope, plus `tabilet/memory-bank/status-C11.md` in its
assigned worktree. Excludes `AGENTS.md`, `tabilet/GOAL.md`, shared memory-bank
files, other statuses, evolution, stages, history/knowledge, the package audit
database/sidecars, coordination docs and launch input. The coordinator alone applies shared-memory and closure
changes serially; no child writes a sibling repository or user ledger.

**Contracts read.** Immutable exact prerequisite artifacts listed above, the
M51 native-owner-reviewed contract/fixtures when applicable, the assigned
package baseline and frozen shared-memory/consumer snapshots captured at
dispatch. Cross-package checks use read-only exact snapshots or approved
published module inputs, never changing sibling checkouts. Record full source,
artifact and fixture hashes in the later execution brief; contract drift pauses
affected leases for coordinator reconciliation. Existing no-workspace/no-directory
substitution requirements for ordinary published adoption remain in force.

**Parallel-safe.** no. Execute sequentially; this milestone is on a required integration/contract chain.
At most one live milestone per package. All tests use private lease ports,
disposable stores/caches/browser profiles and unique output directories.

## Stage 12 frozen consumer input checkpoint — 2026-10-09

C10's status records exact Kinet:M51.3 contract/fixture input at `589b844628b358167fe0a0137eded11c1028875c`.
M51 whole acceptance, producer qualification and independently verified
publication remain required at their existing gates. No row or review starts;
local-only source work grants no publication, browser or live authority.

**Accepted local M51 prerequisite.** [Retired M51](../../../kinet/tabilet/docs/history/status-M51.md) at observed task/review evidence `33980aafdc614424f61c32a2d79171689c7952bc` (reviewed implementation874c89e, declared coordinator closure) qualifies the unchanged frozen consumer manifest0c445a5c…. Browser qualification1+3 is consumed. This producer remains pending with its original row count/review counter; exact accepted publication and its own browser authority, where required, remain separate.

## M11 - Documentation Currency and Post-1.8 Coverage Refresh

**Stage/owner.** Implicit single stage; UWS (`M` lane).
**Review intake.** `UWS Docs Site Review — v1.8 to v1.13.0 Coverage & Currency` (2026-11-27; source priority `not supplied`; stated baseline and revalidation `6d049a0c2909b3b0c956e379083c4e3ae5bfaefb`, clean working tree; owner-approved reconciliation on 2026-11-27). Confirmed P2 findings `F01`–`F04`; `F05` (Lower) deferred to Candidate Directions. Ordinary review intake, not a closing review-fix iteration.
**Lineage.** Remediates documentation currency and post-`v1.8` coverage drift against retired records [M01](../docs/history/status-M01.md), [B01](../docs/history/status-B01.md), [B02](../docs/history/status-B02.md), [C03](../docs/history/status-C03.md)–[C10](../docs/history/status-C10.md), [M05](../docs/history/status-M05.md)–[M09](../docs/history/status-M09.md), and [C12](../docs/history/status-C12.md) without reopening completed history.

**Depends on.** none
**Downstream impacts.** none
**Parallel-safe.** no
**Contracts read.** [versions/1.13.0.md](../../versions/1.13.0.md), [versions/browser.1.10.md](../../versions/browser.1.10.md), [versions/browser-authentication.1.1.md](../../versions/browser-authentication.1.1.md), [versions/browser-registration.1.2.md](../../versions/browser-registration.1.2.md), [versions/CHANGELOG.md](../../versions/CHANGELOG.md), [mkdocs.yml](../../mkdocs.yml), and existing `docs/*.md`.
**Write set.** `docs/*.md` (feature/guide pages, `docs/index.md`, `docs/workflow-authoring.md`, and new Browser Capability & Authentication guide), `mkdocs.yml`, `tabilet/memory-bank/tech-stack.md` (`## Documentation` if nav/pages change), `tabilet/memory-bank/status-M11.md` (and `tabilet/memory-bank/milestone.md` at closure/retirement). Preserves `versions/**`, `schemas/**`, Go packages, `hcl/`, `.github/workflows/**`, `docs/CNAME`, and `docs/browser-capability-goal.md` (retained for historical link stability).

**Scope.** Bring the `docs/` MkDocs site uniformly in sync with UWS `1.13.0` and all major features/profiles shipped since `v1.8`:

- (`F01`, P2) Update stale current-version prose (`1.12`, `1.9`, `1.7.0`) and `versions/1.12.0.md` links to `1.13.0` across `docs/01`–`03`, `06`–`07`, `09`, `content-trust.md`, `expression-reference.md`, `future-source-profiles.md`, and `workflow-authoring.md` while preserving historical version-specific sections.
- (`F02`, P2) Replace stale mid-milestone wording in `10-Interchange-Formats.md` (M08.3/M08.4 "pending"), `expression-reference.md` (C08.4), and `binding-reference.md` (C09.2/.3), and summarize M09's bounded HCL lexer/depth-100 hardening in `hcl-presentation.md`.
- (`F03`, P2) Add UWS `1.12` operation `effect` and `pending` step coverage to `01-OpenAPI-Operation-Binding.md` and `02-Six-Structural-Constructs.md`, and refresh `workflow-authoring.md` for `1.10`–`1.13` authoring (`effect`, `pending`, `$response.body.<path>`, `$batchIndex`, sibling failure cancellation, and HCL presentation note).
- (`F04`, P2) Add a user-facing Browser Capability Profiles (`1.5`–`1.10`) & Browser Authentication (`1.1`) guide, update `mkdocs.yml` `nav` (preserving `docs/browser-capability-goal.md` as historical reference), and align `docs/index.md` Reference/Start Authoring links with `mkdocs.yml` (`browser-authentication.1.1`, `hcl-presentation.md`, `expression-reference.md`, `binding-reference.md`).

**Acceptance.**

- `PYTHONPATH=.pylibs python3 -m mkdocs build --strict` and `git diff --check` pass; `versions/**`, `schemas/**`, Go packages, `hcl/`, and `docs/CNAME` remain unchanged and passing.
- Targeted checks across `docs/` find no stale claim calling `UWS 1.12`, `UWS 1.9`, or `UWS 1.7.0` the current core contract, no `versions/1.12.0.md` reference where current `1.13.0` is meant, and no stale M08/C08/C09 pending/in-flight claim.
- `01-OpenAPI-Operation-Binding.md`, `02-Six-Structural-Constructs.md`, and `workflow-authoring.md` cover `1.10`–`1.13` authoring capabilities (`effect`, `pending`, `$response.body.<path>`, `$batchIndex`, sibling cancellation) accurately against `versions/1.13.0.md`.
- A user-facing Browser Capability Profiles (`1.5`–`1.10`) & Browser Authentication (`1.1`) guide is in `mkdocs.yml` `nav`, `docs/browser-capability-goal.md` remains intact for historical reference, and `docs/index.md` Reference/Start Authoring links match `mkdocs.yml`.

**Verification.**

- Class O checks: `PYTHONPATH=.pylibs python3 -m mkdocs build --strict`, `git diff --check`, and root Go required gates (`GOWORK=off GOPROXY=off GOTOOLCHAIN=local go build ./...`, `go vet ./...`, `go test -count=1 ./...`, `go test -race -count=1 ./...`) per [tech-stack.md](tech-stack.md#verification-commands), plus targeted stale-version and link searches across `docs/`. Note: `M11` is docs-only; if local `hcl/` `GOPROXY=off` still lacks cached `github.com/OpenUdon/uws v0.0.0-20261006181058-6a267306032e`, closure requires either populating that Go module cache or explicit owner gate-replacement approval at closure. Deployment push (`git.push`) to publish refreshed docs to `https://uws.kinet.com/` is separate unless explicitly requested.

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
```

**Tasks/review.** [status-M11.md](status-M11.md), 4 pending rows, review `0/10`.
