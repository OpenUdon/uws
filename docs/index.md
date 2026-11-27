# UWS — Udon Workflow Specification

<p align="center">
  <img src="assets/uws2.png" alt="UWS logo" width="520">
</p>

UWS is a compact, execution-oriented workflow specification that sits directly on top of source documents such as OpenAPI, Google Discovery, AWS Smithy, AsyncAPI, GraphQL, OpenRPC, Protocol Buffers, and OData. A UWS document describes *how* to orchestrate API, RPC, and event operations that source documents already describe without duplicating methods, paths, channels, messages, schemas, servers, or security schemes.

> Source documents own the API or event contract. UWS owns the workflow overlay.

This is what distinguishes UWS from full client-side workflow tools such as Arazzo and IaC engines such as OpenTofu and Terraform. Arazzo describes full client-side action sequences and treats each step as a bespoke client action. OpenTofu and Terraform act as full client-side workflow engines for infrastructure: each resource and provider call is described in the client configuration and resolved against a provider plugin at apply time. Neither approach assumes the underlying operations are already defined by a server contract. UWS takes the opposite position: server actions are pre-defined by the source document, and UWS workflows reference those operations by ID rather than re-describing them. The result is a much smaller overlay: UWS does not duplicate request/response shapes, does not redeclare endpoints, and does not encode anything the source document already specifies.

UWS 1.13.0 is the latest specification release. It adds the verified HCL presentation/deprecation contract without changing the 1.12 wire or execution rules. The separate byte-based codec and lossless conformance corpus are implemented; M08 qualifies both root and codec releases after whole review 3. Legacy HCL input stays available. UWS 1.12 added optional operation `effect` classification (`read`, `write`, or `unknown`) and non-executable `pending` step contracts with recursive object-root input/output schemas. Pending-only planning documents may have an empty `operations` array; structural and semantic validation accepts valid pending contracts, while executable validation rejects them before runtime calls. UWS 1.11 added version-gated response-body dot-walks, loop-only `$batchIndex`, numeric `wait`/`batchSize` literals, terminal root-scoped `goto`, and corrected `forEach` merge records. UWS 1.10's portable execution rules and expression-addressable declaration names remain in force for 1.10 and later; earlier UWS versions retain their own semantics and schemas. Browser 1.10 is the current opt-in separate browser profile and adds typed CSS selector match counts; empty profile-schema lookup retains Browser 1.8 as its compatibility default. Missing `sourceDescription.type` defaults to `openapi`; legacy OpenAPI selectors remain valid for OpenAPI sources. The `ansible-module` source type added in 1.6 was removed in 1.7 without a replacement UWS-owned Ansible profile.

## Why UWS?

Many API providers already publish OpenAPI. Once those documents exist, a workflow layer should stay focused on workflow concerns:

- which operations participate
- how they depend on each other
- how values flow between them
- which structural constructs shape control flow
- which triggers start execution
- which semantics are portable across runtimes

UWS answers exactly those questions and nothing else.

Beyond document shape, UWS also defines a normative **execution model**: a clean split between an orchestrator that owns structural workflow execution (dependency resolution, control flow, retry, output propagation) and a bound runtime that owns leaf execution (API/event calls, expression evaluation, item resolution). This split is what makes UWS portable — any compliant runtime shares the same orchestration semantics while bringing its own transport, credentials, and extension-profile logic.

UWS 1.9.1 and later also offer an explicit **content-trust analyzer**. It recovers core data flow, accepts profile-specific channel contracts from resolvers, and reports provenance/capability findings without changing validation or execution. See [Content Trust](content-trust.md).

For non-source leaf work, UWS keeps the core document narrow. Extension-owned operations declare `x-uws-operation-profile`; the public `uws.runtime.1.0` supplement optionally adds a small `x-uws-runtime` payload with a required non-HTTP `type` selector such as `fnct`, `cmd`, `sql`, or `llm`. HTTP and event calls still use source binding fields, not `x-uws-runtime`.

The separate [Mock Fixture Format 1.0](mock-fixtures.md) provides deterministic response fixtures keyed by operation ID and a canonical request digest. The public [`mockruntime` package](mock-runtime.md) includes a pure runtime that replays those fixtures through the UWS orchestrator, uses caller-supplied examples or bounded deterministic schema synthesis, and records resolved would-be requests without network calls or automatic persistence. Its separately enabled hybrid adapter delegates only declared UWS 1.12+ reads to a caller-supplied hook; writes and unknown effects remain mocked.

## A Minimal Document

```json
{
  "uws": "1.12.0",
  "info": { "title": "Weather Report", "version": "1.1.0" },
  "sourceDescriptions": [
    { "name": "weather_api", "url": "./weather.openapi.yaml", "type": "openapi" },
    { "name": "gmail_api",   "url": "./gmail.openapi.yaml",   "type": "openapi" }
  ],
  "operations": [
    {
      "operationId": "current_weather",
      "sourceDescription": "weather_api",
      "sourceOperationId": "getCurrentWeather",
      "request": { "query": { "q": "Los Angeles", "units": "imperial" } },
      "outputs": { "summary": "$response.body.summary" }
    },
    {
      "operationId": "send_report",
      "sourceDescription": "gmail_api",
      "sourceOperationId": "sendMessage",
      "dependsOn": ["current_weather"],
      "request": { "body": { "userId": "me", "text": "$steps.get_weather.outputs.summary" } }
    }
  ],
  "workflows": [
    {
      "workflowId": "main",
      "type": "sequence",
      "steps": [
        { "stepId": "get_weather", "operationRef": "current_weather" },
        { "stepId": "send_email",  "operationRef": "send_report" }
      ]
    }
  ]
}
```

