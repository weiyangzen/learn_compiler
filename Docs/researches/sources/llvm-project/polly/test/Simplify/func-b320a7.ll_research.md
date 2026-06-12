# Research: sources/llvm-project/polly/test/Simplify/func-b320a7.ll

## Purpose
This LLVM IR lit test exercises the Polly regression scenario named `func-b320a7` in Polly simplification. It checks that the simplify pass keeps, removes, or merges accesses exactly as expected for the local IR pattern.

## Important APIs/Data Structures
Defined functions: none found. Important IR blocks include `entry`, `entry.split`, `for.cond8.preheader.lr.ph`, `for.cond8.preheader.us`, `for.body14.us`, `for.cond8.for.cond.cleanup13_crit_edge.us`, `for.cond.cleanup.critedge.loopexit38`, `for.cond.cleanup.critedge`, `for.cond8.preheader`. Comparison predicates under test include `sgt`, `eq`. Cast/width operations include `sext`, `zext`. Core IR operations include `br`, `add nsw`, `phi`, `getelementptr`, `load`, `store`, `add nuw`.

## Control Flow
Control starts in `entry` and proceeds through 9 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `FileCheck output patterns`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction. Loop-like blocks and induction values are central to the modeled schedule and access relations.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<optree;simplify>`, and FileCheck. Polly options in scope are `-polly-print-simplify`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 1 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model. Negative checks make accidental extra output especially visible.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly '-passes=polly-custom<optree;simplify>' -polly-print-simplify -disable-output < %s | FileCheck %s -match-full-lines`. There are 7 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
