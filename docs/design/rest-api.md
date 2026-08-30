# webrpc REST API Support — Design Plan

_Design discussion: Slack thread, 2026-08-22 through 2026-08-30._

## Goal

Bring HTTP-verb, path-param, and query-param-aware REST routing to RIDL/webrpc, so services can generate real REST endpoints instead of always dispatching everything as POST. Longer-term, this is the second half of a two-way bridge to OpenAPI: webrpc already **exports** an OpenAPI spec from a schema (`gen/openapi`); once REST routing lands, webrpc should also **import** an arbitrary third-party OpenAPI 3.x spec into a RIDL schema.

Shipped and proven pattern this plan follows: the `file` core type ([#506](https://github.com/webrpc/webrpc/pull/506)) — a schema-level feature added to every generator target in one PR, with generation-time errors instead of silent partial support. REST routing repeats that shape.

## Phase 1 — RIDL & schema (design settled)

### Syntax

```ridl
basepath = /api

service Users
  path = /users

  - Get(GetUserRequest) => (GetUserResponse)
      GET /{userId}
  - List(ListUsersRequest) => (ListUsersResponse)
      GET /
  - Create(CreateUserRequest) => (CreateUserResponse)
      POST /
  - GetFriends(GetUserFriendsRequest) => (GetUserFriendsResponse)
      GET /{userId}/friends/{friendId}
```

- `basepath` — existing schema-level directive (`schema/schema.go`), unchanged. Still the single global prefix; already threaded through every generator's routing (Go/TS client path prefixes, Go server route matching, OpenAPI paths).
- `path` on a `service` — **new**, optional. A relative segment that composes with `basepath`: `{basepath}{service.path}{method.path}`.
- Route line under a method — **new**, optional: bare `VERB /relative/path`. No `@`, no `http` keyword, no `method =`/`path =` split. A method without one keeps today's default dispatch (`{basepath}{ServiceName}/{MethodName}`), so this is fully backward compatible and opt-in per method.
- Verbs: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, and `QUERY` (optional/experimental — thin proxy/CDN support, but same syntax, no special-casing).
- **Rejected**: `service /users` as sugar for name+path in one line. Conflates the service's generated-code identifier with its REST path; reopens the exact path→name derivation ambiguity Phase 3 already has to solve. If ergonomics matter later, it should be strict, mechanical sugar (strip `/`, PascalCase, error on collision) — not now.

### Field binding rules

- **Path params**: `{name}` in the route must match a required scalar field on the request struct, by its json/succinct-syntax field name.
- **GET / DELETE / QUERY**: no body is ever sent (`fetch()` can't do it for GET anyway). Every field not consumed by a path param becomes a query param automatically — no manual annotation.
  - Scalar arrays (`[]string`, `[]uint64`, ...) → repeated keys: `?filters=x&filters=y&filters=z`. Matches Go's `r.URL.Query()["filters"]`, JS's `URLSearchParams.getAll()`, HTML forms, and OpenAPI's own default array style.
  - Struct-valued arrays or nested structs in a GET/DELETE/QUERY request → **gen-time error**. No defined encoding; revisit only if a real need shows up.
- **POST / PUT / PATCH**: all non-path fields go in the JSON body, as today.
- **Decode order**: body → path (overwrite) → query (overwrite).

### Validation & errors

- Path/query type-coercion failures → 400 in the standard webrpc error envelope.
- Route uniqueness validated at generation time, across all services in a schema.

### Versioning: no v2 schema bump

Considered and rejected. A schema version bump guards against an *old parser* reading a *newer schema* — it doesn't protect against the actual risk here, which is a specific generator *target* parsing the new route fields successfully and silently falling back to plain-RPC dispatch, so a client built against the REST route calls a URL the server never registers.

**Instead**: every generator target must hard-error at generation time if a schema declares a route it doesn't support yet, rather than silently dropping it. Same shape as the `file`-type gating work (`MethodHasFileUpload`-style checks) — precise, per-feature, per-target, not a blunt whole-schema version gate.

## Phase 2 — Per-target codegen

Ship all targets in one PR, same as `file`: Go, TypeScript, JavaScript, Kotlin, Dart, Swift. Each target either fully implements routing or hard-errors per the rule above — no partial, silent support.

- [ ] Go: server-side routing on verb+path; client builds the real URL instead of always POSTing to `{basepath}{Service}/{Method}`.
- [ ] TypeScript/JavaScript: client builds the URL from path template + query string; server dispatcher (already moved to web-standard `Request`/`Response` for the file feature) matches verb+path.
- [ ] Kotlin/Dart/Swift: client-only (no server codegen for these targets today) — build the URL the same way.
- [ ] OpenAPI *export*: routes already have a natural OpenAPI representation (`gen/openapi` already emits one URL per service+method) — needs to emit the *real* verb+path instead of the synthetic `{basepath}{Service}/{Method}` one when a route is declared.

## Phase 3 — OpenAPI import (TODO, not yet designed in detail)

Goal: load an arbitrary third-party OpenAPI 3.x spec and generate a RIDL schema (and from there, server/client code) — closing the loop with Phase 2's export.

Decided so far:
- Path-derived service/method naming for the common REST shapes uses this convention: `GET /users` → `List`, `GET /users/{id}` → `Get`, `POST /users` → `Create`, `PUT`/`PATCH /users/{id}` → `Update`, `DELETE /users/{id}` → `Delete`. (Also usable as a naming *suggestion* for hand-written services, not just imports.)

Still TODO:
- [ ] Importer strictness default: strict (error on anything webrpc can't model) vs. lossy-with-warnings (downgrade to a warning, skip the operation). Needs a decision — likely strict-by-default with a `-lossy` opt-in flag.
- [ ] Naming collisions beyond the basic verb convention above — e.g. `operationId` present vs. absent, duplicate path-param names across nested resources (`/users/{id}/friends/{id}`) needing uniquified generated names.
- [ ] Constructs OpenAPI supports that webrpc likely can't model 1:1 — decide reject vs. approximate per construct: multiple content-types, `oneOf`/`anyOf` polymorphism, per-status-code distinct response schemas, cookie params, inline anonymous schemas needing invented names. (Multipart/form bodies are now partially coverable via the `file` core type — worth checking which OpenAPI multipart shapes map onto it before assuming this is still a rejection case.)
- [ ] Header-bound request fields: not designed at all yet for hand-written RIDL (no `http.header`-equivalent binding exists). Any OpenAPI spec using header params needs this in RIDL first.
- [ ] Re-check the very first message of the design thread — its "open questions" list is truncated after item 1 in Slack's record; worth confirming nothing beyond path-template name resolution got lost.

## Non-goals

- A schema-wide "mount path" separate from `basepath` — `basepath` already is that, and it's already threaded through every generator.
- `stream` methods getting HTTP verbs — left POST-only for now; GET-based SSE is a separate, later discussion.
