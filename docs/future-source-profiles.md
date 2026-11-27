# Future Source Profiles

This note records source-profile roadmap material around UWS 1.3 and later, and
separates import/advisory tooling features from normative UWS source types. It
is explanatory documentation; the normative wire contract lives in the versioned
specification and JSON Schema.

## Status And Normativity

This document is not part of the normative UWS 1.13.0 wire contract. The published
UWS 1.13.0 source description types are `openapi`, `google-discovery`,
`aws-smithy`, `asyncapi`, `graphql`, `openrpc`, `grpc-protobuf`, `odata`, and
`browser-profile`; missing `sourceDescriptions[].type` still defaults to
`openapi`.

The `v0.1.x` labels below are implementation-roadmap labels. They do not define
released UWS versions, JSON Schema changes, Go model changes, or new validator
behavior by themselves. AsyncAPI has graduated into UWS 1.3; GraphQL, OpenRPC,
gRPC/protobuf, and OData have graduated into UWS 1.4; browser capability
profiles have graduated into UWS 1.5 (`browser-profile`), whose latest separate
sub-spec is `versions/browser.1.10.{json,md}`. Ansible modules
graduated into UWS 1.6 (`ansible-module`) and were **withdrawn in UWS 1.7**;
`versions/ansible.1.0.{json,md}` remains only as historical UWS 1.6 material.
UWS 1.7 and later define no replacement Ansible operation profile.

Examples in this note are illustrative roadmap or historical shapes unless a
section identifies released behavior. Pre-1.5 documents that need browser/UI
work used extension-owned operations with `x-uws-operation-profile`; UWS 1.5+
documents should use the first-class `browser-profile` source type instead.

The current UWS model remains source-document-first:

- OpenAPI, Google Discovery, AWS Smithy, AsyncAPI, GraphQL, OpenRPC,
  gRPC/protobuf, and OData describe API, RPC, or event source contracts.
- UWS describes workflow structure, operation binding, request values, outputs,
  triggers, and control flow.
- Non-HTTP behavior is represented by extension-owned operations and named
  operation profiles.

Future source-profile tracks are listed separately:

| Track | Theme | Purpose |
| --- | --- | --- |
| UWS 1.1-compatible tooling | Import and advisory evidence | Use Dropbox Stone, Postman Collection, RAML, and API Blueprint as local source evidence only after conversion to OpenAPI or as review-only metadata. |
| `v0.1.3` | AsyncAPI source profiles | Graduated in UWS 1.3 for event, message, and subscription contracts when a provider publishes AsyncAPI. |
| UWS 1.4 source profiles | Formal API source families | Graduated `graphql`, `openrpc`, `grpc-protobuf`, and `odata` as normative source type values. |
| UWS 1.5 source profiles | Browser capability profiles | Graduated `browser-profile` as a normative source type, with the heavier sub-spec published separately as `versions/browser.1.5.{json,md}`. |
| UWS 1.6 source profiles | Ansible module source profiles | Graduated `ansible-module` in 1.6 and **withdrew it in 1.7**: the managed host does not expose a collection module as a pre-existing named operation, so the argspec describes client-supplied implementation rather than a remote capability. UWS 1.7 defines no replacement; `versions/ansible.1.0.{json,md}` remains historical 1.6 material. |

## Source Type Admission Criteria

This is the standing test for whether a candidate family becomes a first-class
`sourceDescriptions[].type`. It governs the per-family graduation sections below,
which record how each admitted type satisfied it.

A family qualifies when there is a portable, machine-readable document that:

1. **Names operations.** A value can be written as `sourceOperationId`, and a
   `sourceOperationRef` JSON Pointer fragment can address it. A document that
   describes *types*, *shapes*, or *desired state* rather than invocable
   operations does not qualify, however well specified it is.
2. **Materializes a reviewable operation contract.** A portable artifact is
   available before execution and preserves enough operation, parameter, and
   result semantics for a human and tooling to determine what will be invoked.
   A live catalog may satisfy this criterion when it can be captured completely
   into such an artifact; the artifact need not originate as a static file.
3. **Binds that contract to executable capability and detects drift.** The
   artifact has identity, pinning, freshness, and revalidation semantics that
   let a runtime establish that the reviewed operation still describes the
   capability it is about to invoke. Merely serializing a live catalog makes it
   diffable, but does not by itself settle this binding.
4. **Describes operations the remote party implements.** The document is a
   contract for something that exists on the other end of the call. UWS is a
   client-side workflow and a source description is a server-side contract; the
   pairing only holds when the far end actually implements the named operation.
   A document describing code the *client* ships to a target is a library
   manifest, not a source contract, however well specified it is.

Whether the document is **provider-published** or **author-asserted** is a
quality tier, not a gate. Both can qualify; provider-published contracts are
stronger because the operation semantics are maintained by the party that
implements them. This is the real reason `browser-profile` is the weakest
first-class source type: not because it fronts a UI, but because its contract is
author-asserted rather than published by the target.

Three shapes are disqualifying, and each has an existing home:

