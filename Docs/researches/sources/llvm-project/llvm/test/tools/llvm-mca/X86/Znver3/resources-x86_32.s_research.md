# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-x86_32.s

Source group: `group-007169-200710b10ea8`
Grouped report: `Docs/researches/groups/group-007169-200710b10ea8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-x86_32.s`

- Purpose: verifies `llvm-mca` behavior for legacy 32-bit-only or obsolete X86 instructions under the Znver3 model.
- Configuration: unlike the other files, this uses `-mtriple=i686-unknown-unknown` to force 32-bit parsing/modeling while still targeting `-mcpu=znver3`.
- Important coverage: deprecated/legacy instructions `aaa`, `aad`, `aam`, `aas`, `daa`, `das`, `salc`; exception/side-effect-sensitive ops `bound` and `into`; and the still-supported `leave`.
- Dependencies/integration: depends on MCA’s handling of unsupported/poorly modeled instructions. Several entries are flagged with `HasSideEffects (U)`, and most of the obsolete instructions are assigned synthetic worst-case values rather than realistic scheduling.
- Integration role: sentinel regression for fallback modeling. It ensures the tool keeps producing stable output for obscure instructions instead of crashing or silently changing classification.
- Risks: the repeated `100` uOps / `100` latency / `25.00` throughput values clearly behave like placeholders, not measured Znver3 scheduling data. These checks are brittle if LLVM changes its generic fallback policy or side-effect tagging for legacy instructions.
- Study notes: `leave` is the only instruction here with a normal-looking cost (`1` uOp, `1` latency, `0.25` throughput, `MayLoad`), while `salc` is cheap but marked `U`. The resource tables confirm the placeholder instructions are dumped entirely onto generic ALU resources, reinforcing that this file is about stable fallback behavior rather than accurate microarchitectural modeling.
