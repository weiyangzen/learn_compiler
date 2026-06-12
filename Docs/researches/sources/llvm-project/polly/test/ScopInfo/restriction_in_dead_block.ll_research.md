# Research: sources/llvm-project/polly/test/ScopInfo/restriction_in_dead_block.ll

## Purpose

Verifies dead-block restrictions do not introduce an empty invalid context from a wrap that only occurs on unreachable paths. The IR defines `f`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `RUN`.
- This SCoP modeling test observes `Context`, `Invalid Context`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `stores`, `integer comparisons`.
- the checks focus on whether the candidate SCoP is accepted, rejected, or reported without crashing.

## Control Flow

The IR presents a focused SCoP candidate and uses FileCheck to pin down the produced context, statements, accesses, remarks, or rejection behavior. The source comments describe the input shape as: Verify we do not generate an empty invalid context only because the wrap in the second conditional will always happen if the block is executed. void f(char *A, char N) { for (char i = 0; i < 10; i++) { if (N > 0)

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
- The file has 55 lines and defines 1 function(s): `f`.
- Expected output mentions `Context`, `Invalid Context`.
