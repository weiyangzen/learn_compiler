# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaCallingConv.td

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaCallingConv.td`
- Purpose: TableGen ABI description for returns and callee-saved sets in normal and windowed Xtensa ABIs.
- Important definitions: `RetCC_Xtensa`, `CSR_Xtensa`, `RetCCW8_Xtensa`, `CSRW8_Xtensa`. Normal returns use `A2-A5`; windowed returns use `A10-A13`; `i64` uses register pairs with shadow registers.
- Dependencies: consumed by generated calling-convention code (`XtensaGenCallingConv.inc`) and register save lists/masks used from register info.
- Integration role: shapes `AnalyzeReturn`/`AnalyzeCallResult` behavior and preserved-register masks across the backend.
- Risks: comments say “first two return values” but lists four registers; `RetCCW8_Xtensa` lacks visible `f32` handling unlike base ABI, so float return behavior depends on other lowering choices.
