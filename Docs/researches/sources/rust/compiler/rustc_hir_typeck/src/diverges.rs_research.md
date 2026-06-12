# Research: sources/rust/compiler/rustc_hir_typeck/src/diverges.rs

## Purpose

`diverges.rs` defines the small state type used by HIR type checking to track whether evaluating a node may continue normally or is known to diverge through `return`, `break`, `panic`, or similar control flow. It approximates control-flow graph reachability in a compact enum used during expression checking.

## Important APIs/Data Structures

- `Diverges::Maybe` means convergence is possible or unknown without more CFG information.
- `Diverges::Always { span, custom_note }` means execution definitely does not reach the next sibling or parent. The span records the expression responsible for divergence, and `custom_note` can override the default diagnostic note.
- `Diverges::WarnedAlways` represents the same known divergence after a reachability warning has already been emitted.
- `Diverges::always(span)` constructs the common `Always` case with no custom note.
- `Diverges::is_always()` checks whether the state is at least `Always`, intentionally ignoring payload fields.

## Control Flow

The enum derives ordering and uses that ordering to implement boolean-like combination operators. `BitAnd` returns `cmp::min`, while `BitOr` returns `cmp::max`; assignment variants delegate to those operations. This allows callers to combine divergent states from different paths with concise `&`, `|`, `&=`, and `|=` operations.

`is_always` compares against an `Always` value with `DUMMY_SP` and no note. Because enum ordering ignores variant fields for the ordering boundary used here, this detects both `Always` and `WarnedAlways`.

## Dependencies

The file only depends on `std::{cmp, ops}` and `rustc_span::{DUMMY_SP, Span}`. It has no local-module dependencies beyond being consumed by the broader type checker.

## Integration Points

Expression and statement type checking can use `Diverges` to decide when code after a node is unreachable, whether `!` coercions are valid, and whether reachability warnings or custom notes have already been produced.

The `span` and `custom_note` fields are diagnostic integration points: they preserve the source expression that caused divergence and allow callers to provide more precise messages for compound constructs like fully diverging matches.

## Risks

The semantics depend on enum variant ordering. Reordering variants or adding variants without reconsidering `PartialOrd`, `BitAnd`, `BitOr`, and `is_always` would silently change divergence combination behavior.

`is_always` intentionally ignores `Always` payloads. If future logic needs to distinguish spans or notes while testing divergence, this helper would be too coarse.

## Test/Build Signals

Relevant signals are reachability and divergence UI tests: unreachable code warnings, `return`/`break`/`panic` flow, all-diverging match arms, never-type coercions, and suppression of duplicate reachability warnings after `WarnedAlways`.
