# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-x86_32.s

Source group: `group-007154-a144bd00c9c5`
Grouped report: `Docs/researches/groups/group-007154-a144bd00c9c5_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-x86_32.s`

- Purpose: 32-bit-only legacy/obsolescent instruction coverage for llvm-mca under `-mtriple=i686-unknown-unknown`. It targets instructions like `aaa`, `aad`, `aam`, `aas`, `bound`, `daa`, `das`, `into`, `leave`, and `salc`.
- Important visible configuration: most instructions are modeled with sentinel-like `Latency=100` and `RThroughput=0.25`; `bound` and `into` are marked `HasSideEffects (U)`, while `leave` is the only clearly normal load-bearing instruction here (`3` uOps, `MayLoad`).
- Dependencies/integration role: this is less about realistic performance tuning and more about pinning current llvm-mca behavior for obscure instructions that still exist in the decoder/assembler surface. It keeps old ISA corners from silently changing classification.
- Risks/study notes: the `100`-cycle values look like “very slow / special-case” placeholders rather than realistic pipeline measurements, so downstream readers should not treat them as performance guidance. The side-effect bit is the important semantic coverage here.
