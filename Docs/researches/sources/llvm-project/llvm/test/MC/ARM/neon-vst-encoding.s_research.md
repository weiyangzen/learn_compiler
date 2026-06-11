# Research: sources/llvm-project/llvm/test/MC/ARM/neon-vst-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-vst-encoding.s`
ARM-mode NEON encoder test for `vst1`/`vst2`/`vst3`/`vst4`, run with `llvm-mc -mcpu=cortex-a8 -triple armv7-apple-darwin -show-encoding | FileCheck`. It stresses element widths, structure sizes, alignment qualifiers, writeback/register post-increment forms, lane stores, alias suffixes (`p8`, `u8`, `f32`), and a legacy accepted syntax `[r0, :64]`. Integration-wise this is a broad assembler/parser/encoder regression net for advanced NEON store syntax; main study risk is the dense combinatorics, where small parser or bitfield changes can silently break only one addressing/alignment variant.