No HTTP method, no path, no server URL, no response schema — those live in the referenced source documents. UWS points at the operations and describes how the workflow uses them.

## Executing a Document

A UWS document is not just a description — it is executable. Bind a runtime, call `Execute`, and UWS core orchestrates the entire workflow:

```go
doc.SetRuntime(rt)          // bind your source/extension runtime
if err := doc.Execute(ctx); err != nil {
    log.Fatal(err)
}
records := doc.ExecutionRecords()  // inspect what ran
```

The orchestrator owns all structural concerns: dependency resolution, parallel scheduling, conditional branching, loop iteration, retry counting, and trigger routing. The bound runtime owns only leaf work: making the actual source operation call, evaluating expressions, and resolving iteration items. This split gives compliant runtimes the same orchestration semantics while leaving transport and provider behavior runtime-owned.

## Reference

- **Specification**: [`versions/1.13.0.md`](https://github.com/OpenUdon/uws/blob/main/versions/1.13.0.md)
- **JSON Schema**: [`versions/1.13.0.json`](https://github.com/OpenUdon/uws/blob/main/versions/1.13.0.json)
- **Content trust**: [declarations, resolvers, propagation, and advisory findings](content-trust.md)
- **Verified HCL presentation**: [byte-based Render/Verify and deprecated Import](hcl-presentation.md)
- **Expression & binding references**: [core expression library](expression-reference.md) · [source-neutral binding and flow](binding-reference.md)
- **Browser capability profiles (`1.5`–`1.10`)**: [guide](browser-profiles.md) · [`versions/browser.1.10.md`](https://github.com/OpenUdon/uws/blob/main/versions/browser.1.10.md) (Browser 1.8 remains the empty schema-lookup compatibility default)
- **Browser authentication (`1.1`)**: [`versions/browser-authentication.1.1.md`](https://github.com/OpenUdon/uws/blob/main/versions/browser-authentication.1.1.md) · [`versions/browser-authentication-call.1.1.md`](https://github.com/OpenUdon/uws/blob/main/versions/browser-authentication-call.1.1.md)
- **Browser registration profile (`1.2`)**: [authoring guide](registration-authoring.md) · [`versions/browser-registration.1.2.md`](https://github.com/OpenUdon/uws/blob/main/versions/browser-registration.1.2.md) · [`versions/browser-registration-call.1.2.md`](https://github.com/OpenUdon/uws/blob/main/versions/browser-registration-call.1.2.md) · [`versions/browser-registration-input.1.0.md`](https://github.com/OpenUdon/uws/blob/main/versions/browser-registration-input.1.0.md)
- **Runtime supplement**: [`versions/runtime.1.0.md`](https://github.com/OpenUdon/uws/blob/main/versions/runtime.1.0.md) · [`versions/runtime.1.0.json`](https://github.com/OpenUdon/uws/blob/main/versions/runtime.1.0.json)
- **Mock fixture format and runtime**: [fixtures guide](mock-fixtures.md) · [mock runtime guide](mock-runtime.md) · [`versions/mock-fixtures.1.0.md`](https://github.com/OpenUdon/uws/blob/main/versions/mock-fixtures.1.0.md) · [`versions/mock-fixtures.1.0.json`](https://github.com/OpenUdon/uws/blob/main/versions/mock-fixtures.1.0.json)
- **Historical UWS 1.6 Ansible argspec**: [`versions/ansible.1.0.md`](https://github.com/OpenUdon/uws/blob/main/versions/ansible.1.0.md) · [historical design note](uws_1_6_ansible.md)
- **Future source profiles**: [admission criteria, adopted source families, browser capability profiles, and the historical UWS 1.6 Ansible withdrawal](future-source-profiles.md)
- **Go package**: `github.com/OpenUdon/uws`
- **License**: Apache 2.0

## Start Authoring

If you need to hand-write a workflow, start with the practical [workflow authoring guide](workflow-authoring.md). It shows the minimal YAML shape, operation binding, `effect` and `pending` contracts, request values, output flow, workflow steps, triggers, extensions, and a validation checklist before the full specification. Authors of browser profiles should also review [browser capability & authentication profiles](browser-profiles.md) and [registration authoring boundaries](registration-authoring.md), including the current 1.2 verification contract and private-input rules.

## The 10 Major Features

| # | Feature | Summary |
|---|---------|---------|
| 1 | [Source Operation Binding](01-OpenAPI-Operation-Binding.md) | Strict binding to OpenAPI, Google Discovery, AWS Smithy, AsyncAPI, GraphQL, OpenRPC, gRPC/protobuf, OData, browser profiles, or extension-owned operations |
| 2 | [Six Structural Constructs](02-Six-Structural-Constructs.md) | sequence · parallel · switch · loop · merge · await |
| 3 | [Runtime Expression Grammar](03-Runtime-Expression-Grammar.md) | Normative ABNF expression language for value flow |
| 4 | [Triggers and Route Dispatch](04-Triggers-and-Route-Dispatch.md) | Typed entry points with output-based routing |
| 5 | [Structural Results](05-Structural-Results.md) | Named outputs linked back to their source construct |
| 6 | [Success Criteria and Actions](06-Success-Criteria-and-Actions.md) | Inline retry, goto, end with per-criterion scoping |
| 7 | [Execution Model](07-Execution-Model.md) | Orchestrator/runtime split for portable semantics |
| 8 | [Extension Profiles](08-Extension-Profiles.md) | Non-HTTP operations via `x-uws-operation-profile` |
| 9 | [Validation](09-Validation.md) | Two-layer structural + semantic validation |
| 10 | [Interchange Formats](10-Interchange-Formats.md) | JSON, YAML, and HCL with round-trip guarantees |
