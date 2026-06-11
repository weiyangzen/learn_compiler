# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcSubtarget.cpp

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcSubtarget.cpp`
Purpose: implements SPARC subtarget feature parsing, default CPU selection, frame-size adjustment, libcall lowering setup, and scheduler enablement.

Important symbols/configuration: `initializeSubtargetDependencies` defaults CPU to `v9` for `sparcv9` triples else `v8`, parses features, force-enables `Feature64Bit` if triple is SPARC64, and disables `UsePopc` unless `IsV9`. `initLibcallLoweringInfo` maps unsupported `f128` operations to SPARC runtime libcalls, with separate 64-bit hard-float vs 32-bit hard-float symbol sets. `getAdjustedFrameSize` encodes ABI frame rules: 64-bit adds 128-byte register window spill area and 16-byte alignment; 32-bit adds 92 bytes minimum ABI frame and 8-byte alignment.

Dependencies/integration: depends on generated subtarget info, `SparcSelectionDAGInfo`, `TargetRegistry`, `MathExtras`, and the runtime library enum space. The feature getters defined here are used heavily in TableGen predicates.

Risks: forced 64-bit enablement from triple can override feature-string expectations; `UsePopc` is manually sanitized after feature parsing. ABI frame calculations are target-critical and easy to break if callers double-account outgoing arg space.

Study notes: this file is the semantic source for most predicate names seen in TableGen. The frame-size comment is especially useful for understanding later frame lowering/register window behavior.
