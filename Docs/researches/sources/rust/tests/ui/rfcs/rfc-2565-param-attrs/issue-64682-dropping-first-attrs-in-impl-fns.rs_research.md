# Research: sources/rust/tests/ui/rfcs/rfc-2565-param-attrs/issue-64682-dropping-first-attrs-in-impl-fns.rs

## Purpose
- This Rust UI test focuses on attributes on function parameters. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `issue-64682-dropping-first-attrs-in-impl-fns.rs`.

## Important APIs/Data Structures
- Declared items include 4 fns: `fn hello`, `fn hello2`, `fn hello_self`, `fn main`.
- Notable crate/item attributes: `#[rename_params(send_help)]`, `#[a1] #[a2] &self,`, `#[a1] #[a2] a: i32,`, `#[what = "how"] b: i32,`, `#[angery(true)] c: u32`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.

## Dependencies
- External crates imported in the test crate: `param_attrs`.
- Rust paths pulled into scope: `param_attrs::rename_params`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `proc-macro: param-attrs.rs`; `check-pass`.

## Risks
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `proc-macro: param-attrs.rs`; `check-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 21; non-empty lines: 16.
- Item count by scan: 4; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
