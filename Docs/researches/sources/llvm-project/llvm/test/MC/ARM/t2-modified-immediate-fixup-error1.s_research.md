# Research: sources/llvm-project/llvm/test/MC/ARM/t2-modified-immediate-fixup-error1.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/t2-modified-immediate-fixup-error1.s`
Negative Thumb2 modified-immediate test. It checks that an unencodable symbolic immediate in `add r1, r2, sym0` yields “out of range immediate fixup value,” and that `mov r0, .L2` produces an unsupported relocation error instead of taking the wrong path. This guards fixup selection and range validation around modified-immediate instructions.
