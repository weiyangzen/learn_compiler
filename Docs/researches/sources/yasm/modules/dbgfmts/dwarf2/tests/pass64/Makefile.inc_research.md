# Research: sources/yasm/modules/dbgfmts/dwarf2/tests/pass64/Makefile.inc

## Purpose
This make fragment registers 64-bit DWARF2 pass-through tests.

## Important APIs/data structures
It appends `modules/dbgfmts/dwarf2/tests/pass64/dwarf2_pass64_test.sh` to `TESTS`. It distributes the script, `dwarf64_2loc.asm`, `dwarf64_2loc.hex`, `dwarf64_leb128.asm`, and `dwarf64_leb128.hex`.

## Control flow
When included, this file contributes the pass64 shell wrapper and fixture files to the test suite and release distribution.

## Dependencies
It depends on the shared test harness, 64-bit ELF output support, GAS parser mode, and matching expected hex fixtures. `dwarf64_leb128.asm` is referenced but not part of this listed research subset.

## Integration points
The pass64 group exercises DWARF2 behavior in 64-bit ELF/GAS mode, including `.loc` handling and explicit debug-section interactions.

## Risks
The make fragment can drift from actual fixture files. Referenced but missing files would break distribution or tests; stale hex fixtures can obscure whether failures are in debug metadata or unrelated object encoding.

## Test/build signals
`make check` should discover `dwarf2_pass64_test.sh`; passing status means pass64 object outputs match their `.hex` fixtures.
