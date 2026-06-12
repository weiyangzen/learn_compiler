# Research: sources/valgrind/none/tests/s390x/stfle.c

## Purpose
Exercises the `stfle` store-facility-list-extended instruction and checks selected facility bits. It validates both normal facility-list sizing and constrained one-doubleword storage behavior.

## Important APIs/Data Structures
`get_num_facility_dw()` issues `stfle` with r0 set to zero and returns the updated count plus one. `stfle(dw, bit_to_test)` allocates a variable-length facility buffer, emits the instruction, prints CC and returned doubleword count, then tests the requested bit.

## Control Flow
`main()` obtains the host facility doubleword count, checks z/Architecture mode bits, STFLE facility bit 7, facility 77, repeats with `dw = 1`, and checks constrained transactional-execution bit 50.

## Dependencies
Depends on `<stdio.h>`, `<assert.h>`, variable-length arrays, and raw s390x opcode emission for `stfle`. No local helper headers are used.

## Integration Points
Integrates with s390x facility discovery tests and exposes Valgrind's reported facility set to regression expectations.

## Risks
Facility availability is host/model dependent, so expected output must account for supported machine generations. The VLA size is derived from an instruction result, and bit numbering must remain exact.

## Test/Build Signals
Build requires s390x assembler support for `.insn s,0xb2b00000`. Runtime output reports CC, doubleword count, and facility status lines used by the test harness.
