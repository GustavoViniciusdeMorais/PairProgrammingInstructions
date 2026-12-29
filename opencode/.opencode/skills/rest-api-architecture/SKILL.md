---
name: rest-api-architecture
description: Language- and framework-agnostic REST API architecture (Action / Domain / Response rings). Use when designing or reviewing an API feature end to end, deciding which layer owns a responsibility, placing validation, business rules, persistence, or formatting, wiring HTTP handlers to use cases, building presenters and paginated collections, splitting fat controllers, or checking that the request flow is complete. Triggers: "rest api architecture", "action domain response", "layer responsibility", "which layer", "create an endpoint", "split this controller", "response contract", "request flow".
---

# REST API Architecture — Action / Domain / Response

A three-ring architecture for REST APIs. All rules are language- and framework-agnostic; apply them with the idioms of the stack in use.

## When to Use

- Designing a new API feature from scratch (which components, which order)
- Reviewing an existing feature for missing layers or misplaced responsibility
- Deciding where validation, business rules, persistence, or formatting belongs
- Splitting a fat HTTP handler, use case, or domain entity
- Verifying the endpoint contract (status / message / data)
- Not for coding-style details — load the `coding-best-practices` skill for style, naming, and function-level constraints.

## The Three Rings

The architecture has three concentric responsibilities:

| Ring | Question it answers | Examples of components |
|---|---|---|
| **Action** | What does the system do? (use case) | Use-case/action classes grouped by module |
| **Domain** | What is true and how is data stored? | Models/entities, DTOs, query builders, scopes |
| **Response** | What does the client see? | Resource/presenter classes, collection/paginator presenters |

The HTTP handler (controller/endpoint) is plumbing only: it owns no business rule, no query, and no formatting.

### Responsibility Matrix

| Responsibility | Domain model | DTO | Action | HTTP handler | Resource | Collection |
|---|---|---|---|---|---|---|
| Table/entity mapping, casts, relations, scopes | ✅ | | | | | |
| Input shape + validation rules | | ✅ | | | | |
| Use-case orchestration | | | ✅ | | | |
| Transactions across tables | | | ✅ | | | |
| Dispatching jobs / events | | | ✅ | | | |
| Auth/identity extraction | | | | ✅ | | |
| HTTP status + response envelope | | | | ✅ | | |
| Single-record output shape | | | | | ✅ | |
| Pagination + collection shape | | | | | | ✅ |

## Layer Contracts

### Domain Model / Entity
- Maps one table/aggregate; declares types/casts for structured or boolean fields.
- Relationships, accessors/mutators, and query scopes belong here.
- No HTTP, no request input, no response formatting.
- Prefer safe attribute access with default values.

### DTO (Domain input contract)
- Typed input shape with public properties (constructor promotion where available).
- Declares its validation rules and human-readable messages.
- A field with multiple rules always uses list/array notation.
- Never validate in the HTTP handler. The Action receives an already-valid DTO.
- When a method would need an unwieldy number of parameters, replace them with a DTO. Use the `coding-best-practices` skill for function-level limits.

### Action (Use case)
- One public entry point/use-case method, invoked through a stable entrypoint (`run(...)` style or equivalent).
- All business rules, transactions, job/event dispatches, and multi-table writes live here.
- Returns a domain model/entity, collection, query builder, or void — never a serialized HTTP response.
- A list Action returns a query builder so the HTTP handler decides pagination.

### HTTP Handler / Controller (HTTP boundary)
- Thin: read the request, call the Action, wrap the result in a Resource/Collection, return JSON.
- Catch unexpected errors (`Throwable`/root error type), log with a `[system-feature-name]` prefix, and return the standard envelope.
- Use "find or fail" semantics for single-record lookups.
- Paginate the Action's query builder using `per_page` with a default of 15.
- Bulk endpoints accept a single ID or a list of IDs.

### Resource / Presenter (single record)
- Maps one record to the response array.
- Return only the necessary fields — never tokens, secrets, passwords, or raw internal JSON blobs.
- Include relations conditionally when loaded; format dates consistently (e.g., `Y-m-d H:i:s`).
- Keep helpers small and protected/private.

