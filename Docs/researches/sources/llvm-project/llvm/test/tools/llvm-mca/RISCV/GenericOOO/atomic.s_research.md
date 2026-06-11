# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/GenericOOO/atomic.s

Source group: `group-007073-4e1bb451ef37`
Grouped report: `Docs/researches/groups/group-007073-4e1bb451ef37_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/GenericOOO/atomic.s`
- Purpose: generic-ooo llvm-mca coverage for the RISC-V `A` extension, including `lr/sc` pairs and AMOs over word, doubleword, byte, and halfword forms.
- Important configuration: `# RUN` uses `-mattr=+rva23u64,+zabha -mcpu=generic-ooo`; the source enumerates `.aq`, `.rl`, and `.aqrl` variants for `lr.*`, `sc.*`, `amoswap/amoadd/...`, while `Zacas` examples are present but commented out.
- Dependencies and integration: tied to the generic-ooo LSU model and to assembler support for `rva23u64` plus `zabha`; CHECKs assert that all 160 instructions are single-uop and consume only LSU resources.
- Risks and study notes: visible modeling treats `lr.*` as load-only latency `4`, `sc.*` as store-only latency `1`, and AMOs as load+store latency `5`, with acquire/release bits not changing throughput; commented-out CAS forms mark an explicit coverage gap.
