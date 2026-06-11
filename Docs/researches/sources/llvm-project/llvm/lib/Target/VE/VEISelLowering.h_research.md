# Research: sources/llvm-project/llvm/lib/Target/VE/VEISelLowering.h

Source group: `group-006599-7c8a439820bd`
Grouped report: `Docs/researches/groups/group-006599-7c8a439820bd_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEISelLowering.h`
Purpose: declaration of VE target-lowering APIs plus small inline helpers for condition-code and immediate encoding decisions.

Important symbols/configuration:
- Inline mappings: `intCondCode2Icc`, `fpCondCode2Fcc`, `getImmVal`, `getFpImmVal`.
- Declares all lowering hooks overridden from `TargetLowering`: calling convention, atomics, custom operations, custom inserter, vector/VVP lowering, DAG combines, asm constraints, and optimization hooks.
- Declares helper entrypoints mirrored in `.cpp`: address creation, TLS lowering, packed vector element operations, jump table customization, symbol/MBB preparation.

Dependencies/integration:
- Public interface between VE backend lowering logic and LLVM core codegen.

Risks/study notes:
- The header shows the breadth of custom behavior: VE is not relying on default lowering for many core areas.
- `getFpImmVal` documents the VE-specific convention that `f32` immediates occupy high 32 bits of a 64-bit immediate form, a recurring backend invariant.
