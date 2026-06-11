# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/dependency-breaking-pcmpeq.s

Source group: `group-007089-7b73f6ff8bcc`
Grouped report: `Docs/researches/groups/group-007089-7b73f6ff8bcc_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/dependency-breaking-pcmpeq.s`
- Purpose: verifies that self-comparing AVX packed-equality instructions are modeled as dependency breaking, allowing full overlap across a short chain of vector compares.
- Important configuration: `-timeline -timeline-max-iterations=3 -iterations=1500`; comments state the intended “no RAW dependency” behavior and cite an observed IPC target.
- Important symbols/data: `vpcmpeqb`, `vpcmpeqw`, `vpcmpeqd`, `vpcmpeqq` write different XMM destinations in sequence, but each source is the same register on both operands. Checks expect `1` uOp, latency `2`, throughput `0.50` each, block throughput `2.0`, and pressure on paired FP/vector resources (`PdFPMAL` and `PdFPU2/3` slots in the visible resource table).
- Dependencies/integration: exercises zero/dependency-breaking recognition for AVX compare idioms plus BdVer2 vector resource modeling and short timeline sequencing.
- Risks: if self-compare special-casing is lost, the apparent chain `%xmm0 -> %xmm1 -> %xmm2 -> %xmm3 -> %xmm0` would serialize and the IPC target would fall sharply. Resource rebalance changes could also perturb the exact per-instruction port split.
- Study notes: unlike the earlier zero-idiom test, this one is about AVX three-operand packed compares. The critical assertion is not zero latency, but that the instructions can keep a 2 IPC cadence without artificial data dependence.
