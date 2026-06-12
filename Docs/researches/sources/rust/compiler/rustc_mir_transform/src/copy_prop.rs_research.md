# Research: sources/rust/compiler/rustc_mir_transform/src/copy_prop.rs

## Purpose
This optimization unifies SSA-like locals that merely copy or move values from each other. It reduces redundant locals and tautological assignments while preserving storage/lifetime marker correctness.

## Important APIs/data structures
`CopyProp` implements `crate::MirPass` and is enabled at MIR opt level 1 or higher. It uses `SsaLocals` to obtain copy classes and borrowed locals, `DenseBitSet` to track unified locals and storage removals, `MaybeUninitializedLocals` dataflow for lifetime-marker safety, and `Replacer`/`StorageChecker` MIR visitors.

## Control flow
The pass builds SSA information and exits if no local maps to a different class head. If lifetime markers are emitted, it determines which head locals need storage statements removed: borrowed locals force removal, and dataflow marks heads that may be uninitialized at a use of a substituted local. If lifetime markers are not emitted, it removes storage statements for all unified locals. `Replacer` then substitutes local uses with class heads, converts some moves of unified copy locals into copies, removes selected storage statements, and nops out assignments like `_x = move _x`. Finally it removes unused definitions.

## Dependencies
It depends on local SSA utilities, rustc MIR dataflow analyses, MIR visitor mutation APIs, traversal over reachable blocks, and simplify cleanup.

## Integration points
The pass runs as an optional MIR optimization and feeds later simplification by reducing local churn. It is sensitive to `emit_lifetime_markers`, because storage marker preservation helps downstream optimization but must not make the substituted head appear live or initialized incorrectly.

## Risks
Substituting a moved local with its head can accidentally turn a move into an invalid move from a copy class unless the operand conversion to `Copy` is applied correctly. Storage markers are subtle: retaining a head's storage when it may be uninitialized at a substituted use can create invalid lifetimes. Borrowed locals force conservative removal because uses through borrows are harder to locate.

## Test/build signals
Tests should include SSA copy chains, moves from projections, borrowed locals, locals with explicit storage live/dead, maybe-uninitialized heads, and lifetime-marker on/off configurations. MIR validation and optimized MIR diffs should show fewer locals without invalid storage or move semantics.
