# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXqci.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXqci.td`
- Purpose: large TableGen description for Qualcomm vendor RISC-V extensions (`Xqci*` families), covering operand parsing/encoding, custom 16/32/48-bit instruction formats, assembler aliases, pseudos, ISel patterns, and compression rules.
- Important symbols/configuration: custom SDNodes (`qc_setwmi`, `qc_insb`, `qc_muliadd`, `qc_e_li`); many custom immediates (`uimm5nonzero`, `uimm5ge6_plus1`, `bare_simm32`, `simm20_li`, etc.); 48-bit directive/instruction format classes (`DirectiveInsnQC_*`, `QCIRVInstEI/ES/EAI/EJ`); heavy gating by predicates like `HasVendorXqciac`, `HasVendorXqcibi`, `HasVendorXqcilo`, always mostly with `IsRV32`.
- Dependencies: relies on core RISCV backend infrastructure such as `RVInst*` classes, operand decoders/encoders, scheduling classes, `CompressPat`, select/branch pseudos, and existing standard instructions (`ADDI`, `JAL`, `C_*`, `BSETI`, etc.).
- Integration role: this file is both MC-layer and codegen-layer glue. It defines encodings/asm syntax, then maps LLVM DAG nodes and generic ops (`add`, `load`, `riscv_selectcc`, `prefab` branch/select pseudos) onto Qualcomm instructions, and finally maps some Qualcomm ops back down to compressed/base instructions when profitable.
- Risks: very high complexity and overlap. Multiple predicate-controlled priorities (`NoShortForwardBranch*`, `NoVendorXqcicm`, `HasStdExtZbb/Zbs/Zba`) mean subtle selection/compression precedence bugs are possible. The special `qc.e.li` bare-symbol hack is fragile by design and worth regression tests.
- Study notes: read in layers: operand defs -> format classes -> per-extension instruction groups -> pseudos -> pattern classes -> compression/hacks. The bottom “HACKS” block is especially important for asm round-tripping behavior.
