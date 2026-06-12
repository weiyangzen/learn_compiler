# Research: sources/llvm-project/polly/test/Simplify/gemm.ll

## Purpose
This LLVM IR lit test exercises the Polly regression scenario named `gemm` in Polly simplification. It checks that the simplify pass keeps, removes, or merges accesses exactly as expected for the local IR pattern.

## Important APIs/Data Structures
Defined functions: `gemm`. Declared external symbols/intrinsics: `llvm.lifetime.start`, `llvm.lifetime.end`. Important IR blocks include `bb`, `bb3`, `bb4`, `bb5`, `bb6`, `bb7`, `bb8`, `bb10`, `bb11`, `bb12`, plus 6 more. Comparison predicates under test include `ne`. Core IR operations include `br`, `phi`, `getelementptr`, `load`, `add nuw`, `store`.

## Control Flow
Control starts in `bb` and proceeds through 16 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `MustWriteAccess`, `ReadAccess`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<import-jscop;simplify-0>`, and FileCheck. Polly options in scope are `-polly-print-simplify`, `-polly-import-jscop-postfix=transformed`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 1 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly '-passes=polly-custom<import-jscop;simplify-0>' -polly-print-simplify -polly-import-jscop-postfix=transformed -disable-output < %s | FileCheck %s`. There are 13 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
