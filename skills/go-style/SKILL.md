---
name: go-style
description: Enforces Go style and design conventions. Use when writing new Go code, reviewing Go diffs or pull requests, refactoring Go packages, or setting up a project's Go style bar. Rule 1 covers constructor initialization, Rule 2 covers constructor parameters.
version: 0.2.0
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

## Adding New Rules

Append the next rule under `## Rules` as `### Rule N: <Title>`, with a one-line statement, motivation, and bad/good examples. Keep one rule per heading.
