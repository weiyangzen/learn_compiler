# Research: sources/rust/compiler/rustc_mir_transform/src/check_call_recursion.rs

## Purpose
This lint detects unconditional recursion in function bodies and recursive `Drop` implementations. It reports cases where every reachable path either recurses or keeps flowing without a non-recursive exit.

## Important APIs/data structures
The file defines `CheckCallRecursion` and `CheckDropRecursion` as `MirLint`s. The core search uses `TriColorDepthFirstSearch`, a `Search` visitor, `TerminatorClassifier`, `CallRecursion`, and `RecursiveDrop`. It emits the `UNCONDITIONAL_RECURSION` lint via `errors::UnconditionalRecursion`.

## Control flow
`CheckCallRecursion` runs only on local functions and associated functions, capturing trait arguments when linting trait/impl methods. `CheckDropRecursion` recognizes `Drop::drop` implementations and extracts the dropped type from the `&mut self` signature. `check_recursion` runs a tri-color DFS over basic blocks. Encountering a CFG loop, return-like terminator, diverging inline asm, or other non-recursive escape breaks with `NonRecursive`; settled recursive terminators are recorded. If no non-recursive escape is found and recursive call sites were reached, the lint is emitted.

## Dependencies
The lint depends on graph traversal from `rustc_data_structures`, MIR terminator classification, type normalization and instance resolution, HIR definition kinds, the `Drop` lang item, and lint emission APIs.

## Integration points
It integrates with the MIR lint pass manager rather than mutating MIR. Call recursion resolution uses `Instance::try_resolve` and trait argument matching so default trait methods are not confused with different impl instantiations. Drop recursion requires drop elaboration to have already exposed `Drop` terminators.

## Risks
The algorithm is intra-procedural and explicitly does not detect recursion through other functions. Tail calls are treated as possibly recursive for traversal, but recursive tail-call lint highlighting remains a FIXME. Overly conservative treatment of loops can suppress linting, while incorrect trait argument matching could produce false positives in generic trait defaults.

## Test/build signals
Signals include UI lint tests for direct recursion, trait default methods with differing type parameters, associated functions, recursive `Drop` impls, early returns, loops, diverging inline asm, unwind edges, and tail-call scenarios. The lint output should include the function span and sorted recursive call-site spans.
