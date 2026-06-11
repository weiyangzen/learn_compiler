# Research: sources/llvm-project/llvm/test/TableGen/64-bit-int.td

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/TableGen/64-bit-int.td`
Purpose: validate 64-bit `bits<64>` literal parsing across binary/hex/decimal forms and reject out-of-range values. Important configuration uses three `#ifdef OOR*` cases for failures and several edge values around `2^63`. Risk: sign extension and limit checking at the `bits<>` boundary.
