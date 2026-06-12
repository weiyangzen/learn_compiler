# Research: sources/rust/tests/ui/rfcs/rfc-2565-param-attrs/param-attrs-allowed.rs

## Purpose
- This Rust UI test focuses on attributes on function parameters. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `param-attrs-allowed.rs`.
- Source comments describe intent: self / Box<Self>.

## Important APIs/Data Structures
- Declared items include 10 fns, 1 type, 3 structs, 2 traits: `fn ffi`, `type FnType`, `fn foo`, `struct SelfStruct`, `fn foo`, `struct RefStruct`, `fn foo`, `trait RefTrait`, `fn foo`, `fn foo`, `struct BoxSelfStruct`, `fn foo`, ... plus 4 more.
- Notable crate/item attributes: `#![deny(unused_mut)]`, `#[allow(unused_mut)] a: i32,`, `#[cfg(something)] b: i32,`, `#[cfg_attr(something, cfg(nothing))] c: i32,`, `#[forbid(unused_mut)] d: i32,`, `#[deny(unused_mut)] #[warn(unused_mut)] ...`, `#[deny(unused_mut)] #[warn(unused_mut)] e: i32`, `#[deny(unused_mut)] #[warn(unused_mut)] _e: i32`, `#[allow(unused_mut)] self,`, `#[cfg(something)] a: i32,`, `... plus 9 more`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover unsafe function or ABI boundaries.

## Dependencies
- Harness compile flags: `--cfg something --check-cfg=cfg(nothing,something)`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`; `compile-flags: --cfg something --check-cfg=cfg(nothing,something)`.

## Risks
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- Compiletest directives: `check-pass`; `compile-flags: --cfg something --check-cfg=cfg(nothing,something)`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.

## Source-Local Evidence
- Line count: 101; non-empty lines: 91.
- Item count by scan: 16; inline diagnostic count: 0; directive count: 2.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
