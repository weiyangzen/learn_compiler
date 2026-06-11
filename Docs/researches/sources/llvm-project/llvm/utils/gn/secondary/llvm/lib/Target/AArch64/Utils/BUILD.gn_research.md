# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AArch64/Utils/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AArch64/Utils/BUILD.gn`
Purpose: defines `LLVMAArch64Utils`. Key symbols: `AArch64GenSystemOperands` searchable-table generator and `AArch64BaseInfo.cpp`; public dep exports generated system-operand table. Dependencies: `Support` and only `MCTargetDesc:tablegen` to avoid cycles. Integration: shared utility/base-info layer under desc/parser/backend pieces. Risks/study: explicit cycle avoidance documents a real layering constraint; generated base info includes MCTargetDesc headers.
