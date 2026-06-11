# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fmlall-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fmlall-diagnostics.s`
Negative coverage for the widened FP8 FMA quartet `fmlallbb/bt/tb/tt`, enforcing lane range `0..15`, valid indexed-register use, `.s <- .b,.b` typing, and predicated-`movprfx` rejection. The file is mostly semantic validation with stable diagnostic text. Integration role is to keep the four quadrant variants distinct and correctly typed; study note: all four share the same accumulator width and lane rules.
