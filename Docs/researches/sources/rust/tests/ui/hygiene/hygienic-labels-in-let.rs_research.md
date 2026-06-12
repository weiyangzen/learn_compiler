# Research: sources/rust/tests/ui/hygiene/hygienic-labels-in-let.rs

## Purpose
Test that labels injected by macros do not break hygiene. This checks cases where the macros invocations are under the rhs of a let statement. Issue #24278: The label/lifetime shadowing checker from #24162 conservatively ignores hygiene, and thus issues warnings that are both true- and false-positives for this test. It belongs to the `macro and name-resolution hygiene` cluster and exercises syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution. The compiletest mode is `run-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of macros `loop_x!`, `while_true!`, `run_once!`; functions `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `4` range-pattern token occurrence(s), `0` `match` expression(s), `4` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![allow(unreachable_code)]`, `#![allow(unused_labels)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `loop_x!`, `while_true!`, `run_once!`.
- Runtime assertions or const-evaluable assertions provide `4` direct behavioral check(s).

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution.

## Risks
- Compiler changes around syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Range-pattern tests can regress through parser recovery, pattern usefulness, exhaustiveness, or integer/float boundary handling.

## Test and Build Signals
- Compiletest directives present: `//@ run-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `82` line(s), `1` function(s), `0` trait(s), `0` impl block(s), and `3` macro definition(s).
