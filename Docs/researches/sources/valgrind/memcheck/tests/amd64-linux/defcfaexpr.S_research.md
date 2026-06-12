# Research: sources/valgrind/memcheck/tests/amd64-linux/defcfaexpr.S

## Purpose
Handwritten amd64 assembly test for stack unwinding through DWARF `DW_CFA_def_cfa_expression` when Memcheck reports an undefined conditional branch inside a function with adjusted `%rsp`.

## Important APIs/Data Structures
Defines functions `bbb`, `aaa`, and `main` plus custom `.eh_frame` CIE/FDE records. The critical data structure is the manually encoded CFA expression that computes CFA as `%rsp + 256` while `bbb` has subtracted 256 from the stack pointer.

## Control Flow
`main` allocates 8 bytes and passes an uninitialized loaded value through `aaa` to `bbb`. `bbb` adjusts `%rsp`, compares the undefined argument to itself, branches, restores `%rsp`, and returns. The undefined branch forces Memcheck to unwind using the custom CFI.

## Dependencies
Depends on amd64 ELF/DWARF CFI encoding, assembler support, `malloc`, and non-PIE linking from the Makefile.

## Integration Points
Built from assembly as `defcfaexpr` and paired with `filter_defcfaexpr` to normalize backtrace paths while preserving function names.

## Risks
The file intentionally contains imperfect CFI that may duplicate `aaa` like GDB does. Editing byte-level CFI is high risk; PIE or assembler changes can invalidate assumptions.

## Test/Build Signals
Passing signal is a Memcheck undefined-conditional report whose backtrace unwinds through `bbb`, `aaa`, and `main` in the expected normalized form.
