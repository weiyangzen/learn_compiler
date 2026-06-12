# Research: sources/llvm-project/polly/test/ScopInfo/schedule-constuction-endless-loop2.ll

## Purpose

Covers a second endless-loop schedule construction pattern that must not form a SCoP. The IR defines `int_upsample`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK-NOT`, `RUN`.
- This schedule construction test observes `Statements`.
- The relevant IR data structures are `PHI nodes`, `loads`, `stores`, `integer comparisons`.
- the checks focus on whether the candidate SCoP is accepted, rejected, or reported without crashing.

## Control Flow

The CFG includes unusual loop exits or infinite-loop structure; the pass must construct or reject a schedule without recursing indefinitely or assigning invalid domains. The source comments describe the input shape as: Check that we do not build a SCoP and do not crash. Function Attrs: nounwind uwtable

## Dependencies

- LLVM `opt` with the new pass manager Polly plugin loaded via `%loadNPMPolly`.
- Polly ScopInfo, SCoP detection, ScalarEvolution, LoopInfo, and region analysis.
- FileCheck matching of the printed textual model.

## Integration Points

The file integrates with the Polly lit suite under `polly/test/ScopInfo` and protects the textual contract consumed by developers reviewing SCoP changes. It exercises schedule-tree construction before later optimization or AST emission consumes the schedule.

## Risks

- Small printer changes can break FileCheck even when semantics are unchanged.
- ScalarEvolution or LLVM IR canonicalization changes may alter names, domains, or access simplification.
- Malformed CFGs with multiple exits or infinite loops can trigger nontermination or invalid schedule dimensions.

## Test/Build Signals

- Primary signal is the lit `RUN` line succeeding with FileCheck over `opt` output.
- The file has 37 lines and defines 1 function(s): `int_upsample`.
- Expected output mentions `Statements`.