- **Names types, not operations.** Declarative resource models publish a schema
  per resource *type* while leaving create/read/update/replace semantics to a
  plugin that decides them at diff time against recorded state. Supplying the
  missing operation roles is authoring work, not source metadata, so these are
  lowered into API source types rather than becoming a source type. Terraform
  and OpenTofu are the reference case: `ramen convert tf` emits `aws-smithy`,
  `google-discovery`, or `openapi` bindings, and the create/read/delete roles it
  needs are authored in the converter's own mapping metadata. Puppet, Chef,
  systemd units, and Kubernetes CRDs sort the same way.
- **Data, not operations.** A file is an input or output of a workflow, not a
  source of operations — there is no `sourceOperationId` to write for a PDF or a
  spreadsheet. Reading one is a `uws.runtime.1.0` `fileio` operation; processing
  one through a service is an ordinary API source binding.
- **Client-shipped code.** Where the client delivers the implementation to the
  target and runs it there, the far end does not expose the named operation as
  a pre-existing capability. Ansible is the reference case: `ansible-doc --json` is a genuine
  machine-readable operation contract, but it is published by the collection
  maintainer and describes a module the control node copies onto the host. That
  is a client-side library manifest. These do not belong in
  `sourceDescriptions`; UWS 1.7 and later do not standardize an Ansible replacement.

Opaque executables — shell and Python scripts, spreadsheet macros, arbitrary
commands — fail the first criterion outright: there is no published contract to
bind to. They are represented by `uws.runtime.1.0` (`cmd`, `ssh`, `fnct`), which
is the deliberate floor for work whose only reviewable artifact is the command
string itself.

### Which criterion fails determines where the family belongs

Failing the test is not a single outcome. Each criterion fails for a different
reason, and the reason routes the family to a different part of UWS. A candidate
that clears every criterion is the only one that becomes a
`sourceDescriptions[].type`.

| Criterion that fails | Why | Where the family belongs |
| --- | --- | --- |
| 1 — no contract exists at all | Nothing published to bind to | `uws.runtime.1.0` floor (`cmd`, `ssh`, `fnct`) |
| 1 — names types, not operations | Operation roles are authoring work, not source metadata | Lowered into API source types by a converter |
| 1 — data, not operations | A file is a workflow input, not a capability | `uws.runtime.1.0` `fileio`, or an API source that processes it |
| 2 — catalog cannot be materialized | No portable artifact preserves enough operation semantics for review before execution | Product-owned capture or conversion tooling until an artifact exists |
| 3 — artifact cannot be pinned or revalidated | A reviewable snapshot exists, but binding, freshness, or drift detection is unproven | Product-owned operation-profile experiment; consider a supplement only after multi-consumer evidence |
| 4 — client ships the implementation | The far end exposes no pre-existing capability | Conversion or advisory tooling, never a binding |
| None | — | A first-class source type |

Criteria 2 and 3 are deliberately separate. Capturing a complete live catalog
can produce a reviewable and mechanically diffable artifact, satisfying
criterion 2, while still leaving no portable rule for proving that the snapshot
matches the server about to execute it. That unresolved identity/freshness
binding fails criterion 3. The first response is a product-owned experiment,
not automatic publication of a UWS supplement. The worked evaluation is in
[MCP Tool Calls](mcp-tool-calls.md).

Applied to families evaluated so far:

| Candidate | Names operations? | Contract source | Result |
| --- | --- | --- | --- |
| OpenAPI, Google Discovery, AWS Smithy, AsyncAPI, GraphQL, OpenRPC, gRPC/protobuf, OData | Yes | Provider | First-class, strong |
| Ansible modules (`ansible-doc --json`) | Yes, but the host implements none of them | Collection maintainer, not the target | **Not supported in UWS 1.7+** |
| Browser capability profiles | Yes | Author-asserted | First-class, weak |
| MCP tools (`tools/list`) | Yes; the live server implements them | Live server catalog; no standardized pinned, freshness-bound Tool artifact | Product-owned operation-profile experiment |
| Salt execution modules | Yes, but client-shipped like Ansible | Collection maintainer | Not a source; operation profile |
| Terraform / OpenTofu, Puppet, Chef, systemd units, Kubernetes CRDs | No — names types | Provider | Not a source; lower into API source types |
| Shell/Python scripts, spreadsheet macros | No — no contract | None | `uws.runtime.1.0` (`cmd`, `ssh`, `fnct`) |
| PDF, spreadsheet, and other data files | No — data | Not applicable | `uws.runtime.1.0` (`fileio`), or an API source |

Meeting the criteria makes a family *eligible*, not scheduled. Graduation also
requires that multiple runtimes need interoperable interchange rather than
product-owned extension fields, and that a candidate's remaining design points
are settled — see the per-family criteria and graduation records below.

For MCP, a future source type could theoretically bind either an upstream MCP
manifest or a proven UWS-defined reviewed snapshot with portable identity,
freshness, and drift semantics. Upstream standardization is preferred because
the server implementer can publish the contract, but it is not the only possible
route. Neither route is established by the current OpenUdon experiment proposal.

## UWS 1.1-Compatible Import And Advisory Features

