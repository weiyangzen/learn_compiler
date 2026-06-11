# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430CallingConv.td

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430CallingConv.td`
Declarative ABI fragment for simple return/argument rules: `i8`/`i16` returns in `R12..R15`, byval passed by value with 2-byte alignment, `i8` args promoted to `i16`, and scalar `i16` args stacked in 2-byte slots. Wider and special-case ABI behavior is not here; it is completed by custom C++ in lowering.
