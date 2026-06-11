# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/gpr-bypass-c.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/gpr-bypass-c.s`
- Purpose: validates compressed-instruction GPR bypass behavior on `sifive-u74` with `+c`.
- Important configuration: `RUN:` adds `-mattr=+c -timeline -timeline-max-cycles=1000`; source uses only compressed mnemonics, while `CHECK:` expects canonical decompressed forms like `lui`, `add`, `addi`, `beqz`, `jr`. All visible latencies are 3 cycles, with alternating pressure on `PipeA` and `PipeB`.
- Dependencies: compressed-instruction decoding, SiFive7 scheduling model, FileCheck.
- Integration role: ensures compressed encodings inherit the expected scheduling/bypass data once lowered to internal opcodes.
- Risks: the test checks steady latency/resource assignment but does not expose explicit hazard penalties; all average wait times are zero.
- Study notes: this is valuable for understanding llvm-mca’s presentation layer, where compressed assembly often prints back as canonical scalar instructions in the report.
