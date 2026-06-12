# Research: sources/valgrind/none/tests/nanomips/load_store.S

## Purpose

`load_store.S` is a generated-style nanoMIPS instruction regression test for Valgrind's `none` tool. It exercises byte, halfword, word, indexed, special-base, immediate-load, scaled-address, multiple-register, stack-save, and stack-restore encodings, then prints deterministic observations for comparison against `load_store.stdout.exp`.

## Important APIs and Data Structures

- Data fixtures include `test_data`, `test_data2`, and `test_ints`, which provide known byte/halfword/word patterns and integer operands.
- Format strings such as `reg_name_*` and `print_4_hex_num` encode the expected textual trace shape.
- Core assembler macros include `LOAD_ONE`, `LOAD_ONE_INDEXED`, `STORE_ONE`, `STORE_ONE_INDEXED`, `LOAD_ONE_SPECIAL`, `STORE_ONE_SPECIAL`, `LOAD_IMMIDIATE`, `LOAD_IMMIDIATE_HI`, `THREE_REG_1_IMM`, and `LOAD_STORE_MULTIPLE`.
- Helper routines `cleanup_test_data2` and `print_test_data2` reset and dump the 16-word `test_data2` array.
- External output is routed through `mwrap_printf`, reached via `lapc[48] $t9, mwrap_printf` and `jalrc $t9`.

## Control Flow

`main` saves `$ra`, then runs long linear blocks of macro-expanded test cases. Load macros initialize a base register, execute the target load, move the observed value to a printf argument register, and print. Store macros initialize memory, execute the target store, print the affected words, and restore the original two-word `test_data` fixture. Later sections test `lwm`/`swm`, `restore.jrc`, `restore`, and `save` sequences by arranging stack or memory state, executing the instruction, and printing register or memory state.

## Dependencies

The file depends on a nanoMIPS assembler that accepts bracketed instruction forms such as `lb[u12]`, `lwxs[32]`, `restore.jrc[16]`, and `save[32]`. It also depends on the C wrapper symbol `mwrap_printf`, libc `printf` through that wrapper, and the Valgrind test harness that compiles and compares stdout.

## Integration Points

The test integrates with `none/tests/nanomips` build rules and the matching `.vgtest`/`.stdout.exp` artifacts. It is specifically useful to the nanoMIPS decoder, lifter, register allocator, stack-frame handling, memory-endianness behavior, and instruction printer paths in Valgrind/VEX.

## Risks

Because this file mutates shared fixture memory and uses many caller-saved and special registers, a bad macro edit can cascade into many false failures. `$gp`, `$sp`, `$fp`, and `$ra` handling is fragile because some sections intentionally save, overwrite, and restore them. Host endianness, assembler syntax support, alignment requirements, or printf calling-convention differences can change output without indicating a Valgrind translation bug.

## Test and Build Signals

The primary success signal is stdout matching `sources/valgrind/none/tests/nanomips/load_store.stdout.exp`; its first lines show formatted instruction names, result values, addressing modes, and offsets. Build failures usually indicate missing nanoMIPS assembler support or unresolved `mwrap_printf`. Runtime failures appear as mismatched memory dumps, wrong sign/zero extension, or incorrect stack/register restore traces.
