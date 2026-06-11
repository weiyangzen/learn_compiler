# Research: sources/llvm-project/llvm/lib/Target/X86/X86Combine.td

Source group: `group-006614-2c7f0fdf8ad5`
Grouped report: `Docs/researches/groups/group-006614-2c7f0fdf8ad5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86Combine.td`
- GlobalISel combiner specification for X86, defining the target’s pre- and post-legalizer combiner implementations and the combine groups they run.
- `all_x86combines` deliberately includes only a subset of generic combines, `X86PreLegalizerCombiner` uses that broad group, and `X86PostLegalizerCombiner` narrows to `redundant_or`, FP constant folding, identity combines, and copy propagation.
- Study notes and risks: the comment makes the limitation explicit: X86 GISel vector support/open issues still block broader combine coverage, so this file defines a conservative target combiner surface.
