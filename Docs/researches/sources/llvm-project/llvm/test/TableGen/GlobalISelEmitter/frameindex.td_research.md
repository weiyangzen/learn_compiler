# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/frameindex.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/frameindex.td`
Purpose: tests `frameindex` import through an SDNode xform both standalone and folded under `ptradd` with a constant offset. Important symbols are `to_tframeindex`, `renderFrameIndex`, and `ADDI`; risks are pointer-typed matching errors, missing folded `G_FRAME_INDEX`/`G_CONSTANT` recognition, or bypassing the custom renderer.
