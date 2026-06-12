# Research: sources/llvm-project/polly/test/ScopInfo/stmt_with_read_but_without_sideffect.ll

## Purpose

Ensures a side-effect-free statement and its reads are removed from ScopInfo access lists. The IR defines `setup_tone_curves`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<delicm>' -polly-print-delicm -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `RUN`.
- This SCoP modeling test observes `ReadAccess`, `MustWriteAccess`, `Reduction Type`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`, `unreachable blocks`.
- expected statements include `Stmt_for_cond7_preheader`, `Stmt_for_if_else_1`, `Stmt_for_inc_1`, `Stmt_if_else_1_last`, `Stmt_if_then_1`; memory references include `MemRef_ATH`, `MemRef_ath`, `MemRef_min_1_1__phi`, `MemRef_tmp21`; reduction classifications include `NONE`.

## Control Flow

The IR presents a focused SCoP candidate and uses FileCheck to pin down the produced context, statements, accesses, remarks, or rejection behavior. The source comments describe the input shape as: The statement Stmt_for_if_else_1 should be removed because it has no sideeffects.  But it has a use of MemRef_tmp21 that must also be removed from every list containing it. This is a test-case meant for ScopInfo, but only later pass iterate over the uses of MemRef_tmp21 of which the use by Stmt_for_if_else_1

## Dependencies

- LLVM `opt` with the new pass manager Polly plugin loaded via `%loadNPMPolly`.
- Polly ScopInfo, SCoP detection, ScalarEvolution, LoopInfo, and region analysis.
- FileCheck matching of the printed textual model.

## Integration Points

The file integrates with the Polly lit suite under `polly/test/ScopInfo` and protects the textual contract consumed by developers reviewing SCoP changes. It provides a regression fixture for ScopInfo's domain, context, and access-relation printers.

## Risks

- Small printer changes can break FileCheck even when semantics are unchanged.
- ScalarEvolution or LLVM IR canonicalization changes may alter names, domains, or access simplification.
- The test is sensitive to Polly's exact legality boundary for valid versus rejected SCoPs.

## Test/Build Signals

- Primary signal is the lit `RUN` line succeeding with FileCheck over `opt` output.
- The file has 98 lines and defines 1 function(s): `setup_tone_curves`.
- Expected output mentions `ReadAccess`, `MustWriteAccess`, `Reduction Type`.
