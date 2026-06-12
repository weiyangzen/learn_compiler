# Research: sources/llvm-project/polly/test/ScopInfo/stmt_split_phi_in_stmt.ll

## Purpose

Tests splitting behavior when a PHI belongs to the statement being modeled. The IR defines `func`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb -polly-print-instructions '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `RUN`.
- This statement splitting test observes `Statements`, `Domain`, `Schedule`, `ReadAccess`, `MustWriteAccess`, `Reduction Type`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `stores`, `integer comparisons`, `floating-point arithmetic`.
- expected statements include `Stmt_Stmt`, `Stmt_Stmt_b`, `Stmt_for_inc`; memory references include `MemRef_A`, `MemRef_B`, `MemRef_C`, `MemRef_phi__phi`; reduction classifications include `NONE`.

## Control Flow

The loop body is intentionally arranged so Polly may need to split a basic block into multiple modeled statements around stores, PHIs, scalar dependences, or region exits. The source comments describe the input shape as: Function Attrs: noinline nounwind uwtable

## Dependencies

- LLVM `opt` with the new pass manager Polly plugin loaded via `%loadNPMPolly`.
- Polly ScopInfo, SCoP detection, ScalarEvolution, LoopInfo, and region analysis.
- FileCheck matching of the printed textual model.

## Integration Points

The file integrates with the Polly lit suite under `polly/test/ScopInfo` and protects the textual contract consumed by developers reviewing SCoP changes. It connects statement construction with scalar-dependence modeling so later scheduling sees the right granularity.

## Risks

- Small printer changes can break FileCheck even when semantics are unchanged.
- ScalarEvolution or LLVM IR canonicalization changes may alter names, domains, or access simplification.
- Incorrect splitting can drop scalar dependences, duplicate writes, or reorder accesses across stores.

## Test/Build Signals

- Primary signal is the lit `RUN` line succeeding with FileCheck over `opt` output.
- The file has 75 lines and defines 1 function(s): `func`.
- Expected output mentions `Statements`, `Domain`, `Schedule`, `ReadAccess`, `MustWriteAccess`, `Reduction Type`.
