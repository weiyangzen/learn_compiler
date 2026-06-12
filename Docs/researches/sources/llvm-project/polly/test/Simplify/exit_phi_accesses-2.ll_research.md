# Research: sources/llvm-project/polly/test/Simplify/exit_phi_accesses-2.ll

## Purpose
This LLVM IR lit test exercises the Polly regression scenario named `exit_phi_accesses-2` in Polly simplification. It checks that the simplify pass keeps, removes, or merges accesses exactly as expected for the local IR pattern.

## Important APIs/Data Structures
Defined functions: `foo`. Important IR blocks include `entry`, `header`, `body`, `after`, `exit`. Comparison predicates under test include `ne`. Core IR operations include `phi`, `br`, `getelementptr`, `add nuw`, `load`.

## Control Flow
Control starts in `entry` and proceeds through 5 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `FileCheck output patterns`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<simplify>`, and FileCheck. Polly options in scope are `-polly-print-scops`, `-polly-print-simplify`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 1 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly '-passes=polly-custom<simplify>' -polly-print-scops -polly-print-simplify -disable-output < %s | FileCheck %s`. There are 3 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
