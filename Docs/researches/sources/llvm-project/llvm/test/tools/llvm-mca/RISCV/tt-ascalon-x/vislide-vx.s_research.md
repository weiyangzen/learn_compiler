# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/vislide-vx.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/vislide-vx.s`
- Purpose: checks Ascalon vector slide-up/slide-down scheduling for `e32` with LMUL `m2/m4/m8`, including masked `vslideup`.
- Important symbols/config: each case is `vsetvli` plus `vslidedown.vx` or `vslideup.vx`; checks validate latency 4, LMUL-scaled throughput, and vector release windows like `AscalonV[1,3]`, `[1,5]`, `[1,9]`.
- Dependencies/integration: uses both vector resources (`AscalonVA/VB`) and the generic integer/vector execution pool `AscalonFX`, showing these slide ops are not purely vector-lane-local in the model.
- Risks/study notes: masked and unmasked `vslideup.vx` are modeled identically here, so the file will not catch any future mask-cost differentiation. The main thing under test is LMUL-sensitive occupancy growth and correct opcode naming in `llvm-mca` output.
