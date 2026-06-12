# Research: sources/valgrind/none/tests/s390x/xc.c

## Purpose
Tests s390x storage-to-storage logical operations `oc`, `nc`, and `xc`, including short and long lengths, self-XOR zeroing, and execute-modified dynamic length.

## Important APIs/Data Structures
Macros `OC_INSN`, `NC_INSN`, and `XC_INSN` encode SSE-format instructions with raw opcodes. `test_oc()`, `test_nc()`, and `test_xc()` manipulate local buffers and use `get_cc()`/`dump_field()` from `test.h` to print CC and memory bytes.

## Control Flow
`main()` runs OR-character, AND-character, and XOR-character sections. `test_xc()` includes self-XOR lengths up to 256 bytes and an `ex` sequence for dynamic length near offset 260.

## Dependencies
Depends on `<stdio.h>` and local `test.h`. Requires s390x storage-to-storage instruction support, `ex`, and inline assembly memory constraints.

## Integration Points
Integrates with Valgrind's s390x memory logical instruction regression suite and checks both data writes and CC results.

## Risks
Length fields in storage-to-storage instructions are encoded as length-minus-one, which is easy to misread. Large local buffers and self-overlap exercise edge semantics that emulators often get wrong.

## Test/Build Signals
Passing output includes section labels, CC values, and hex byte dumps matching expected files. Diffs identify logical-op, length, or overlap handling bugs.
