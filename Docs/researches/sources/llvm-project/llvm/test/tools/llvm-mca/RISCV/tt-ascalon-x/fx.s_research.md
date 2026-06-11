# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/fx.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/fx.s`
- Purpose: Ascalon integer/fixed-point scheduler test mixing arithmetic, division, multiplication, and scalar FP/int conversions.
- Important symbols/config: sequence includes `mul`, `sub`, two `div`, several dependent `add/sub`, plus `fcvt.s.w` and `fcvt.w.s`. Resource use is spread across `AscalonFXA/B/C/D` families.
- Dependencies/integration: validates that integer ALU, multiply/divide, and conversion operations land on different Ascalon FX subresources.
- Risks/study notes: integer `div` is the dominant cost (`7` latency / `7.00` throughput). Conversions are modeled as 1-cycle ops but use different resources than plain ALU ops, so this file is useful when auditing int/FP boundary scheduling.
