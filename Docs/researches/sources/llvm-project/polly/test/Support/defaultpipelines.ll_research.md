# Research: sources/llvm-project/polly/test/Support/defaultpipelines.ll

## Purpose
This LLVM IR lit test exercises Polly support plumbing for plugin loading, pipeline wiring, dumps, debug output, or option forwarding. The IR is intentionally small so the RUN line can validate Polly driver, pass-manager, or diagnostic support behavior.

## Important APIs/Data Structures
Defined functions: `func`. Important IR blocks include `entry`, `for`, `inc`, `exit`, `return`. Comparison predicates under test include `slt`. Core IR operations include `br`, `phi`, `store`, `add nuw`.

## Control Flow
Control starts in `entry` and proceeds through 5 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `FileCheck output patterns`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes from the RUN line, and FileCheck. Polly options in scope are none beyond the pass pipeline. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 4 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly -polly -O0 -S < %s | FileCheck %s --check-prefix=CHECK --check-prefix=OFF`, `opt %loadNPMPolly -polly -O1 -S < %s | FileCheck %s --check-prefix=CHECK --check-prefix=ON`, `opt %loadNPMPolly -polly -O2 -S < %s | FileCheck %s --check-prefix=CHECK --check-prefix=ON`, plus 1 more. There are 1 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
