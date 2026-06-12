# Research: sources/llvm-project/polly/test/ScopInfo/switch-5.ll

## Purpose

Regresses switch-driven multiple loop exits and the disabled multiple-exit SCoP path. The IR defines `f`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`, `RUN: opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s 2>&1 | FileCheck %s --check-prefix=AST`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `AST`, `AST-NEXT`, `CHECK`, `CHECK-NEXT`, `RUN`, `XFAIL`.
- This switch control flow test observes `Statements`, `Domain`, `Schedule`, `ReadAccess`, `MustWriteAccess`, `Reduction Type`.
- The relevant IR data structures are `PHI nodes`, `switch terminators`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`.
- expected statements include `Stmt_for_body`; memory references include `MemRef_A`; reduction classifications include `+`.

## Control Flow

Control reaches a `switch` and case-specific blocks, often inside or around a loop; FileCheck verifies that each case receives the expected domain, schedule position, and access relation. The source comments describe the input shape as: The SCoP contains a loop with multiple exit blocks (BBs after leaving the loop). The current implementation of deriving their domain derives only a common domain for all of the exit blocks. We disabled loops with multiple exit blocks until this is fixed. void f(int *A, int *B, int N) {

## Dependencies

- LLVM `opt` with the new pass manager Polly plugin loaded via `%loadNPMPolly`.
- Polly ScopInfo, SCoP detection, ScalarEvolution, LoopInfo, and region analysis.
- FileCheck matching of the printed textual model.
- Polly AST generation through `polly-custom<ast>`.

## Integration Points

The file integrates with the Polly lit suite under `polly/test/ScopInfo` and protects the textual contract consumed by developers reviewing SCoP changes. It links CFG-region modeling to AST generation for multi-branch affine control flow.

## Risks

- Small printer changes can break FileCheck even when semantics are unchanged.
- ScalarEvolution or LLVM IR canonicalization changes may alter names, domains, or access simplification.
- Case-domain mistakes can miscompile switch-controlled loops or produce invalid generated AST conditions.

## Test/Build Signals

- Primary signal is the lit `RUN` line succeeding with FileCheck over `opt` output.
- The file has 86 lines and defines 1 function(s): `f`.
- Expected output mentions `Statements`, `Domain`, `Schedule`, `ReadAccess`, `MustWriteAccess`, `Reduction Type`.
- A secondary AST-printing RUN line checks generated control flow.
