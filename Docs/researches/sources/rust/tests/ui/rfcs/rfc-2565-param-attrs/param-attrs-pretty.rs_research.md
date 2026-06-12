# Research: sources/rust/tests/ui/rfcs/rfc-2565-param-attrs/param-attrs-pretty.rs

## Purpose
- This Rust UI test focuses on attributes on function parameters. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `param-attrs-pretty.rs`.

## Important APIs/Data Structures
- Declared items include 1 struct, 13 fns, 1 type, 1 trait: `struct W`, `fn cvar`, `type Alias`, `fn free`, `fn inherent1`, `fn inherent2`, `fn inherent3`, `fn inherent4`, `fn inherent5`, `trait A`, `fn trait1`, `fn trait2`, ... plus 4 more.
- Notable crate/item attributes: `#![feature(c_variadic)]`, `#[attr_extern]`, `#[attr_extern_cvar]`, `#[attr_alias]`, `#[attr_free]`, `#[attr_inherent_1]`, `#[attr_inherent_2]`, `#[attr_inherent_3]`, `#[attr_inherent_4]`, `#[attr_inherent_issue_64682]`, `... plus 5 more`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover unsafe function or ABI boundaries.

## Dependencies
- External crates imported in the test crate: `param_attrs`.
- Rust paths pulled into scope: `param_attrs::*`.
- Feature gates/unstable switches: `c_variadic`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `edition:2015`; `proc-macro: param-attrs.rs`; `check-pass`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `edition:2015`; `proc-macro: param-attrs.rs`; `check-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 62; non-empty lines: 42.
- Item count by scan: 16; inline diagnostic count: 0; directive count: 3.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
