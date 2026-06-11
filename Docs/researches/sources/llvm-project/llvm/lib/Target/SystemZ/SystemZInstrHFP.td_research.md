# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrHFP.td

Source group: `group-006592-524ced5e103a`
Grouped report: `Docs/researches/groups/group-006592-524ced5e103a_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrHFP.td`
- Purpose: declares SystemZ hexadecimal floating-point instructions for assembler/disassembler support only. The file states these are not used for code generation because HFP does not map to source-language types.
- Important symbols/configuration:
  - Uses the generic builders from `SystemZInstrFormats.td` to define concrete HFP opcodes by category: move/test, conversions, unary arithmetic, binary arithmetic, and comparisons.
  - `let Defs = [CC]` marks instructions that update the condition code, including load/test, some conversions, sign/absolute-value operations, arithmetic groups, and compares.
  - `let isCommutable = 1` is applied to commutative arithmetic groups like `AER/ADR/AXR`, `AUR/AWR`, and `MEER/MDR/MXR`.
  - `let isAsmParserOnly = 1` introduces alternate assembler spellings sharing encodings, e.g. `LRER`/`LEDR`, `LRDR`/`LDXR`, `MER`/`MDER`, `ME`/`MDE`.
  - Concrete defs are thin wrappers over shared helpers:
    - Unary/register or memory forms: `UnaryRR`, `UnaryRRE`, `UnaryRXE`
    - Binary forms: `BinaryRR`, `BinaryRRE`, `BinaryRX`, `BinaryRXE`
    - Ternary fused ops: `TernaryRRD`, `TernaryRXF`
    - Comparisons: `CompareRR`, `CompareRRE`, `CompareRX`
- Dependencies:
  - Depends directly on the instruction-construction classes and operand/register definitions from the formats file: `FP32`, `FP64`, `FP128`, `GR32`, `GR64`, `z_load`, `null_frag`, and `CC`.
  - Semantics are mostly `null_frag`, reinforcing that these defs are encoding/assembly surface rather than IR-selection rules.
- Integration role: this file is a consumer of the SystemZ instruction-format framework. It populates the HFP opcode set so the backend can parse and print these instructions consistently without enabling normal LLVM codegen for them.
- Risks:
  - Because most defs carry no SelectionDAG semantics, accidental reuse in codegen would be unsafe.
  - Assembler-only aliases need to stay aligned with the canonical opcode owners to avoid mnemonic ambiguity.
  - The comment on `MAY`/`MAYR` highlights a deliberate register-class compromise for assembler compliance; if codegen is ever added, these defs would need splitting to restore correct FP128 modeling.
- Study notes:
  - This file is a good compact example of how the large helper library in `SystemZInstrFormats.td` is meant to be used.
  - Compare register and memory variants side by side (`ADR` vs `AD`, `SQDR` vs `SQD`, `CER` vs `CE`) to see how the common builders encode operand-shape differences.
  - The HFP inventory is organized by operation family rather than encoding family, so use the helper class name to jump back into the format file when tracing exact bit layouts.
