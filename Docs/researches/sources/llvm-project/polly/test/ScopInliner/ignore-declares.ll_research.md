# Research: sources/llvm-project/polly/test/ScopInliner/ignore-declares.ll

## Purpose
This LLVM IR lit test exercises SCoP inliner behavior around calls, declarations, and invariant loads. It uses Polly inliner-related pass behavior and FileCheck assertions to ensure call handling preserves surrounding SCoP semantics.

## Important APIs/Data Structures
Defined functions: none found. Declared external symbols/intrinsics: `foo`. Important IR blocks include none found.

## Control Flow
The module is deliberately minimal; execution is less important than how the RUN line drives Polly and how FileCheck observes pass output.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `cgscc(polly-inline),polly-custom<print-scops>`, and FileCheck. Polly options in scope are `-polly-detect-full-functions`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 1 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly -polly-detect-full-functions '-passes=cgscc(polly-inline),polly-custom<print-scops>' -disable-output < %s`. There are 0 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
