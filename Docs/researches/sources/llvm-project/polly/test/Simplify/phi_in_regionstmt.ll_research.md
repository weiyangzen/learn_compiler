# Research: sources/llvm-project/polly/test/Simplify/phi_in_regionstmt.ll

## Purpose
This LLVM IR lit test exercises the Polly regression scenario named `phi_in_regionstmt` in Polly simplification. It checks that the simplify pass keeps, removes, or merges accesses exactly as expected for the local IR pattern.

## Important APIs/Data Structures
Defined functions: `AssignQuantParam`. Important IR blocks include `entry`, `entry.split`, `land.lhs.true`, `if.else`, `if.end161`, `if.else121.us.6`, `if.else135.us.6`, `if.else121.us.7`. Comparison predicates under test include `eq`. Core IR operations include `br`, `getelementptr`, `load`, `store`, `phi`.

## Control Flow
Control starts in `entry` and proceeds through 8 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `FileCheck output patterns`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<simplify>`, and FileCheck. Polly options in scope are `-polly-print-simplify`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 1 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly '-passes=polly-custom<simplify>' -polly-print-simplify -disable-output -aa-pipeline=basic-aa < %s | FileCheck %s -match-full-lines`. There are 1 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