UWS 1.1 remains OpenAPI-bound at the wire level. That makes Dropbox Stone,
Postman Collection, RAML, and API Blueprint useful UWS 1.1-compatible tooling
features only when they are converted or lowered into reviewed OpenAPI, or when
they remain non-executable review evidence next to a UWS package. They are not
UWS 1.1 `sourceDescriptions[].type` values.

The intended posture is:

| Source family | UWS 1.1-compatible posture |
| --- | --- |
| Dropbox Stone | Official Dropbox source metadata and advisory-overlay provenance. Use reviewed Stone-derived OpenAPI-shaped output when available; do not treat Stone itself as an OpenAPI document. |
| Postman Collection | Local client/workspace evidence. Convert only when provenance proves provider ownership and useful API completeness; otherwise keep advisory. |
| RAML | Local API description evidence. Convert to OpenAPI when methods, resources, parameters, bodies, schemas/examples, auth hints, and provenance survive review. |
| API Blueprint | Local documentation-oriented API description evidence. Convert only when Markdown ambiguity and missing schema/auth detail do not make the OpenAPI output misleading. |

This keeps UWS 1.1 useful for import workflows without changing its source
description enum. The executable UWS package still binds to OpenAPI after
conversion, or it treats the artifact as advisory review evidence outside the
wire contract.

## Adopted in UWS 1.4: Source Family Baseline

UWS 1.4 is strict: the adopted source families are `graphql`, `openrpc`,
`grpc-protobuf`, and `odata`. Each source type has a clear operation selector
model, source-owned request/response or message metadata, parser/index evidence
or a bounded tooling path, and a runtime path that can consume the source
semantics without flattening important behavior into a weaker OpenAPI-shaped
approximation.

The preferred evaluation order is:

| Priority | Candidate | UWS posture |
| --- | --- | --- |
| 1 | GraphQL SDL or introspection | Strong first-class candidate. GraphQL has operation, type, variable, query, mutation, and subscription semantics that are not well represented by pretending every operation is REST. |
| 2 | OpenRPC | Strong first-class candidate for JSON-RPC services. Method names, params, and result schemas map cleanly to source operations and request bindings. |
| 3 | gRPC / Protocol Buffers | Strong first-class candidate for service/method/message contracts, especially internal service automation. Runtime execution remains implementation-owned. |
| 4 | OData CSDL | Enterprise candidate for entity sets, actions, functions, query semantics, and metadata-driven application APIs. It should preserve OData semantics instead of hiding them behind generic REST overlays. |

This ordering keeps UWS source-document-first. Provider-owned or protocol-owned
contracts should come before inferred browser/network traces. Import/advisory
formats such as Stone, Postman Collection, RAML, and API Blueprint stay on the
UWS 1.1-compatible tooling path unless a later roadmap explicitly reopens them.
Browser profiles remain useful for UI-only workflows, but they are weaker than
formal API source documents and should not lead the next source-type expansion.

### UWS 1.4 Shape

At a high level, UWS 1.4 is a source-family expansion, not a replacement for
the UWS 1.3 model. The shape is:

- Add narrowly scoped source description types for the graduating formats:
  `graphql`, `openrpc`, `grpc-protobuf`, and `odata`.
- Keep source documents authoritative for protocol-specific semantics: GraphQL
  owns schemas and variables, OpenRPC owns JSON-RPC methods and params,
  protobuf owns services and messages, and OData owns entity/action/query
  metadata.
- Keep UWS operations bound through the existing selector pattern where
  possible: `sourceDescription` plus `sourceOperationId` or
  `sourceOperationRef`, with source-aware tooling validating whether a selector
  resolves to a supported operation/method/action.
- Keep request values in UWS. The source profile describes where values belong
  and what shapes they may take; the workflow supplies inputs, dependencies,
  constants, and data flow.
- Keep runtime transport, authentication, credential lookup, channel setup, and
  side-effect execution outside the UWS wire contract.
- Treat Stone, Postman/RAML/API Blueprint importers, and browser/network
  capture as advisory or conversion evidence unless a later roadmap explicitly
  promotes one of them to a source profile.

This keeps the public contract incremental: UWS gains stronger source bindings
for well-known API families while avoiding a generic "anything captured from a
tool becomes a workflow contract" model.

### Source-Type Notes

GraphQL needs selectors for a named or embedded query, mutation, or
subscription and request bindings for variables. The GraphQL schema owns object
types, input types, enum values, nullability, and field selection constraints;
UWS owns workflow structure, variable values, dependencies, and output routing.

OpenRPC needs selectors for JSON-RPC method names or refs. The OpenRPC
document owns method params, result schemas, errors, servers, and security
metadata when available; UWS owns param values and workflow orchestration.

gRPC/protobuf needs selectors for service/method names or descriptors. The
protobuf descriptor owns services, methods, messages, streaming shape, and field
types; UWS owns request values, step dependencies, and outputs. Runtime
implementations own channel credentials, transport configuration, and invocation.

OData needs selectors for entity-set operations, functions, and actions.
The OData metadata document owns entity types, navigation properties, functions,
actions, and query semantics; UWS owns selected action/query inputs and workflow
structure.

