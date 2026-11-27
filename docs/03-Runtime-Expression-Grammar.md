# Feature 3: Runtime Expression Grammar

← [Six Structural Constructs](02-Six-Structural-Constructs.md) | [Next: Triggers and Route Dispatch →](04-Triggers-and-Route-Dispatch.md)

---

UWS uses runtime expression strings in control-flow fields (`when`, `forEach`, `wait`, `items`, `batchSize`), in criterion conditions, in the string values of `outputs` maps, in a step's `inputs` values, and in `request` binding values. The expression language is deliberately small and normative — a runtime that implements it verbatim is portable by construction. This page describes the current UWS 1.13.0 grammar; numbered specifications retain their own versioned rules.

## Expression Sources

Every expression references data through a leading `$` sigil. A dotted suffix `.<segment>` walks into the resolved value.

| Source | Meaning |
|--------|---------|
| `$response.statusCode` | HTTP response status code of the current operation |
| `$response.body` | HTTP response body of the current operation |
| `$response.body.<path>` | Dot-walk into the response body (UWS 1.11+) |
| `$response.body#/json/pointer` | RFC 6901 JSON Pointer into the response body |
| `$response.headers.<name>` | HTTP response header value by name |
| `$outputs.<name>` | Same-scope output declared by the enclosing operation, workflow, or step |
| `$outputs.<name>.<path>` | Dot-walk into a structured output value |
| `$steps.<stepId>.outputs.<name>` | Output of a named sibling step |
| `$steps.<stepId>.outputs.<name>.<path>` | Dot-walk into a sibling step output |
| `$variables.<name>` | Document-scope variable from `variables` or `components.variables` |
| `$variables.<name>.<path>` | Dot-walk into a structured variable value |
| `$trigger` | The payload delivered by the enclosing trigger |
| `$trigger.<path>` | Dot-walk into the trigger payload |
| `$inputs` | The current scope's input bindings. In a workflow step's `inputs` values: the enclosing workflow's inputs. In an operation's `request` fields: the calling step's `inputs` bindings. |
| `$inputs.<path>` | Dot-walk into the current scope's inputs |
| `$item` | The current iteration value. Valid only inside a `forEach` context. Resolves to the element at the current index of the items collection. Supports dot-walk: `$item.name`. |
| `$index` | The 0-based integer index of the current iteration. Valid only inside a `forEach` context. |
| `$batchIndex` | The 0-based integer index of the current batch. Valid only inside a `loop` context (UWS 1.11+), not inside `forEach`. |

A resolved value may be any JSON type: string, number, boolean, null, object, or array.

## Accessing Response Data

The most common expression source — reading data out of an HTTP response:

```yaml
operationId: search_products
sourceDescription: catalog_api
openapiOperationId: searchProducts
outputs:
  # Whole body
  raw_response: $response.body

  # Top-level field (UWS 1.11+)
  total_count: $response.body.total

  # JSON Pointer — first item's id field
  first_id: $response.body#/items/0/id

  # Nested field via dot-walk (UWS 1.11+)
  first_name: $response.body.items.0.name

  # HTTP status code
  status: $response.statusCode

  # Response header
  next_page: $response.headers.X-Next-Page
```

**Using a response value to conditionally skip the next step:**

```yaml
- stepId: fetch_user
  operationRef: get_user
  outputs:
    active: $response.body.active

- stepId: send_email
  operationRef: send_welcome
  when: $steps.fetch_user.outputs.active == true
```

## Cross-Step References with `$steps`

`$steps.<stepId>.outputs.<name>` reads the named output of a sibling step within the same workflow:

```yaml
workflowId: enrich_order
type: sequence
steps:
  - stepId: load_order
    operationRef: get_order
    outputs:
      order_id:   $response.body.id
      user_id:    $response.body.userId
      total:      $response.body.total

  - stepId: load_user
    operationRef: get_user
    request:
      path:
        userId: $steps.load_order.outputs.user_id

  - stepId: apply_discount
    operationRef: compute_discount
    request:
      body:
        orderId:     $steps.load_order.outputs.order_id
        userTier:    $steps.load_user.outputs.tier
        baseTotal:   $steps.load_order.outputs.total
```

**Dot-walking into a structured output:**

```yaml
outputs:
  street: $steps.load_user.outputs.address.street
  city:   $steps.load_user.outputs.address.city
```

