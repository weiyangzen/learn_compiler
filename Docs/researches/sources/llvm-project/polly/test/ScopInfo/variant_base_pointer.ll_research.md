# Research: sources/llvm-project/polly/test/ScopInfo/variant_base_pointer.ll

## Purpose
This LLVM IR lit test exercises the Polly regression scenario named `variant_base_pointer` in the `polly-custom<scops>` SCoPInfo pipeline. It prints Polly SCoP analysis and uses FileCheck to pin modeled domains, contexts, statements, and memory accesses.

## Important APIs/Data Structures
Defined functions: `cli_hex2int`. Declared external symbols/intrinsics: `__ctype_b_loc`. Important IR blocks include `entry`, `if.end`, `if.then.2`, `if.end.3`, `cleanup`. Core IR operations include `load`, `call`, `br`, `store`.

## Control Flow
Control starts in `entry` and proceeds through 5 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `FileCheck output patterns`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<scops>`, `polly<no-default-opts>`, and FileCheck. Polly options in scope are `-polly-ignore-aliasing`, `-polly-invariant-load-hoisting=true`, `-polly-print-detect`, `-polly-print-scops`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 2 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model. Negative checks make accidental extra output especially visible.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly -polly-ignore-aliasing -polly-invariant-load-hoisting=true '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`, `opt %loadNPMPolly -polly-ignore-aliasing -polly-invariant-load-hoisting=true '-passes=polly<no-default-opts>' -disable-output < %s`. There are 1 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
