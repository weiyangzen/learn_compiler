# Research: sources/rust/compiler/rustc_mir_build/src/errors.rs

## Purpose

This file centralizes diagnostic and subdiagnostic definitions for `rustc_mir_build`. It provides strongly typed error/lint payloads for unsafe checking, pattern exhaustiveness and constant-pattern validation, borrow conflicts in pattern lowering, irrefutable pattern lints, and experimental `#[loop_match]`/`#[const_continue]` diagnostics.

## Important APIs/Data Structures

- Unsafe-checking diagnostics:
  - `CallToDeprecatedSafeFnRequiresUnsafe` and multipart suggestion subdiagnostic.
  - `UnsafeOpInUnsafeFn...` lint payloads for unsafe function calls, inline asm, unsafe fields, statics, raw pointers, union fields, layout-constrained fields, target-feature calls, and unsafe binder casts.
  - Hard-error counterparts such as `CallToUnsafeFunctionRequiresUnsafe`, `UseOfInlineAssemblyRequiresUnsafe`, `DerefOfRawPointerRequiresUnsafe`, `AccessToUnionFieldRequiresUnsafe`, and `CallDropExplicitlyRequiresUnsafe`.
  - `UnsafeNotInheritedNote`, `UnsafeNotInheritedLintNote`, `UnusedUnsafe`, and `UnusedUnsafeEnclosing`.
- Pattern diagnostics:
  - `NonExhaustivePatternsTypeNotEmpty`, `NonExhaustiveMatchAllArmsGuarded`, `UnreachablePattern`, `PatternNotCovered`, `NonEmptyNeverPattern`.
  - Constant/pattern validity diagnostics such as `StaticInPattern`, `ConstParamInPattern`, `NonConstPath`, `UnionPattern`, `TypeNotStructural`, `TypeNotPartialEq`, `InvalidPattern`, `UnsizedPattern`, `NaNPattern`, and `PointerPattern`.
  - Suggestion helpers including `WantedConstant`, `SuggestEq`, `Inform`, `InterpretedAsConst`, `InterpretedAsConstSugg`, `AdtDefinedHere`, `SuggestLet`, and `MiscPatternSuggestion`.
- Pattern borrow/conflict diagnostics:
  - `BorrowOfMovedValue`, `MultipleMutBorrows`, `AlreadyBorrowed`, `AlreadyMutBorrowed`, `MovedWhileBorrowed`, and `Conflict`.
- Irrefutable pattern diagnostics:
  - `IrrefutableLetPatternsIfLet`, `IrrefutableLetPatternsIfLetGuard`, `IrrefutableLetPatternsLetElse`, `LetElseReplacementSuggestion`, and `IrrefutableLetPatternsWhileLet`.
- Loop-match/const-continue diagnostics:
  - `LoopMatchInvalidUpdate`, `LoopMatchInvalidMatch`, `LoopMatchUnsupportedType`, `LoopMatchBadStatements`, `LoopMatchBadRhs`, `LoopMatchMissingAssignment`, `LoopMatchArmWithGuard`, `ConstContinueNotMonomorphicConst`, `ConstContinueBadConst`, `ConstContinueMissingLabelOrValue`, and `ConstContinueUnknownJumpTarget`.

## Control Flow

Most definitions are declarative structs/enums annotated with `#[derive(Diagnostic)]` or `#[derive(Subdiagnostic)]`. The rustc diagnostic derive machinery turns their fields and attributes into emitted diagnostics.

Manual control flow appears in:

- `impl Subdiagnostic for UnsafeNotInheritedLintNote`: adds a note about unsafe function bodies and a tool-only multipart suggestion to wrap the body in an unsafe block.
- `impl Diagnostic for NonExhaustivePatternsTypeNotEmpty`: builds a diagnostic dynamically, adds type notes, handles non-exhaustive and reference-inhabitedness cases, and emits either a wildcard-arm suggestion for empty match bodies or a help message.
- `impl Subdiagnostic for AdtDefinedHere`: attaches the ADT definition span and variant spans to the diagnostic.

## Dependencies

- `rustc_errors` diagnostic traits, levels, `Diag`, `MultiSpan`, applicability, and diagnostic code constants.
- `rustc_macros::{Diagnostic, Subdiagnostic}` derive macros.
- `rustc_middle::ty::{self, Ty}` for diagnostic payloads involving types and ADTs.
- `rustc_pattern_analysis` uncovered-pattern diagnostics and `RustcPatCtxt`.
- `rustc_span` `Span`, `Ident`, and `Symbol`.

## Integration Points

`check_unsafety.rs` consumes the unsafe diagnostics and subdiagnostics defined here. THIR pattern checking and match analysis use the pattern exhaustiveness, structural-match, borrow-conflict, irrefutability, and const-pattern diagnostics. `builder/scope.rs` uses the const-continue diagnostics when lowering `#[const_continue]` control flow. Diagnostic field names and fluent message keys are part of rustc's UI-test surface.

## Risks

- Diagnostic derives are sensitive to field names, labels, applicability, and fluent message identifiers; small changes can break UI output.
- Unsafe diagnostics have many near-duplicate variants split by lint-vs-error and unsafe-op-in-unsafe-fn mode, so keeping messages consistent is difficult.
- Manual diagnostics must preserve notes and suggestions for non-exhaustive matches and unsafe-not-inherited lint behavior.
- Suggestion applicability must remain conservative; marking uncertain rewrites as machine-applicable can cause bad automated fixes.
- Some output includes type formatting and def-path strings, so changes can have broad UI-test impact.

## Test/Build Signals

- Build signal: diagnostic derive expansion verifies field names and annotation compatibility.
- UI tests for E0133, `unused_unsafe`, `unsafe_op_in_unsafe_fn`, pattern exhaustiveness, unreachable patterns, const patterns, irrefutable let patterns, borrow conflicts in patterns, and loop-match/const-continue features are the main regression signals.
- Snapshot-style compiler UI tests are expected to change if diagnostic wording, labels, notes, or suggestions in this file change.