### Collection / Paginated Presenter (list)
- Wraps a collection of single-record presenters.
- Merges pagination metadata and links (`meta` and `links` blocks) into the response.

### Query Builder (Domain read contract)
- List Actions restrict query capabilities via allowlists: allowed fields, allowed filters, allowed includes, allowed sorts, and a default sort.
- The HTTP handler paginates the returned query builder.

## Request Flow

```
Route
  ↓
HTTP Handler          (HTTP: auth, status code, envelope, logging)
  ↓
DTO                   (validation + typed input shape)
  ↓
Action                (use case: rules, transaction, jobs, queries)
  ↓
Domain / Query Builder (entities, relations, scopes)
  ↓
Resource              (single record response shape)
  ↓
Collection            (paginator + pagination metadata)
  ↓
JSON                  (status / message / data)
```

Invariants of the flow:
1. Only the HTTP handler knows about HTTP.
2. Only the DTO validates input.
3. Only the Action opens a transaction.
4. Only the Response ring formats output.
5. The Domain ring never imports HTTP request/response types.

## Response Envelope

- Success: `{"status": "success", "message": "...", "data": [...]}`
- Error: `{"status": "error", "message": "...", "data": []}`
- Localize user-facing messages for the target audience (team convention: Brazilian Portuguese).
- Log server errors with the `[system-feature-name]` prefix and enough context (message, file, line, trace) without leaking secrets.

## Transactions

- Use a transaction whenever more than one table is written.
- Prefer the closure/callback form and keep all related writes inside it.
- Do not write and then re-read the same record in the same step — work with the object returned by save/create.
- Capture created entities from the transaction's return value instead of re-querying.

## Constraint Enforcement Checklist

Run this on every new or refactored class (style/function-level rules live in `coding-best-practices`):

- [ ] ≤ 20 methods per class
- [ ] ≤ 200 lines per class
- [ ] No function mutates a variable outside its own scope
- [ ] Explicit type annotations and return types on every method
- [ ] Declarative collection/pipeline operations used instead of manual loops
- [ ] Standard library helpers used over hand-rolled equivalents
- [ ] Early return — happy path last, no `else`
- [ ] Blocks always braced; compound conditions stacked vertically
- [ ] No N+1 queries — eager load relations
- [ ] Correct spelling in variables, methods, classes, and strings
- [ ] No inline comments unless the logic is genuinely complex
- [ ] User-facing messages localized (Brazilian Portuguese)
- [ ] Input validated in the DTO, never concatenated into SQL/queries
- [ ] Resource never exposes tokens, passwords, or raw internal JSON
- [ ] Multi-table write wrapped in a transaction
- [ ] HTTP handler catches unexpected errors and returns `status` / `message` / `data`

## Procedure: Creating a New Feature

1. **Model/Entity** — map the table, define casts, relations, and scopes.
2. **Migration/Schema change** — only if the table or column must change.
3. **DTO** — input shape with validation rules and localized messages.
4. **Action** — the use case: validation handoff, transaction, queries, jobs.
5. **HTTP Handler** — thin method: call the Action, wrap the result, return JSON.
6. **Resource** — required layer, one record.
7. **Collection** — required layer, paginated output with pagination metadata.
8. **Route** — register the endpoint with kebab-case URLs.
9. **Test** — cover happy path, error cases, and edge cases.

The Resource and Collection layers are mandatory and never optional.

## Smells and Their Fix

| Smell | Fix |
|---|---|
| HTTP handler contains an `if` about business data | Move the rule into the Action |
| Action returns a serialized HTTP response | Return the model/collection; let the handler respond |
| Action validates raw request input directly | Move the rules into the DTO |
| HTTP handler builds the response array by hand | Add or extend the Resource |
| Domain model has HTTP or formatting logic | Move it out to the Response ring |
| Action updates several tables without a transaction | Wrap in a transaction |
| Endpoint handles only one ID at a time | Support a single ID or a list of IDs |
| Resource dumps the whole model | List the fields explicitly |
