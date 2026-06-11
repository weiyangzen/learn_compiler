# Research: sources/llvm-project/llvm/test/MC/X86/directive-arch.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/directive-arch.s`
Purpose: document current behavior that `.arch` directives are parsed but ignored. Important symbols/config: `.arch i286`, `.arch generic32`, feature toggles like `.avx512vl`, `.noavx512bw`, and `.sse4.2`, with `FileCheck /dev/null --implicit-check-not=.arch`. Integration role: tests the parser/printer layer, not encoding; risk/study note: comments make the limitation explicit, so future behavior changes would need test updates.
