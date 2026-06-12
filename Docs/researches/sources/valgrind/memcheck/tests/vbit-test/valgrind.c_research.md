# Research: sources/valgrind/memcheck/tests/vbit-test/valgrind.c

## Purpose
This file is the bridge between the C test harness and Valgrind/Memcheck IR injection. It prepares an `IRICB` payload, sets operand V-bits in guest memory, triggers injected VEX IR execution, and reads result V-bits back.

## Important APIs/Data Structures
`new_iricb` fills an `IRICB_vbit_payload` with opcode, operand/result addresses, operand/result `IRType`s, rounding mode, operand count, and immediate metadata. `valgrind_execute_test` is the main execution API used by arity-specific tests.

## Control Flow
Execution sets V-bits for each input operand with `VALGRIND_SET_VBITS`, optionally prints operands, emits `VALGRIND_VEX_INJECT_IR`, reads the result with `VALGRIND_GET_VBITS`, then marks operand values defined to suppress confusing follow-on diagnostics.

## Dependencies
It depends on `memcheck.h` for Valgrind client requests and `vtest.h` for shared operand/test structures, `IRICB`, and utility functions.

## Integration Points
`main.c` calls `new_iricb` and `valgrind_vex_init_for_iri`; `unary.c`, `ternary.c`, and `qernary.c` call `valgrind_execute_test`. The comments identify special handling for `Ity_I1`, which is stored through a 4-byte container expected by IR injection.

## Risks
The file assumes it is running under Memcheck and that client requests succeed. Incorrect byte sizes, especially for `Ity_I1`, would create false failures or assertions.

## Test/Build Signals
Assertions check client-request return codes and immediate V-bit readback after setting operands. Verbose level above two prints per-test operands, rounding mode, and result.
