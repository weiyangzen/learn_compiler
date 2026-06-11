# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVISelLowering.h

Source group: `group-006582-13cb0b060a31`
Grouped report: `Docs/researches/groups/group-006582-13cb0b060a31_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVISelLowering.h`
- Purpose: declares SPIR-V target lowering customizations used by SelectionDAG/GlobalISel.
- Important symbols/configuration:
  - `SPIRVTargetLowering : public TargetLowering`.
  - Always reports FMA as preferable via `isFMAFasterThanFMulAndFAdd` to preserve type information.
  - Disables jump tables with `areJTsAllowed = false`.
  - Forces vector index width to `32`.
  - Overrides calling-convention register count/type queries, target memory intrinsic decoding, inline asm constraint handling, final lowering, and atomic expansion decisions.
  - SPIR-V-specific helpers: `enforcePtrTypeCompatibility`, `insertLogicalCopyOnResult`.
  - `getNumRegisters(...)` returns `1` unconditionally, reflecting virtual-ID style register modeling.
- Dependencies: `SPIRVGlobalRegistry.h`, LLVM `TargetLowering`, `SPIRVSubtarget`.
- Integration role: exposes the policy surface consumed by generic LLVM lowering while deferring most SPIR-V-specific correctness repair to the `.cpp` implementation.
- Risks:
  - Several overrides are intentionally non-standard workarounds; future LLVM generic lowering changes could invalidate assumptions.
  - Header comments show type-preservation hacks, so behavior is partly compensatory rather than principled lowering.
- Study notes: small file; use it as an index for what lowering hooks the target actually customizes.
