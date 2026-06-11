# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSubtarget.cpp

Source group: `group-006597-f04aa3546c71`
Grouped report: `Docs/researches/groups/group-006597-f04aa3546c71_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSubtarget.cpp`
Purpose: Implements SystemZ subtarget initialization, feature sanitization, calling-convention register selection, subregister-liveness toggle, and symbol-addressing decisions.

Important symbols/configuration: `UseSubRegLiveness` is a hidden command-line flag (`systemz-subreg-liveness`). `initializeSubtargetDependencies` sets default CPU/TuneCPU, parses features, then force-disables vector extensions when `HasSoftFloat` or `!HasVector`. `initializeSpecialRegisters` chooses `SystemZXPLINK64Registers` vs `SystemZELFRegisters`. `isAddressedViaADA` decides when globals must use the z/OS ADA mechanism, based on declaration/linkage/section-kind/alignment. `isPC32DBLSymbol` decides when `LARL`/PC32DBL-style addressing is legal, with different z/OS and code-model rules.

Dependencies/integration: Depends on generated subtarget info, object-file/section classification, `SystemZTargetLowering`, and target triple properties. The constructor wires together subtarget info, special registers, instruction info, lowering, and frame lowering.

Risks: Feature normalization is intentionally opinionated: disabling `HasVector` cascades through many related booleans, so any new vector feature must be added here or it may remain inconsistently enabled. Addressing decisions mix ABI, object format, alignment, linkage, and code model; small changes can affect relocation selection globally.

Study notes: The most interesting logic is not CPU parsing itself but the ABI/addressing policy. `isAddressedViaADA` and `isPC32DBLSymbol` explain how this backend decides between relative addressing and z/OS-specific indirection.
