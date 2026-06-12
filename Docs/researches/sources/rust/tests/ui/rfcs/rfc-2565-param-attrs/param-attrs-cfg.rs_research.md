# Research: sources/rust/tests/ui/rfcs/rfc-2565-param-attrs/param-attrs-cfg.rs

## Purpose
- This Rust UI test focuses on attributes on function parameters. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `param-attrs-cfg.rs`.

## Important APIs/Data Structures
- Declared items include 11 fns, 1 type, 1 struct, 1 trait: `fn ffi`, `type FnType`, `fn foo_async`, `fn foo`, `struct RefStruct`, `fn bar_async`, `fn bar`, `fn issue_64682_associated_fn`, `trait RefTrait`, `fn bar`, `fn issue_64682_associated_fn`, `fn bar`, ... plus 2 more.
- Notable crate/item attributes: `#![deny(unused_variables)]`, `#[cfg(nothing)] a: i32,`, `#[cfg(something)] b: i32,`, `#[cfg_attr(something, cfg(nothing))] c: i32,`, `#[cfg_attr(nothing, cfg(nothing))] ...`, `#[cfg_attr(nothing, cfg(nothing))] c: i32,`, `#[cfg_attr(something, cfg(nothing))] d: i32,`, `#[cfg(something)] a: i32,`, `#[cfg(nothing)] b: i32,`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR unused variable: `a``, `^ ERROR unused variable: `b``, `^ ERROR unused variable: `c``.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover async function lowering; unsafe function or ABI boundaries.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Harness compile flags: `--cfg something --check-cfg=cfg(nothing,something)`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `compile-flags: --cfg something --check-cfg=cfg(nothing,something)`; `edition:2018`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `compile-flags: --cfg something --check-cfg=cfg(nothing,something)`; `edition:2018`.
- Inline diagnostic annotations: 3 total (3 error-oriented, 0 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 120; non-empty lines: 114.
- Item count by scan: 14; inline diagnostic count: 3; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
