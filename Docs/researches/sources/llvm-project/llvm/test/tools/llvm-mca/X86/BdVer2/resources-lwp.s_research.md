# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-lwp.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-lwp.s`
- Purpose: verifies Llano/Bulldozer-era LWP instructions (`llwpcb`, `lwpins`, `lwpval`, `slwpcb`) in the BdVer2 model.
- Important symbols/configuration: every listed instruction is expected to be 1 uOp, latency 100, throughput 0.50, `MayLoad`, `MayStore`, and `HasSideEffects (U)`, regardless of register width or memory/register operand choice.
- Dependencies/integration role: covers obscure architectural instructions that still need consistent modeling and decoding support.
- Risks: these instructions are atypical and likely low-traffic; a scheduler cleanup could easily remove or normalize them incorrectly. The uniform “load+store+side effect” classification is particularly fragile.
- Study notes: despite the extreme latency, resource pressure is trivial and symmetric on `PdEX0`/`PdEX1`; the model appears to treat them as serialization-like side-effect ops rather than detailed memory pipelines.
