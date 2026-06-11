# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-x86_32.s

Source group: `group-007157-8bc8030e91c7`
Grouped report: `Docs/researches/groups/group-007157-8bc8030e91c7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-x86_32.s`
- Purpose: 32-bit-only Znver1 test for legacy/obsolete x86 instructions and forms that do not belong in the main `x86_64` resource suites.
- Important configuration: `llvm-mca -mtriple=i686-unknown-unknown -mcpu=znver1 -instruction-tables`; this is the only file here using `i686`, which is necessary for opcodes like `aaa`, `aad`, `aam`, `aas`, `daa`, `das`, `into`, and `bound`.
- Notable visible behavior: most legacy instructions are given synthetic `100` latency and no explicit resource pressure; `bound` and `into` are flagged `U`; `leave` is the only clearly decomposed non-legacy case here with 2 uOps, `MayLoad`, and distributed ALU/AGU pressure; `salc` is modeled as 1-cycle, side-effectful.
- Dependencies/integration role: acts as a containment test for deprecated/rare 32-bit instructions so scheduler support does not silently regress or disappear under the 64-bit default test matrix.
- Risks/study notes: because many rows use placeholder-like latency/resource modeling, this file is more about presence/classification stability than precise microarchitectural fidelity; the 32-bit triple is essential context when reading or updating it.
