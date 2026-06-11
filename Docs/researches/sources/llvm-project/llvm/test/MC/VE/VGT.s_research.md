# Research: sources/llvm-project/llvm/test/MC/VE/VGT.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VGT.s`
Complex gather-test family: `vgt`, `vgtu`, `vgtl.sx/zx`, with `.nc` variants, scalar or immediate controls, and optional mask. Dependencies are mixed vector/scalar operand parsing plus nc-mode bits. Role is pinning one of the more irregular vector memory-ish instruction grammars. Study note: files like this are particularly valuable because manual encoder bugs often show up in mixed `%v/%s/immediate` layouts.
