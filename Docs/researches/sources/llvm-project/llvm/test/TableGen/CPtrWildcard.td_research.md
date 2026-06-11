# Research: sources/llvm-project/llvm/test/TableGen/CPtrWildcard.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/CPtrWildcard.td`
Purpose: SelectionDAG isel test for `cPTR` wildcard/value-type overloading on capability pointers. Key symbols are `my_cap_ty` with `VT = cPTR`, intrinsic `int_cap_get_length`, capability register classes `C64s`/`C128s`, and two `Pat` rules lowering to `C64_TO_I64` / `C128_TO_I64`. Role: ensures matcher emission can distinguish `c64` vs `c128` on an overloaded intrinsic. Risk/study note: this is ABI-relevant for targets with capability pointer types.