Dot-walk segments MUST match `[A-Za-z0-9_-]+`. A property name containing `.` cannot be accessed this way — use a JSON Pointer on `$response.body` or a dedicated output instead.

## Document-Scope Variables with `$variables`

Variables declared at the top level or in `components.variables` are available everywhere:

```yaml
variables:
  api_env: production
  page_size: 20
  config:
    region: us-west-2
    timeout: 30

operations:
  - operationId: list_items
    sourceDescription: catalog_api
    openapiOperationId: listItems
    request:
      query:
        env:      $variables.api_env
        pageSize: $variables.page_size
        region:   $variables.config.region
```

## Step Inputs and `$inputs`

Workflow steps can pass explicit input bindings to the operation they call. These are declared under the step's `inputs` map — keys are binding names, values are literal JSON values or runtime expression strings:

```yaml
workflows:
  - workflowId: lookup_article
    type: sequence
    inputs:
      type: object
      required: [title]
      properties:
        title: { type: string }
    steps:
      - stepId: navigate
        operationRef: go_to_article
        inputs:
          # $inputs.title here resolves to the workflow's runtime-provided input
          title: "$inputs.title"
```

Inside the called operation's `request` fields, `$inputs.<name>` resolves to the step's input bindings:

```yaml
operations:
  - operationId: go_to_article
    sourceDescription: wikipedia
    sourceOperationId: navigate_to_article
    request:
      body:
        # $inputs.title resolves to the calling step's inputs.title binding
        title: "$inputs.title"
    outputs:
      is_disambiguation: "$response.body.is_disambiguation"
```

**Scope resolution:**

| Context | `$inputs.<name>` resolves to |
|---------|------------------------------|
| In a workflow step's `inputs` values | The enclosing workflow's runtime-provided inputs |
| In an operation's `request` fields | The calling step's `inputs` bindings |

## Trigger Payload Access with `$trigger`

Inside workflows started by a trigger dispatch, `$trigger` holds the inbound payload:

```yaml
triggers:
  - triggerId: order_webhook
    outputs: [created, updated]
    routes:
      - output: created
        to: [handle_new_order]

workflows:
  - workflowId: handle_new_order
    type: sequence
    steps:
      - stepId: save_order
        operationRef: create_order
        request:
          body:
            externalId: $trigger.orderId
            amount:     $trigger.total
            currency:   $trigger.currency

      - stepId: notify
        operationRef: send_confirmation
        when: $trigger.notify == true
        request:
          body:
            email: $trigger.customer.email
```

## Comparison Operators

Inside `when`, `Criterion.condition` (when `type` is `simple`), and other boolean expression fields, UWS defines six comparison operators:

```
== != < <= > >=
```

Rules:
- Operands MUST be of the same JSON type — no implicit coercion.
- `==` and `!=` apply to strings, numbers, booleans, and null.
- `<`, `<=`, `>`, `>=` apply to strings (lexicographic) and numbers only.
- A single space surrounds the operator; `==` / `!=` / `<=` / `>=` are always two-character tokens.

```yaml
comparisons:
  # Number comparison
  - when: $response.body.count > 0
  - when: $response.statusCode == 200
  - when: $variables.retries <= 3

  # String comparison
  - when: $response.body.status == "active"
  - when: $trigger.event != "ping"

  # Null check
  - when: $steps.load.outputs.result != null
```

## JSON Pointer Fragments

A `#`-prefixed RFC 6901 JSON Pointer can be appended to `$response.body` to address deeply nested values:

```yaml
outputs:
  # First item in an array
  first_item: $response.body#/items/0

  # Nested object field
  street: $response.body#/address/street

  # Key with a slash in its name (slash escaped as ~1)
  value: $response.body#/metrics~1rate
```

Inside a `Criterion` with `type: jsonpath`, the `context` field uses the same pointer form to select the value to test.

## Output Dot-Walk and `null` Semantics

If a segment in a dot-walk path does not resolve — the property is absent, the index is out of bounds, or the segment is applied to a scalar — the expression evaluates to `null`:

```yaml
# If body.items is absent or empty, first_id resolves to null
outputs:
  first_id: $response.body.items.0.id

# Guard against null with a criterion
successCriteria:
  - condition: $outputs.first_id != null
```

