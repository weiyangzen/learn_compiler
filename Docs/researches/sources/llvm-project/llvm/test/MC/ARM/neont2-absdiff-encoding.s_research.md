# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-absdiff-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-absdiff-encoding.s`
Thumb-2 NEON test for absolute-difference families: `vabd`, widening `vabdl`, accumulate `vaba`, and widening accumulate `vabal`. It covers signed/unsigned/f32 type selection, `d` vs `q` forms, and widening input/output register shape changes. Integration role is to lock down several related opcode families sharing similar field layouts; risk is confusion between plain, long, and accumulate encodings.
