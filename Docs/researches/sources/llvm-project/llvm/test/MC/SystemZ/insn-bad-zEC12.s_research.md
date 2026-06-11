# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zEC12.s

Source group: `group-006945-e28199b0f853`
Grouped report: `Docs/researches/groups/group-006945-e28199b0f853_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zEC12.s`
- **Purpose:** Negative MC test for `-mcpu=zEC12` and `-mcpu=arch10`, primarily checking that later facilities and vector instruction sets are rejected, while also validating operand rules for instructions introduced around this generation.
- **Important configuration:** Dual `RUN` lines assert CPU alias consistency. FileCheck matches exact stderr text and the rejected assembly form.
- **Key coverage:** Early blocks validate `bpp`/`bprp` operand and offset bounds, packed/zoned DFP conversions (`cdzt`, `cxzt`, `czdt`, `czxt`) including length-in-address syntax, conditional-load/test instructions (`clgt`, `clt`, `crdte`), transactional/execution/security instructions (`niai`, `ntstg`, `ppa`, `ppno`, `tabort`, `tbegin`, `tbeginc`), and then a very large vector block where essentially every mnemonic is expected to fail with `instruction requires: vector`.
- **Dependencies:** SystemZ parser support for z/OS-like address-length syntax even on Linux triple, DFP conversion operand validation, vector facility feature flags, and FileCheck.
- **Integration role:** This file is both a feature-boundary marker for “pre-vector” zEC12 and a parser testbed for special operand syntaxes that should still produce precise diagnostics even when the instruction is otherwise unavailable on older hardware.
- **Risks:** The vector coverage is exhaustive but repetitive; it is strong for regression detection but expensive to maintain when diagnostic wording changes. Several address-form checks depend on parser error precedence (`missing length`, `invalid operand`, `unknown token`, `invalid use of indexed addressing`).
- **Study notes:** The file naturally splits into two halves: first, nuanced operand parsing for DFP/conditional/transactional instructions; second, a bulk “vector facility absent” denylist. It is a good map of which mnemonics first become legal only after zEC12.
