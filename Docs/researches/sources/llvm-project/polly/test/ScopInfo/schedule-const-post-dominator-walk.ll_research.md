# Research: sources/llvm-project/polly/test/ScopInfo/schedule-const-post-dominator-walk.ll

## Purpose

Regresses schedule construction for multiple loop exits where only a common exit-domain approximation is available. The IR defines `hoge`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `RUN`, `XFAIL`.
- This schedule construction test observes none visible in this file.
- The relevant IR data structures are `PHI nodes`.
- expected statements include `Stmt_bb2`, `Stmt_bb3`.

## Control Flow

The CFG includes unusual loop exits or infinite-loop structure; the pass must construct or reject a schedule without recursing indefinitely or assigning invalid domains. The source comments describe the input shape as: The SCoP contains a loop with multiple exit blocks (BBs after leaving the loop). The current implementation of deriving their domain derives only a common domain for all of the exit blocks. We disabled loops with multiple exit blocks until this is fixed. Verify that we generate the correct schedule. In older versions of Polly,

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
- The file has 40 lines and defines 1 function(s): `hoge`.