Browser and network capture should record provenance and review evidence only.
It may help produce or validate an API source document, but UWS should not treat
captured requests as a provider contract unless a future profile format defines
portable target, action, safety, expiry, and revalidation semantics.

## Adopted in UWS 1.3: AsyncAPI Source Profiles

AsyncAPI covers a class of provider contracts that OpenAPI does not model well:
events, subscriptions, message channels, and asynchronous request/reply flows.

The design goal is to keep the same source-document boundary:

- AsyncAPI owns channels, messages, protocols, bindings, payload schemas, and
  security.
- UWS owns which message operation participates in a workflow, how data flows
  between steps, what trigger starts execution, and how structural control flow
  proceeds.

UWS 1.3 source description:

```yaml
sourceDescriptions:
  - name: billing_events
    type: asyncapi
    url: ./asyncapi/billing-events.yaml

operations:
  - operationId: wait_for_invoice_paid
    sourceDescription: billing_events
    sourceOperationId: invoicePaid
```

AsyncAPI is not collapsed into a generic runtime function call. It is a
published provider contract, so UWS treats it as a source profile rather than an
extension-owned runtime action.

### AsyncAPI Graduation Result

AsyncAPI graduated to UWS 1.3 with the following settled scope:

- Source ownership remains clean: AsyncAPI owns channels, messages, protocol
  bindings, payload schemas, and security; UWS does not duplicate them.
- UWS operations select AsyncAPI work with existing generic selectors:
  `sourceOperationId` for root AsyncAPI Operation Object keys and
  `sourceOperationRef` for JSON Pointer fragments.
- `sourceOperationRef` is validated by UWS core as a JSON Pointer fragment.
  Source-aware tooling and runtimes validate whether it resolves to a supported
  AsyncAPI target. `#/operations/<name>` is preferred; `#/channels/<name>` and
  `#/channels/<name>/messages/<name>` are compatibility targets when runtimes
  can resolve them unambiguously.
- Existing trigger and `await` constructs remain the structural UWS way to model
  event entry and waits; protocol-level subscription behavior remains runtime
  and source owned.
- Security and credential handling remain source-derived or runtime-private, not
  embedded in UWS core fields.
- Validation rules and conformance fixtures cover source description types,
  selector exclusivity, and invalid mixed OpenAPI/AsyncAPI binding shapes.

## Adopted in UWS 1.5: Browser Capability Profiles

Browser capability profiles graduated in UWS 1.5. They address a class of
workflow targets exposed through a web UI before (or instead of) a complete API
specification. A browser agent can often complete the task, but repeated
LLM-driven browsing is expensive, difficult to review, and risky for
side-effectful actions; a reviewed capability profile lets later runs execute
against a bounded, audited contract instead.

### Browser Profile Graduation Result

UWS 1.5 added `browser-profile` as a first-class `sourceDescriptions[].type`,
reusing the existing generic `sourceOperationId` / `sourceOperationRef`
selectors from UWS 1.2. The substantive profile schema (locator vocabulary,
declarative action vocabulary, output extraction methods, safety controls,
verification metadata) is published separately as
`versions/browser.1.5.{json,md}` so UWS core stays thin (mirrors the
`runtime.1.0` split).

Settled scope:

- Locators are accessibility-tree only (role + accessible name + value). CSS,
  XPath, DOM-structure paths, and pixel/coordinate references are not permitted
  as locator forms.
- The macro action vocabulary is a closed enumeration (`navigate`, `click`,
  `type_text`, `check_radio`, `uncheck`, `select_option`, `wait_for`).
  Changes require a new `browser.x.y` profile. A UWS core minor bump is needed
  only when the generic core binding or core semantics change; browser-profile
  details remain in the separately versioned profile.
- Output extraction primary methods are `a11y` and `jsonld`/`microdata`; CSS is
  permitted as a last-resort, schema-validated fallback with a recorded
  `fallbackReason`.
- Origin allowlist + fail-closed-on-ambiguity + no embedded credentials +
  declared side effects + confirmation policy + expiration/revalidation
  metadata are mandatory profile fields enforced at the sub-spec layer.
- Browser execution, session contexts, credentials, cookies, rendering, and
  any specific automation protocol (WebDriver, WebDriver BiDi, CDP,
  Playwright, Puppeteer) remain runtime-private — UWS 1.5 standardizes none of
  them.
- `browser-profile` is the *weakest* first-class source type by intent;
  tooling SHOULD prefer a published API source when one covers the task.
- Browser-profile examples that exercise scraping, crawling, browser evidence,
  reviewed UI profiles, or wrapper sidecars belong in `../browsertools`; this
  repository keeps only the schema/spec fixtures needed to validate the UWS
  wire contract and `browser.1.5` sub-spec.

### Adding a Browser profile version

Browser profile versions are independent of UWS core versions. Create a new
`browser.x.y` only for a portable, reviewed behavior that existing profile
versions cannot express. Keep browser execution protocols, browser binaries,
session handling, credentials, and vendor-specific behavior in their runtime
owners. Bump UWS core only when the generic source binding or a core semantic
also changes.

For a new profile version:

1. Copy the latest published `versions/browser.x.y.json` and
   `versions/browser.x.y.md` to new versioned files. Update the profile
   discriminator, schema `$id`, specification examples, and the change record.
   Update current-profile links in README.md and docs/index.md. Never edit an
   older published profile to add behavior.
2. State exactly what changed, what remains compatible, and how old profiles
   behave. Keep the new profile opt-in. Preserve existing profile readers and
   the empty-profile lookup default unless a separately reviewed migration
   changes that policy. At this baseline, an empty Browser profile lookup still
   selects Browser 1.8; adding Browser 1.10 must not silently change that default.
3. Extend `schemas/schema.go` profile-name selection and compilation for the
new version. Add schema, validation, and compatibility fixtures. Add the
   exact JSON and Markdown digests to the immutability coverage in
   `schemas/version_immutability_test.go`.
4. Regenerate the embedded version-document archive with
   `go generate ./schemas` after changing the JSON documents. Keep the
   standalone documents, embedded archive, lookup code, and tests in sync.
5. Run UWS validation, schema-conformance, and immutability checks. Publish the
   exact reviewed UWS revision; downstream authoring tools and runtimes update
   their own version support and pins in their owning repositories.

A new profile version does not itself adopt a runtime or change another
repository's selected profile. See the [Browser 1.10 profile](https://github.com/OpenUdon/uws/blob/main/versions/browser.1.10.md)
for the current profile contract.

### Browser 1.6 Contexts, Browser 1.7 Scalars, Browser 1.8 Templates, Browser 1.9 Text Safety, Browser 1.10 Match Counts, And Later Candidates

UWS 1.5 is enough for the API-vs-UI boundary: UWS binds an operation to a
reviewed browser capability profile, while browser-aware tooling and runtimes
own Playwright/WebDriver/CDP adapters, sessions, cookies, screenshots, retries,
scraper integrations, and revalidation execution. It is intentionally not a
general browser automation DSL.

UWS 1.8 adopted `browser.1.6` for the narrow portable popup/frame context
contract, paired with `browser-authentication.1.1` and its call supplement.
UWS 1.9 then adopted `browser.1.7` for locale-free conversion of reviewed
accessibility text to string, safe integer, finite JSON number, or lowercase
Boolean results. Browser 1.7 retains the 1.6 context graph, keeps presence as a
Boolean match without text extraction, and rejects composite accessibility
outputs. Neither adoption added browser command streams, session transfer, or
any of the broader interaction candidates below. A later browser-profile
revision should be considered only if real reviewed workflows repeatedly fall
outside the current 1.10 capability shape while still needing portable, audited
interchange.

Browser 1.8 adds a bounded `{{name}}` substitution contract for declared scalar
parameters. It permits RFC 3986 component encoding in navigation path/query
values and literal scalar formatting in text, selection, and confirmation
prompts. It does not broaden the browser action vocabulary or add a driver API;
the 1.5–1.7 profile artifacts remain immutable and accepted.

Browser 1.9 added `{{{{` / `}}}}` escapes for literal double braces,
value-setting `type_text` semantics without keyboard/Enter/form submission,
text-only prompts with control/bidi rejection, and safe-integer consistency
for parameters and accessibility outputs. These rules remain part of the
current profile.

Browser 1.10 is the current opt-in profile. It adds explicit CSS match-count
outputs, an optional unique `within` root, and required `visibility` semantics
(`all` or `rendered`). Count outputs return only an exact nonnegative safe
integer; zero and multiple matches are valid. Rendered counts omit hidden and
zero-area elements while including below-viewport elements; viewport clipping,
occlusion, and opacity do not change the result. The profile schema lookup
keeps Browser 1.8 as its empty selector compatibility default; consumers
choose 1.10 explicitly.
Candidate areas include:

- bounded file upload/download declarations, with explicit filename, MIME,
  size, storage, and review constraints
- narrowly defined drag/drop or pointer interactions when an accessible
  semantic alternative is unavailable
- visual assertion evidence or screenshot comparison metadata, without making
  raw pixels the primary locator contract
- richer post-action wait and completion evidence, still expressed as reviewed
  conditions rather than tool command traces
- revalidation hints that describe what must be checked, while leaving retry
  timing and live browser policy runtime-owned
- crawler or scraper policy summaries for read-only evidence collection, kept
  separate from side-effectful browser actions

The same boundary rules apply to any later browser-profile work:

- Do not standardize Playwright, Puppeteer, WebDriver, WebDriver BiDi, or CDP
  command streams.
- Do not add arbitrary JavaScript execution, raw DOM scripting, or unbounded
  coordinate automation as portable profile behavior.
- Do not embed login flows, MFA/captcha handling, credentials, cookies, session
  state, or account-selection policy.
- Do not turn browser profiles into a substitute for provider-owned API/event
  contracts when those contracts can cover the task.
- Add a feature only with a narrow reviewed shape, explicit safety metadata,
  schema validation, and fail-closed runtime semantics.

### Earlier Roadmap (Historical)

The pre-1.5 candidate framing for browser capability profiles is preserved
below for context. The proposed pattern was:

