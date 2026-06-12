# Research: sources/rust/compiler/rustc_mir_transform/src/lint.rs

## Purpose
`lint.rs` provides an internal MIR structural lint that reports delayed bugs for broken or suspicious MIR. It is used to catch MIR builder or optimization mistakes, not to emit user-facing lints.

## Important APIs/Data Structures
- `lint_body(tcx, body, when)` runs the lint over reachable blocks with a label describing the phase.
- `Lint` stores storage-live/dead dataflow cursors, always-live locals, the body, and a scratch place set.
- `MaybeStorageLive` and `MaybeStorageDead` detect invalid local storage state at program points.
- `places_conflict_for_assignment` checks MIR's non-overlap requirement for assignment source and destination places.

## Control Flow
`lint_body` computes always-live locals and both storage dataflow analyses, then visits reachable basic blocks. On local uses, it seeks the dead-storage cursor after the primary effect and reports use of locals without storage. On assignments, selected rvalue forms are scanned for source places that overlap the destination. `StorageLive` checks whether storage may already be live.

Terminator checks verify that function-like returns do not leave non-always-live locals with storage. Calls are checked for duplicate `Move` argument places overlapping the destination, because callee references could observe overlapping memory.

## Dependencies
- MIR visitor APIs and place traversal helpers from `rustc_middle::mir::visit`.
- Dataflow analyses from `rustc_mir_dataflow::impls`.
- `ResultsCursor` for point-sensitive storage queries.
- `span_delayed_bug` from the diagnostic context for compiler-internal bug reporting.

## Integration Points
- Declared directly as `mod lint` in `lib.rs`.
- Intended to be called by pass-manager validation/lint paths with a phase string.
- Assumes all reachable MIR can execute, so it is a validator-style check rather than a semantic reachability proof.
- Works alongside the separate `validate` module by checking storage and overlap properties.

## Risks
- It intentionally has false positives because it assumes all code can execute.
- The call overlap check currently only detects duplicate places and is not a full alias analysis.
- Assignment overlap rules are rvalue-specific; adding new MIR rvalues requires deciding whether aliasing is forbidden.
- Incorrect dataflow cursor positions would produce misleading delayed bugs.

## Test/Build Signals
- Broken MIR should produce delayed bugs naming the instance, phase, location, and reason.
- MIR validation test cases should cover use without storage, duplicate `StorageLive`, return with live storage, assignment overlap, and call destination/argument overlap.
- Reachability traversal should avoid reporting issues solely in unreachable blocks.
