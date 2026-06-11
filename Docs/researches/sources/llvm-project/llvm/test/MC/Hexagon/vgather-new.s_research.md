# Research: sources/llvm-project/llvm/test/MC/Hexagon/vgather-new.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/vgather-new.s`
Bug regression for `vgather` classification causing bad `vtmp.new` encoding in a following store. Important evidence is the exact `-show-encoding` byte sequence for a packet with `if (q0) vtmp.h = vgather(...)` then `vmem(r1+#0) = vtmp.new`; it integrates at the instruction-classification/new-value boundary. Risk is implementation-specific but high-value because the comment states the historical root cause.
