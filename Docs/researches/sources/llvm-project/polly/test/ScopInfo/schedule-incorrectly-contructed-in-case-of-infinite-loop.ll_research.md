# Research: sources/llvm-project/polly/test/ScopInfo/schedule-incorrectly-contructed-in-case-of-infinite-loop.ll

## Purpose

Regresses domain generation and schedule construction in the presence of an explicit infinite loop. The IR defines `hoge`, `hoge2`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly -polly-process-unprofitable '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `RUN`.
- This schedule construction test observes none visible in this file.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `integer comparisons`, `unreachable blocks`.
- the checks focus on whether the candidate SCoP is accepted, rejected, or reported without crashing.

## Control Flow

The CFG includes unusual loop exits or infinite-loop structure; the pass must construct or reject a schedule without recursing indefinitely or assigning invalid domains. The source comments describe the input shape as: This test contains a infinite loop (bb13) and crashed the domain generation at some point. Just verify it does not anymore.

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
- The file has 91 lines and defines 2 function(s): `hoge`, `hoge2`.
