# Research: sources/rust/compiler/rustc_mir_transform/src/validate.rs

## Purpose
This file validates MIR invariants throughout the MIR pipeline. It checks CFG structure, cleanup/unwind rules, phase-specific statement and terminator legality, type consistency, debuginfo consistency, and optimized MIR restrictions.

## Important APIs and Data Structures
`Validator` is a required `MirPass` parameterized by a `when` string describing the pipeline point. `CfgChecker` validates structural invariants that must be stable under generic substitution. `TypeChecker` validates type-sensitive invariants and returns accumulated failures from `validate_types`. `DebuginfoChecker` backs `validate_debuginfos`.

`EdgeKind` distinguishes normal from unwind edges. The checker uses `DenseBitSet` for reachable blocks, `FxHashMap` and `IndexVec` for cleanup-control analysis, and `FxHashSet` for duplicate switch-value detection.

## Control Flow
`Validator::run_pass` skips intrinsic and virtual bodies, computes whether the body is allowed to unwind based on phase and ABI, runs `CfgChecker`, validates cleanup control flow, runs `validate_types`, runs `validate_debuginfos`, and rejects free regions in optimized runtime item MIR.

`CfgChecker` visits statements and terminators. It validates target block indices, start-block predecessor absence, cleanup/non-cleanup edge rules, unwind action legality, critical call edges after optimization, packed call destinations/arguments, forbidden post-phase constructs, duplicate switch values, source scope validity, and forced-inline functions that survived optimized MIR.

`TypeChecker` validates operand copy constraints under `-Zvalidate-mir`, projection legality and field types, debuginfo projections, place restrictions, assignment type compatibility, aggregate field types, raw pointer aggregate shape, rvalue operator operand kinds, cast kinds, intrinsic argument types, switch value widths, callable terminators, and local-declaration constraints such as `DerefTemp`.

`DebuginfoChecker` verifies statement debuginfo only refers to locals retained in body variable debug info.

## Dependencies
The validator depends heavily on `rustc_middle::mir`, MIR visitors, type layout and trait-selection APIs, `TyCtxt`, ABI utilities, lint/source-scope metadata, debuginfo dataflow helpers, and local utility functions such as `most_packed_projection`, `relate_types`, and `sub_types`.

## Integration Points
This file is a guardrail for nearly every MIR transform. Other passes call `validate_types` directly when they need faster generic-instantiation-sensitive validation. The inliner uses type validation in contexts where optimized MIR may not be available. `strip_debuginfo` and other debug-info-altering passes rely on `validate_debuginfos` invariants.

## Risks
Validation must distinguish structural invariants from type invariants because generic substitution can change type-level facts. Overly strict checks can reject valid intermediate MIR phases, while overly loose checks can let unsound MIR reach codegen. Cleanup control-flow validation is subtle because it contracts cleanup dominator regions and detects multi-exit or cyclic cleanup shapes.

## Test and Build Signals
Strong signals include the compiler test suite with `-Zvalidate-mir`, MIR opt tests around each phase boundary, codegen tests for no critical call edges, coroutine/closure layout tests, debuginfo tests, and UI tests for invalid MIR diagnostics. Internal failures surface as `span_bug!` reports naming the body, pipeline point, and MIR location.
