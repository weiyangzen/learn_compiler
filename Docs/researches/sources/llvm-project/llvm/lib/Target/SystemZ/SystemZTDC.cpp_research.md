# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTDC.cpp

Source group: `group-006597-f04aa3546c71`
Grouped report: `Docs/researches/groups/group-006597-f04aa3546c71_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTDC.cpp`
Purpose: IR-level optimization pass that replaces certain floating-point classification/comparison patterns with the SystemZ Test Data Class intrinsic (`llvm.s390.tdc`) when profitable.

Important symbols/configuration: `SystemZTDCPass` tracks candidate instructions in `ConvertedInsts` as `(value, mask, worthy)` tuples, queues boolean combiners in `LogicOpsWorklist`, and remembers removable intermediates in `PossibleJunk`. `convertFCmp` recognizes comparisons against `0`, `+/-inf`, and `+/-minnorm`, optionally folding `fabs`. `convertICmp` handles sign-bit checks via `bitcast` and canonicalization of existing `llvm.s390.tdc` calls compared against zero. `convertLogicOp` combines two mapped TDC predicates on the same value using `and/or/xor` mask algebra. `runOnFunction` bails out for soft-float subtargets, builds mappings, folds logic, then replaces worthy instructions with intrinsic calls plus `icmp ne` against zero.

Dependencies/integration: Requires `TargetPassConfig` to inspect the current `SystemZSubtarget`, uses IRBuilder and `IntrinsicsS390`, and operates at LLVM IR before instruction selection.

Risks: Profitability is heuristic and encoded via the `worthy` flag; some matches are intentionally deferred unless they fold into something better. The mask logic is dense and domain-specific, especially around min-normal constants and NaN/unordered cases. Because replacements happen in reverse discovery order, correctness depends on the mapping graph remaining acyclic enough for dead earlier nodes to fall out cleanly.

Study notes: This is a good example of a target-specific IR combiner. The pass does not merely recognize an intrinsic; it builds a mask algebra over floating-point classes, then opportunistically collapses boolean logic into one TDC query.
