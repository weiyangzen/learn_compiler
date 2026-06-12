# Research: sources/llvm-project/polly/test/ScopInliner/simple-inline-loop.ll

## Purpose
This LLVM IR lit test exercises SCoP inliner behavior around calls, declarations, and invariant loads. It uses Polly inliner-related pass behavior and FileCheck assertions to ensure call handling preserves surrounding SCoP semantics.

## Important APIs/Data Structures
Defined functions: `to_be_inlined`, `inline_site`. Important IR blocks include `entry`, `entry.split`, `for.body`, `for.end`. Comparison predicates under test include `eq`. Core IR operations include `br`, `phi`, `getelementptr`, `load`, `mul nsw`, `store`, `add nuw`, `call`.

## Control Flow
Control starts in `entry` and proceeds through 4 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `FileCheck output patterns`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction. Loop-like blocks and induction values are central to the modeled schedule and access relations. Calls inside or around the candidate region trigger the inlining-specific behavior.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `cgscc(polly-inline),polly-custom<print-scops>`, and FileCheck. Polly options in scope are `-polly-detect-full-functions`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 1 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly -polly-detect-full-functions '-passes=cgscc(polly-inline),polly-custom<print-scops>' -disable-output < %s | FileCheck %s`. There are 1 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