## Normative ABNF Grammar (§5.6)

The full grammar is defined in §5.6 of the spec. These core productions apply
to all expression fields; the 1.11 additions are marked below.

```abnf
expression     = condition / source-expr
condition      = source-expr SP op SP operand
op             = "==" / "!=" / "<=" / ">=" / "<" / ">"
operand        = source-expr / literal

source-expr    = response-expr / outputs-expr / steps-expr / variables-expr
               / trigger-expr / inputs-expr / item-expr / index-expr
               / batch-index-expr ; UWS 1.11+, only in loop context
response-expr  = "$response.statusCode"
               / "$response.body" [ json-pointer / response-dot-walk ] ; dot-walk is UWS 1.11+
               / "$response.headers." header-name
response-dot-walk = "." path
outputs-expr   = "$outputs." name [ "." path ]
steps-expr     = "$steps." identifier ".outputs." name [ "." path ]
variables-expr = "$variables." name [ "." path ]
trigger-expr   = "$trigger" [ "." path ]
inputs-expr    = "$inputs" [ "." path ]
item-expr      = "$item" [ "." path ]
index-expr     = "$index"
batch-index-expr = "$batchIndex"

; These field-specific values also admit a bare JSON number in UWS 1.11.
wait-value       = expression / json-number
batch-size-value = expression / json-number

path           = segment *( "." segment )
segment        = 1*id-char
id-char        = ALPHA / DIGIT / "_" / "-"
literal        = json-string / json-number / json-bool / json-null
```

## Implementation Extensions

Richer features — boolean connectives (`&&`, `||`, `!`), arithmetic, function calls — are implementation-defined. A conforming UWS core MUST NOT require them for documents using only the normative grammar. Documents that depend on extended syntax SHOULD declare the dependency via `x-uws-operation-profile`.

```yaml
examples:
  - kind: core
    when: $response.statusCode == 200
  - kind: implementation-extension
    when: $response.statusCode == 200 && $response.body.count > 0
```

## Portable Core Example

The excerpt below is an illustrative UWS 1.11 expression fragment. Its
source-based `wait` is portable, and its response-body output dot-walk uses the
UWS 1.11 grammar addition:

```hcl
operation "run_llm_primary" {
  dependsOn = ["fetch_ticket", "load_customer"]
  when      = "$steps.step_collect_context.outputs.enabled == true"
  forEach   = "$variables.regions"
  wait      = "$variables.runtime_slot_wait_seconds" # finite delay seconds in UWS 1.10
  outputs = {
    audit  = "$response.body.auditId"
    result = "$response.body.result"
  }
  request {
    body {
      incidentId = "$inputs.incidentId"
      runtime    = "llm"
      variant    = "primary"
    }
  }
}
```

In UWS 1.11, numeric delays and batch sizes may also be written directly as
JSON-number strings. `$batchIndex` is available only in a `loop` body:

```yaml
workflows:
  - workflowId: main
    type: loop
    items: $variables.records
    batchSize: "2"
    steps:
      - stepId: fetch_first_batch
        operationRef: fetch_records
        wait: "30"
        when: $batchIndex == 0
```

## Versioned Grammar Fixtures

`testdata/grammar/1.11.0.json` is the focused UWS 1.11 grammar fixture for
response-body dot-walks, loop-only `$batchIndex`, and numeric `wait` and
`batchSize` literals. The older `testdata/sample.uws.json` remains a UWS 1.0.0
round-trip/schema fixture, not a grammar-conformance fixture; its documented
legacy expressions are limited to these exact JSON Pointers:

- `/operations/0/outputs/petList` — response-body dot-walk.
- `/operations/1/when` — implementation-defined `length(...)` expression.
- `/workflows/0/steps/0/outputs/isValid` — response-body dot-walk.
- `/results/0/value` — legacy whole-step-output reference.

The generated `testdata/big/big.json` fixture has a separate, exact
file-level test-runtime exception described in [Big Fixture](big-fixture.md);
it is not evidence that those implementation-defined expressions are portable.

Full context: [`testdata/big/big.hcl`](https://github.com/OpenUdon/uws/blob/main/testdata/big/big.hcl).

---

← [Six Structural Constructs](02-Six-Structural-Constructs.md) | [Next: Triggers and Route Dispatch →](04-Triggers-and-Route-Dispatch.md)
