---
name: go-style
description: Enforces Go style and design conventions. Use when writing new Go code, reviewing Go diffs or pull requests, refactoring Go packages, or setting up a project's Go style bar. Rules 1-3 cover constructor design (initialization, parameters, dependency injection); Rule 4 covers the ctx-first parameter principle.
version: 0.4.1
author: libinops
---

# Go Style

A curated set of rules for writing idiomatic, robust Go. Each rule is numbered, self-contained, and includes a concrete bad/good example.

## When to Use

- Writing or reviewing Go code
- Designing constructors, APIs, or package structure
- Refactoring toward idiomatic Go

## Rules

### Rule 1: Constructors Must Return Fully Initialized Objects

Do not create an `X` struct inside `NewX` and then ask the caller to finish the job by invoking `x.Init()`, `x.Set(...)`, or any other method on the object. The constructor must be self-contained (stateless): it establishes everything the object needs within the call itself, so the same inputs always produce the same ready-to-use result.

Why:

- The object exists in a half-baked state between `NewX()` and the follow-up calls, and nothing in the type system prevents using it too early.
- Every caller must memorize the correct initialization order; a missed step fails at runtime, not compile time.
- It pushes the "is this object valid?" burden onto every call site — exactly what a constructor should answer once and for all.

Bad:

```go
x := NewX()
x.Init()       // easy to forget
x.SetName("a") // required before use
x.Do()         // panics or misbehaves if the above were skipped
```

Good:

```go
x, err := NewX(cfg) // everything the object needs is passed in and set up here
if err != nil {
    return err
}
x.Do() // safe to use right away
```

Notes:

- If construction can fail, return `(x, error)` instead of leaving the object uninitialized.
- If some setup is optional, use an options struct or functional options as parameters — not post-construction setters.

### Rule 2: Prefer Functional Options Over Long Parameter Lists

Do not let a constructor grow a long positional parameter list (`NewX(a, b, c, d, e)`). When a type has many parameters — especially many optional ones — accept a variadic list of `Option` functions that mutate an internal config, with defaults pre-filled inside the constructor.

Why:

- Long positional lists are hard to read and silently wrong: two adjacent parameters of the same type (two `string`s, two `int`s) can be swapped with no compile error.
- Adding a parameter later breaks every existing call site; options are backward-compatible — old callers simply never exercise the new knob.
- Defaults live in one place, and each call site overrides only what actually differs.

Bad:

```go
// Which is timeout and which is retries? Did I swap them?
func NewServer(host string, port int, timeout, retries int, tls, logging bool) *Server

s := NewServer("localhost", 8080, 30, 3, true, false)
```

Good:

```go
type Option func(*config)

func WithTimeout(d time.Duration) Option { return func(c *config) { c.timeout = d } }
func WithRetries(n int) Option        { return func(c *config) { c.retries = n } }
func WithTLS(enabled bool) Option     { return func(c *config) { c.tls = enabled } }

func NewServer(host string, opts ...Option) *Server {
    cfg := defaultConfig()
    for _, opt := range opts {
        opt(&cfg)
    }
    ... // build and return a fully initialized Server
}

s := NewServer("localhost", WithTimeout(30*time.Second), WithRetries(3), WithTLS(true))
```

Notes:

- Keep genuinely required parameters as explicit positional arguments (e.g. `host`); options are for optional/behavioral knobs.
- Composes with Rule 1: options are applied inside the constructor — the returned object is still fully initialized, never configured after the fact.
- If options need validation or mutual-exclusion logic, an options struct may be simpler; choose per situation, but never an unbounded positional list.

### Rule 3: Inject Dependencies — Accept Objects, Not Raw Materials

A constructor should receive its dependencies ready-made (`NewDB(engine)`) instead of receiving raw materials (`NewDB(url)`) and building those dependencies internally. Build each dependency with its own constructor at the call site (or in a composition root) and hand it in.

Why:

- Hidden construction hides side effects: `NewDB(url)` may open connections, load config, or touch the network inside what looks like a plain constructor, and its failure modes leak into every caller.
- Testability: with `NewDB(engine)` you can inject a fake or in-memory engine; with `NewDB(url)` every test needs a real URL or a patched dialer.
- Single responsibility: wiring the object together is the constructor's job; how each dependency is built belongs to that dependency's own constructor.
- Flexibility: callers can share one engine across many objects and swap implementations — when practical, accept the narrow interface the type actually needs, not the concrete engine.

Bad:

```go
// NewDB secretly opens the database connection.
func NewDB(url string) *DB {
    engine, err := sql.Open("postgres", url)
    if err != nil {
        panic(err) // or worse: silently ignored
    }
    return &DB{engine: engine}
}
```

Good:

```go
// The dependency is built explicitly, where its errors are handled properly.
engine, err := NewEngine(url)
if err != nil {
    return err
}
db := NewDB(engine)
```

Notes:

- Same applies transitively: inject what a type uses — never reach out and build it deep inside.
- Compose at the edge: build the dependency graph in `main()` or a composition root; keep constructors to pure wiring.
- Pairs with Rule 1 (the returned object is still fully initialized) and Rule 2 (a large dependency set can arrive via options, but the dependencies themselves stay injected).

### Rule 4: ctx as the First Parameter — But Only When Needed

Context is not free decoration. If a function needs no cancellation, no timeout, and interacts with no external service — pure in-memory computation, simple utilities like `strings.TrimSpace` — it does not need a ctx parameter. But the moment a function may block, needs to be interruptible, or sits on a request-handling call path, ctx must be threaded through as the first parameter.

Why:

- ctx is a cancellation/deadline propagation mechanism, not a generic parameter bag. Sprinkling it everywhere dilutes the signal: callers can't tell which functions actually honor it.
- Pure functions with ctx are misleading — they promise interruptibility that doesn't exist and clutter call sites (`strings.TrimSpace(ctx, s)` adds noise, not value).
- On request paths, a missing ctx means a stuck downstream call (DB, RPC, HTTP) can't be cancelled by a client disconnect or deadline — goroutines pile up and resources leak.
- Convention: ctx goes first (`func Do(ctx context.Context, ...)`), so signatures read uniformly and middleware/logging can rely on it.

Bad:

```go
// Pure utility — ctx adds nothing
func Trim(ctx context.Context, s string) string { return strings.TrimSpace(s) }

// Blocking work without ctx — uninterruptible, leaks under shutdown
func Fetch(url string) ([]byte, error) {
    resp, err := http.Get(url)
    ...
}
```

Good:

```go
// Pure function: no ctx
func Trim(s string) string { return strings.TrimSpace(s) }

// Blocking / request-path function: ctx first, propagated downstream
func Fetch(ctx context.Context, url string) ([]byte, error) {
    req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
    ...
}
```

Notes:

- When in doubt on a request path, pass ctx — the cost of threading it is tiny compared to one stuck goroutine.
- Never store ctx in a struct and never pass a nil ctx; use `context.TODO()` or `context.Background()` when unsure.
- Same honesty principle as Rule 3: the signature should reflect what the code actually depends on.
- Plan timeouts deliberately: set the deadline at the boundary where the SLA is known, size it to the downstream operation rather than copying a magic constant, make it configurable, and never leave blocking calls unbounded. On retries, budget the total deadline across attempts instead of resetting the timeout per attempt.

## Adding New Rules

Append the next rule under `## Rules` as `### Rule N: <Title>`, with a one-line statement, motivation, and bad/good examples. Keep one rule per heading.
