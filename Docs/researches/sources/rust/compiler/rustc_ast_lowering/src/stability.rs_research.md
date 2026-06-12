# Research: sources/rust/compiler/rustc_ast_lowering/src/stability.rs

## Purpose

This file centralizes stability policy for Rust external ABIs during AST lowering. It answers two questions for lowering clients: which `ExternAbi` values are considered stable, and which unstable feature gate must be enabled for each unstable ABI. It also provides a small diagnostic bridge that emits a feature error when a parsed ABI is not permitted by the current `Features` set or by span-local unstable allowances.

## Important APIs/Data Structures

- `enabled_names(features, span) -> Vec<&'static str>` returns the ABI names that are currently enabled at a span. It iterates over `ExternAbi::ALL_VARIANTS` and filters through `extern_abi_enabled`.
- `extern_abi_enabled(features, span, abi) -> Result<(), UnstableAbi>` combines static ABI stability with feature-gate checks and `Span::allows_unstable`.
- `gate_unstable_abi(sess, features, span, abi)` emits `feature_err` for ABIs that remain disallowed.
- `extern_abi_stability(abi) -> Result<(), UnstableAbi>` is the static policy table mapping stable ABIs to `Ok(())` and unstable ABIs to their feature symbols.
- `UnstableAbi` carries the rejected ABI, feature symbol, and `GateReason`.
- `GateReason` distinguishes experimental ABIs from perma-unstable implementation details.

## Control Flow

The core flow starts with `extern_abi_stability`. Stable ABIs such as Rust, C-family variants, platform calling conventions, `System`, and `EfiApi` immediately pass. Unstable ABIs return an `UnstableAbi` whose `feature` is a `sym::*` gate such as `abi_vectorcall`, `unboxed_closures`, `abi_x86_interrupt`, or `abi_custom`.

`extern_abi_enabled` calls the static policy first. If the ABI is unstable, it permits the ABI when either `features.enabled(feature)` is true or the source `Span` explicitly allows that unstable feature. Otherwise it returns the original `UnstableAbi`.

`gate_unstable_abi` is the reporting wrapper. It formats `UnstableAbi` through its `Display` implementation, then emits a session feature error with the stored feature symbol and user-facing explanation.

## Dependencies

- `rustc_abi::ExternAbi` supplies the ABI enum, `ALL_VARIANTS`, and display/name helpers.
- `rustc_feature::Features` provides enabled unstable feature checks.
- `rustc_session::Session` and `rustc_session::errors::feature_err` provide diagnostic emission.
- `rustc_span::{Span, Symbol}` and `rustc_span::symbol::sym` tie feature gates to spans and interned symbols.
- `std::fmt` supports the `Display` implementation for diagnostics.

## Integration Points

This module is part of `rustc_ast_lowering`, so its decisions protect HIR lowering from accepting unstable ABI syntax without the correct gate. Other lowering code can call `enabled_names` to produce expected-ABI lists, `extern_abi_enabled` for non-emitting checks, or `gate_unstable_abi` when it owns diagnostic emission. The file overlaps conceptually with AST validation's ABI-specific signature checks, but this file is specifically about stability gating, not semantic ABI shape restrictions.

## Risks

The main risk is policy drift: adding a new `ExternAbi` requires updating this match or the compiler may fail to compile due to non-exhaustiveness, but choosing the wrong feature symbol or `GateReason` would produce misleading gate behavior. Another risk is inconsistent gating if other compiler phases duplicate ABI stability policy instead of going through this table. `Span::allows_unstable` also means generated or internal spans can bypass ordinary feature checks, so callers must pass the correct source span.

## Test/Build Signals

Build coverage should come from compiling `rustc_ast_lowering` and any workspace check that typechecks the exhaustive `ExternAbi` match. Behavioral signals are UI tests around unstable ABIs, feature-gated ABIs, internal ABIs such as `Unadjusted` or `RustInvalid`, and diagnostics produced by `feature_err`. A useful regression test adds or exercises one ABI per `GateReason` category and confirms the emitted feature name and message.
