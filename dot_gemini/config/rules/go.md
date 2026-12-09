---
trigger: glob
globs: "*.go, **/*.go"
description: "Go coding and test conventions."
---

# Go Rules

- Follow the official Google Go style guide.
- Don't use "failed to" for Go errors; use an active verb describing the operation that was interrupted (e.g., `"creating user: %v"` instead of `"failed to create user: %v"`).
- **Consumer-side minimal interfaces**: Define minimal interfaces at the consumer site (where they are used), with only the methods that module needs, rather than wide provider-side interfaces.
- Prefer the term "fake" over "mock", since we shouldn't be using mocking libraries.
- Don't create type aliases.
- Don't use `internal` packages except when the project is a shared library.
- Use the standard `testing` library plus Google's `cmp` library.
- **Test assertion messages (`got` before `want`)**: Follow Go's [TestComments got-before-want style](https://go.dev/wiki/TestComments#got-before-want). Put the actual value before the expected value and use `want` instead of `expected` (e.g., `YourFunc(%v) = %v, want %v`, `got %v, want %v`, or `diff (-want +got): %v` when using `cmp.Diff` — never `expected X, got Y` or `expected ... to return ...`).
- **Concise, flat tests**: Prefer straightforward, declarative assertions over conditionals, accumulators, or unnecessary helpers inside tests. Don't create independent sub-tests with `t.Run`; use identifiers (not prose) for sub-test names.
- **Deterministic concurrency/time tests**: Prefer `testing/synctest`, Go 1.27 `httptest.NewTestServer(t, handler)`, or channel synchronization over fragile wall-clock sleeps.
