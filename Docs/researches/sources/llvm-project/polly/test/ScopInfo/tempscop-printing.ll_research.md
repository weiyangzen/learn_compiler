# Research: sources/llvm-project/polly/test/ScopInfo/tempscop-printing.ll

## Purpose
This LLVM IR lit test exercises the Polly regression scenario named `tempscop-printing` in the `polly-custom<scops>` SCoPInfo pipeline. It prints Polly SCoP analysis and uses FileCheck to pin modeled domains, contexts, statements, and memory accesses.

## Important APIs/Data Structures
Defined functions: `f`, `g`. Important IR blocks include `entry`, `for.i`, `entry.next`, `for.j`, `for.i.end`, `return`. Comparison predicates under test include `eq`. Core IR operations include `load`, `br`, `phi`, `add nsw`, `getelementptr`, `store`.

## Control Flow
Control starts in `entry` and proceeds through 6 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `Statements`, `Domain`, `Schedule`, `MustWriteAccess`, `ReadAccess`, `Function:`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction. Loop-like blocks and induction values are central to the modeled schedule and access relations.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<scops>`, and FileCheck. Polly options in scope are `-polly-invariant-load-hoisting=true`, `-polly-print-scops`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 1 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly -aa-pipeline=basic-aa -polly-invariant-load-hoisting=true '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`. There are 24 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
