# Research: sources/llvm-project/polly/test/Simplify/out-of-scop-use-in-region-entry-phi-node.ll

## Purpose
This LLVM IR lit test exercises the Polly regression scenario named `out-of-scop-use-in-region-entry-phi-node` in Polly simplification. It checks that the simplify pass keeps, removes, or merges accesses exactly as expected for the local IR pattern.

## Important APIs/Data Structures
Defined functions: `hoge`. Important IR blocks include `bb`, `bb2`, `bb3`, `bb8`, `bb9`, `bb11`, `bb12`. Comparison predicates under test include `eq`. Core IR operations include `br`, `load`, `phi`, `getelementptr`.

## Control Flow
Control starts in `bb` and proceeds through 7 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `MustWriteAccess`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<simplify>`, and FileCheck. Polly options in scope are `-polly-stmt-granularity=bb`, `-polly-print-scops`, `-polly-print-simplify`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 1 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<simplify>' -polly-print-scops -polly-print-simplify -disable-output < %s 2>&1 | FileCheck %s`. There are 3 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
