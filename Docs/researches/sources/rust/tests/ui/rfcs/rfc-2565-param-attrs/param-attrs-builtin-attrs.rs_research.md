# Research: sources/rust/tests/ui/rfcs/rfc-2565-param-attrs/param-attrs-builtin-attrs.rs

## Purpose
- This Rust UI test focuses on attributes on function parameters. It is contains inline expected diagnostics, using a compact crate to pin compiler behavior for `param-attrs-builtin-attrs.rs`.
- Source comments describe intent: / Foo / / Bar / / Baz.

## Important APIs/Data Structures
- Declared items include 9 fns, 1 type, 2 structs, 1 trait: `fn ffi`, `type FnType`, `fn foo`, `struct SelfStruct`, `fn foo`, `fn issue_64682_associated_fn`, `struct RefStruct`, `fn foo`, `trait RefTrait`, `fn foo`, `fn issue_64682_associated_fn`, `fn foo`, ... plus 1 more.
- Notable crate/item attributes: `#[test] a: i32,`, `#[must_use]`, `#[no_mangle] b: i32,`, `#[test] a: u32,`, `#[no_mangle] b: i32`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ ERROR documentation comments cannot be applied to function`, `^ ERROR expected non-macro attribute, found attribute macro`, `^ ERROR allow, cfg, cfg_attr, deny, expect, forbid, and warn are the only allowed built-in attributes in function parameters`, `| WARN attribute cannot be used on`, `| WARN previously accepted`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- The file depends primarily on the Rust standard prelude and compiletest harness directives in its own source.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- ABI/linkage details are platform-sensitive; compiletest revisions or target filters must guard unsupported configurations.

## Test/Build Signals
- No explicit `//@` mode directive appears, so the default UI compile/check behavior applies.
- Inline diagnostic annotations: 5 total (3 error-oriented, 2 warning-oriented, 0 note/help-oriented by text scan).

## Source-Local Evidence
- Line count: 206; non-empty lines: 198.
- Item count by scan: 13; inline diagnostic count: 5; directive count: 0.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
