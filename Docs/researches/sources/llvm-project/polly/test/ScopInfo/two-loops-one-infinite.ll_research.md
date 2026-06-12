# Research: sources/llvm-project/polly/test/ScopInfo/two-loops-one-infinite.ll

## Purpose
This LLVM IR lit test exercises the Polly regression scenario named `two-loops-one-infinite` in the `polly-custom<scops>` SCoPInfo pipeline. It prints Polly SCoP analysis and uses FileCheck to pin modeled domains, contexts, statements, and memory accesses.

## Important APIs/Data Structures
Defined functions: `foo`. Declared external symbols/intrinsics: `goo`. Important IR blocks include `while.body.us.preheader`, `while.body.us`, `while.body.13.us58.preheader`, `if.then.us`, `while.body.13.us58`, `while.end.21.loopexit145`. Comparison predicates under test include `sgt`, `slt`. Core IR operations include `load`, `add nsw`, `br`, `phi`, `add nuw`, `call`.

## Control Flow
Control starts in `while.body.us.preheader` and proceeds through 6 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `Statements`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction. Loop-like blocks and induction values are central to the modeled schedule and access relations.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<scops>`, and FileCheck. Polly options in scope are `-polly-print-detect`, `-polly-print-scops`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 1 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model. Negative checks make accidental extra output especially visible.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`. There are 1 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