1. First run: an LLM-assisted browser session explores the target UI.
2. The system produces a browser capability profile from the observed DOM,
   accessibility tree, screenshots, and successful/failed actions.
3. A human or policy gate reviews the profile before trusted execution.
4. Later runs use the reviewed profile instead of repeatedly asking the LLM to
   rediscover the same UI.
5. If the observed UI no longer matches the profile, execution stops or falls
   back to a new review flow.

This separates understanding from commitment. The LLM may help understand an
unknown UI, but the committed workflow should execute against a reviewed,
bounded capability description.

### Historical Browser Profile Graduation Criteria

These are the browser-specific design points, applied on top of the general
[Source Type Admission Criteria](#source-type-admission-criteria). Browser
capability profiles satisfy the general test in its author-asserted tier, which
is why `browser-profile` is the weakest first-class source type.

The pre-1.5 position was that browser capability profiles should graduate from
roadmap candidate to UWS source profile only after the following design points
were settled:

- The profile format is portable across runtimes and records reviewed evidence,
  not a runtime-specific browser command trace.
- Target resolution semantics are defined well enough for runtimes to detect
  missing, duplicated, expired, renamed, or semantically changed targets.
- Side-effect and confirmation policies are explicit and can be reviewed before
  execution.
- Expiration and revalidation rules are part of the profile contract.
- The profile does not carry secrets, credentials, cookies, session state, or
  product-private runtime configuration.
- Multiple runtimes need interoperable browser-capability interchange rather
  than product-owned extension fields.

## Standards Relationship

There is no single standard called a "Vision/DOM Parser" for browser agents.
The practical browser-observation layer is assembled from existing standards and
runtime-specific protocols:

- DOM and HTML define the page document model.
- WAI-ARIA, accessible-name computation, and accessibility API mappings define
  the semantic information that often becomes a useful browser-agent snapshot.
- WebDriver and WebDriver BiDi define standard browser automation protocols.
- Chrome DevTools Protocol, Playwright, and Puppeteer expose practical
  implementation APIs, but their LLM-facing snapshot formats are not UWS
  standards.

UWS should therefore avoid standardizing a specific parser output. The portable
unit should be a reviewed capability profile that records the observation method
and the stable UI targets a runtime may use.

Useful references:

- DOM Standard: https://dom.spec.whatwg.org/
- WAI-ARIA: https://www.w3.org/TR/wai-aria/
- Accessible Name and Description Computation: https://w3c.github.io/accname/
- WebDriver: https://w3c.github.io/webdriver/
- WebDriver BiDi: https://www.w3.org/TR/webdriver-bidi/
- Chrome DevTools Protocol: https://chromedevtools.github.io/devtools-protocol/

## Browser Profile Scope

A browser capability profile is learned evidence, not a provider API contract.
It should be weaker than OpenAPI, Discovery, Smithy, or AsyncAPI.

Use a browser profile when:

- no sufficient API or event source document is available
- the task is only exposed through a web UI
- the UI has stable accessible roles, names, labels, URLs, or selectors
- the profile can be reviewed before side-effectful execution

Do not use a browser profile when:

- an official API contract exists and can support the task
- the browser flow depends on brittle visual guessing only
- the target action cannot be bounded or confirmed
- the action involves regulated or high-risk side effects without stronger
  runtime controls

## Historical Pre-1.5 Profile Shape

The pre-1.5 proposal required a profile to record at least:

| Field | Purpose |
| --- | --- |
| `provider` | Human-readable provider or app name. |
| `origin` | Browser origin or allowed origin list. |
| `loginStateRequired` | Whether execution assumes an authenticated browser session. |
| `observationKind` | `accessibility_snapshot`, `dom_text`, `screenshot_ocr`, or another declared method. |
| `actions` | Named reusable UI capabilities exposed by the profile. |
| `inputs` | Required action inputs and validation rules. |
| `outputs` | Observable result fields or completion evidence. |
| `sideEffects` | Declared side effects such as `sends_email`, `creates_record`, or `deletes_resource`. |
| `confirmationPolicy` | Whether runtime confirmation is required before commitment. |
| `targets` | Stable refs, roles, names, selectors, or other runtime-resolvable UI targets. |
| `evidence` | When and how the profile was learned or last validated. |
| `confidence` | `low`, `medium`, or `high` based on target stability and verification. |
| `expiresAfter` | Revalidation window. |

Historical illustrative profile:

```yaml
profile: uws.browser.0.1
provider: jinba
origin: https://flow.jinba.io
loginStateRequired: true
observationKind: accessibility_snapshot
actions:
  send_gmail_report:
    description: Run a prepared workflow that sends a report through Gmail.
    inputs:
      recipient_email:
        type: string
        format: email
      report_body:
        type: string
    sideEffects:
      - sends_email
    confirmationPolicy:
      required: true
      prompt: Confirm sending this report through Gmail.
    targets:
      - role: textbox
        name: Recipient email
      - role: button
        name: Run
    outputs:
      sent:
        evidence: success_toast_or_run_status
    evidence:
      learnedAt: 2026-05-25T00:00:00Z
      source: reviewed_browser_session
    confidence: medium
    expiresAfter: P30D
```

## Historical Pre-1.5 Possible UWS Binding

Before UWS 1.5, the proposed future binding modeled browser profiles as source
descriptions. This shape was not valid UWS 1.4; it became valid when
`browser-profile` graduated in UWS 1.5:

```yaml
sourceDescriptions:
  - name: jinba_ui
    type: browser-profile
    url: ./browser-profiles/jinba.yaml

operations:
  - operationId: send_weather_report_with_jinba
    sourceDescription: jinba_ui
    sourceOperationId: send_gmail_report
    request:
      body:
        recipient_email: $inputs.recipient_email
        report_body: $steps.render_report.outputs.body
```

This mirrors the source-document pattern: the profile owns UI targets and action
capabilities; UWS owns operation selection, request values, dependencies, and
workflow structure.

## Historical Pre-1.5 Extension-Owned Browser Work

In UWS 1.4, before browser profiles became a source type, documents represented
browser work as extension-owned operations:

```yaml
operationId: send_weather_report_with_browser
x-uws-operation-profile: acme.browser.1.0
x-acme-browser:
  profile: ./browser-profiles/jinba.yaml
  action: send_gmail_report
request:
  body:
    recipient_email: $inputs.recipient_email
    report_body: $steps.render_report.outputs.body
```

This form was valid in UWS 1.4 because the operation had no source binding. It
used `x-uws-operation-profile` to name the implementation profile, and
product-owned `x-*` fields carried the browser profile path and action name.

Those extension-owned browser operations could not set `sourceDescription`,
`sourceOperationId`, `sourceOperationRef`, `openapiOperationId`, or
`openapiOperationRef`. Those fields remain reserved for source-bound operations.
UWS 1.5 adopted `sourceDescriptions[].type: browser-profile`; UWS 1.5 and later
documents can use the source-bound shape above. Browser 1.10 is the current
opt-in capability profile and retains acceptance of immutable Browser 1.5–1.9
documents. Empty schema lookup remains pinned to 1.8 for compatibility.

The source-profile form became normative only after portable browser-profile
interchange and its safety contract were accepted for UWS 1.5.

## Historical Pre-1.5 Safety Requirements

The pre-1.5 proposal treated browser profiles more strictly than normal
read-only scraping flows because browser actions commonly create side effects.

The pre-1.5 minimum requirements were:

- Profiles must declare an origin allowlist and runtime execution must fail
  closed outside those origins.
- Profiles must declare whether login state is required, but must not contain
  credentials, session cookies, tokens, or raw login state.
- Profiles must declare the observation method used to learn or validate the UI.
- Profiles must declare named actions, action inputs, observable outputs, stable
  targets, side effects, confirmation policy, review evidence, confidence,
  expiry, and last verification.
- Side-effectful actions must declare side effects explicitly, and `read_only`
  must not be combined with state-changing side effects.
- Send, create, update, delete, post, upload, purchase, approve, invite, and
  notify actions must require explicit confirmation in the profile.
- Runtime execution must fail closed when stable targets are missing,
  duplicated, renamed, expired, visually inconsistent, or semantically
  inconsistent.
- Profiles must expire and require revalidation.
- Profiles should retain evidence about the observation method, last review,
  and last successful validation.

## Non-Goals

UWS should not become a browser automation language. Browser capability profiles
are intended to let a workflow reference reviewed UI capabilities, not to encode
browser mechanics directly in UWS.

Future UWS source-profile work should not standardize:

- DOM snapshot, accessibility snapshot, screenshot OCR, CSS selector, XPath, or
  computer-vision output formats.
- Playwright, Puppeteer, Chrome DevTools Protocol, WebDriver, or WebDriver BiDi
  command streams.
- Login flows, credential storage, session management, captcha handling, or
  provider-specific browser client configuration.
- Repeated live LLM browsing loops as the committed execution path.
- Browser profiles as a substitute for stronger provider contracts when
  OpenAPI, Google Discovery, AWS Smithy, AsyncAPI, or another reviewed API/event
  source can support the task.

## Compatibility Goal

The compatibility goal is not to make UWS a browser automation language. The
goal is to let UWS reference reviewed browser capabilities in the same disciplined
way it references API operations:

- published API or event source when available
- AsyncAPI for event/message contracts
- browser capability profile only when the workflow target is UI-only or API
  coverage is insufficient
- extension-owned operation profiles only for pre-1.5 documents or
  product-specific behavior outside the current Browser 1.10 contract

## Adopted in UWS 1.6 and Withdrawn in UWS 1.7: Ansible Module Source Profiles

**Outcome: withdrawn.** `ansible-module` was added in UWS 1.6 and removed in UWS
1.7. This section keeps the original reasoning intact, then records what it
missed.

### The 1.6 Case

Ansible modules graduated in UWS 1.6. Ansible collections publish
machine-readable module contracts: `ansible-doc --json` emits the documented
parameter specification and return-value documentation for every module. That
is a provider-published operation contract — the same artifact class UWS binds
to for OpenAPI, Discovery, Smithy, AsyncAPI, GraphQL, OpenRPC, gRPC/protobuf,
and OData. Structurally, playbooks are ordered task lists with convergent
leaves: imperative control flow over idempotent operations, which maps directly
onto the UWS execution model (`when`, `loop`+`items`, `dependsOn`,
`register`→`outputs`).

### Why That Was Wrong

The argument above tests the *document* and never tests the *binding*. It asks
whether a machine-readable operation contract exists, and one does. It does not
ask **who implements the operation**.

Every other source family names an operation the remote target already exposes.
Provider-published descriptions such as OpenAPI are the strongest case. A
browser profile may be author-asserted, but it still names an action implemented
by the target UI. Ansible differs: the managed host does not expose the
collection module as a pre-existing operation. The control node copies the
module onto the host, runs it there, and deletes it. Data does not travel to a
service that already holds the implementation; the *implementation* travels to
a substrate.

So an argspec is a client-side library manifest, not a remote-operation source
contract. This also
explains a detail the 1.6 design treated as scope discipline: `become`,
connection plugins, interpreter discovery, forks/serial, and execution
environments all had to be declared runtime-owned because UWS has no model for
shipping code, so everything about shipping it was pushed outside the spec.

Two signals were visible before the reversal and were read as maturity gaps
rather than as evidence of the category error:

- The 2026-06-13 amendment rescoped `ansible.1.0` to inert conversion/review
  metadata that runtimes do not resolve. A source type no runtime resolves is
  not doing the work a source binding exists to do.
- No runtime implemented it. `udon` handles eight source types and fails closed
  on this one, while building against uws HEAD.

Criterion 4 in [Source Type Admission Criteria](#source-type-admission-criteria)
was added as a result. It is what `ansible-module` fails and the other nine
pass.

### The 1.7 Result

`ansible-module` was removed from the source-type enum in `versions/1.7.0.json`.
UWS 1.7 defines no Ansible operation profile. A module-call supplement was
briefly published during the transition and was later retired; its documents
and Go helpers remain available from repository history at commit `a68a209`.
`versions/ansible.1.0.{json,md}` remains only as historical UWS 1.6 material.

Documents declaring `uws: 1.6.0` are unaffected — `versions/1.6.0.json` still
accepts the type. Validators reject it on documents declaring 1.7.0 or later.

The original 1.6 settled scope follows, for the record.

### Ansible Module Graduation Result

UWS 1.6 added `ansible-module` as a first-class `sourceDescriptions[].type`,
reusing the existing generic selectors from UWS 1.2. The substantive sub-spec
is published separately as `versions/ansible.1.0.{json,md}` so UWS core stays
thin (mirrors the `runtime.1.0` and `browser.1.5` splits). The originating
design is recorded in
[`docs/uws_1_6_ansible.md`](uws_1_6_ansible.md).

Settled scope:

- `sourceOperationId` is the module FQCN (`ansible.builtin.apt`);
  `sourceOperationRef`'s preferred form is `#/modules/<fqcn>`. Module arguments
  bind under `request.body`; module JSON results surface as `$response.body.*`.
- The `ansible.1.0` sub-spec owns the normalized argspec document shape, the
  `changed` output convention (lowering Ansible's ok/changed/failed/skipped
  result model), the `noLog` sensitive-parameter rule (literal values
  forbidden; symbolic credential bindings required), and the handler-lowering
  rules (single notifier ⇒ `when`-gated step; multiple notifiers ⇒ a `switch`
  step whose cases gate on each notifier and reference the same handler
  operation, preserving run-once-at-end semantics without logical OR).
- Inventory/execution targets follow the two-stage browser-profile path:
  fan-out via `loop` over input host lists today (no core change); a typed
  `inventory.1.0` sub-spec (hosts, groups, vars — never secrets) with an
  execution-target extension remains reserved for the future, with core
  graduation only on demonstrated multi-runtime demand.
- Historically, two lowerings were considered without the source type. The
  floor was `uws.runtime.1.0` (`ssh`, `cmd`, `fileio`, `scp`, `sftp`), which
  loses module identity, idempotency, and any argspec contract. A briefly
  published `uws.ansible-module-call.1.0` supplement preserved the module FQCN
  and argspec reference, but it is not supported by UWS 1.7. Product-owned
  profiles remain possible through generic `x-*` fields and are outside UWS.

Historical 1.6 conclusion, superseded by criterion 4: `ansible-module` was
treated as ahead of its implementations because static conversion tooling
emitted the binding while no runtime resolved it. The argspec was considered a
provider-published contract in the same tier as OpenAPI, and the absence of a
runtime was recorded as a maturity gap. UWS 1.7 corrected that conclusion: the
contract publisher is not the deciding factor; the managed host does not expose
the named module operation until the client supplies its implementation.

Out of scope, consistent with prior non-goals: Jinja2 never enters the core
expression grammar (authoring tooling lowers templates; the `template` module
keeps owning its own rendering); connection plugins, `become`, forks/serial
strategy, and check mode stay runtime-owned; vault material and connection
secrets never appear in UWS or argspec documents; Galaxy packaging and role
layout stay in the Ansible ecosystem.
