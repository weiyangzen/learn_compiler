# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-sse3.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-sse3.s`
Purpose: tests SSE3 additions such as `addsub*`, horizontal add/sub, `lddqu`, duplication moves, and the system-like `monitor`/`mwait` instructions. Important symbols are the heavier horizontal ops (`3` or `4` uOps), the side-effect-marked `monitor`/`mwait`, and the resource tables showing port-5-heavy behavior for shuffle-style instructions. Dependencies are SSE3 instruction definitions, `llvm-mca`, FileCheck, and Haswell scheduling data. Risks: `monitor`/`mwait` are modeled abstractly and may not correspond closely to runtime behavior; only one memory form per relevant opcode is sampled. Study notes: `addsub*` looks like ordinary FP add-class work, horizontal ops are notably more expensive, `lddqu` behaves like a load-specialized move, and `mwait` is a high-side-effect, many-uOp instruction.
