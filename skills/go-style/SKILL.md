---
name: go-style
description: Enforces Go style and design conventions. Use when writing new Go code, reviewing Go diffs or pull requests, refactoring Go packages, or setting up a project's Go style bar. Rule 1 covers constructor design; more rules to follow.
version: 0.1.0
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

## Adding New Rules

Append the next rule under `## Rules` as `### Rule N: <Title>`, with a one-line statement, motivation, and bad/good examples. Keep one rule per heading.
