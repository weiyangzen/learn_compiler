# Research: sources/llvm-project/llvm/lib/Target/VE/VEISelDAGToDAG.cpp

Source group: `group-006599-7c8a439820bd`
Grouped report: `Docs/researches/groups/group-006599-7c8a439820bd_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEISelDAGToDAG.cpp`
Purpose: VE DAG-to-DAG instruction selector, primarily addressing-mode matching plus a few late node rewrites.

Important symbols/configuration:
- `VEDAGToDAGISel` caches `VESubtarget` per function.
- Addressing selectors: `selectADDRrri`, `selectADDRrii`, `selectADDRzri`, `selectADDRzii`, `selectADDRri`, `selectADDRzi`.
- Match helpers: `matchADDRrr`, `matchADDRri`.
- `Select` handles:
  - already-selected machine nodes,
  - `VEISD::LEGALAVL` removal,
  - constant all-true mask broadcasts lowering to `VM0` / `VMP0`,
  - `VEISD::GLOBAL_BASE_REG`.
- `SelectInlineAsmMemoryOperand` enforces reg+imm style for asm memory operands.
- Includes generated matcher `VEGenDAGISel.inc`.

Dependencies/integration:
- Consumes custom nodes created by `VEISelLowering`, especially `LEGALAVL`, `GLOBAL_BASE_REG`, and vector mask broadcasts.

Risks/study notes:
- Address matching intentionally rejects target globals/external symbols/TLS addresses so direct-call patterns can take over.
- `OR` is treated as address addition only when `haveNoCommonBitsSet`; this relies on upstream combines preserving that property.
- Late `LEGALAVL` stripping means earlier phases must preserve wrapper semantics until selection.
