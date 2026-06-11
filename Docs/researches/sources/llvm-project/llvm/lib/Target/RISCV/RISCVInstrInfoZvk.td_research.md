# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvk.td

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvk.td`
- Purpose: main TableGen file for vector crypto (`Zvk`) instructions, their pseudos, scheduling, and pattern matching from DAG nodes and RISC-V intrinsics.
- Important symbols: custom operand `tuimm5`; instruction classes `VCLMUL_MV_V_X`, `RVInstIVI_VROR`, `ZvkALUV*`, `VAES_MV_V_S`; real op groups for `Zvbb`, `Zvbc`, `Zvkb`, `Zvkg`, `Zvkn*`, `Zvks*`; extensive pseudo families such as `VPseudoVAESMV`, `VPseudoVSHA2MS`, `VPseudoVCLMUL_VV_VX`, `VPseudoVROT_VV_VX_VI`.
- Dependencies/config: uses many extension predicates (`HasStdExtZvbb`, `HasStdExtZvbcOrZvbc32e`, `HasStdExtZvkb`, `HasStdExtZvkg`, `HasStdExtZvkned`, etc.), shared RVV pseudo scaffolding, and custom immediate transforms `InvRot{8,16,32,64}Imm`.
- Integration role: this is the full lowering surface for vector crypto, connecting ISA encodings, no-mask crypto pseudos, SelectionDAG patterns (`clmul`, rotates, bit ops), VL-aware patterns, and policy-aware intrinsic patterns.
- Risks/study notes: there are three parallel lowering layers here: direct SDNode patterns, VL patterns, and intrinsic/codegen patterns; rotate-left immediate lowering is intentionally implemented via `vror.vi` with inverted immediates, and several no-mask crypto pseudos tie `vd` as both input and output, so tail-policy/passthru semantics matter.
