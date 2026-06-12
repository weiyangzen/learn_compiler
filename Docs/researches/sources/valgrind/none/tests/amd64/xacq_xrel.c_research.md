# Research: sources/valgrind/none/tests/amd64/xacq_xrel.c

## Purpose
This test checks parsing and execution of Intel `xacquire` and `xrelease` hardware lock elision prefixes on the instruction forms documented for those prefixes.

## Important APIs/Data Structures
Macro generators `GEN_BINARY` and `GEN_UNARY` create functions for arithmetic/logical and unary locked memory operations across q/l/w/b widths. Handwritten helpers cover bit test/modify (`btc`, `btr`, `bts`), `cmpxchg`, `cmpxchg8b`, `xadd`, `xchg`, no-lock `xchg`, and `xrelease mov` forms.

## Control Flow
`main()` calls every generated and handwritten helper. Each helper initializes a volatile `ULong`, emits a sequence of prefixed instructions through inline assembly, and prints the final memory value labelled by instruction name.

## Dependencies
The file depends on `<stdio.h>`, GCC amd64 inline assembly, HLE prefix mnemonic support, and locked memory instruction semantics.

## Integration Points
The amd64 makefile distributes `xacq_xrel.stderr.exp`, `xacq_xrel.stdout.exp`, and `xacq_xrel.vgtest`, and conditionally builds it with transactional-memory related tests.

## Risks
Assembler support for `xacquire`/`xrelease` mnemonics is required. Some inline constraints are noted as imperfect for instructions that also write an input register, but the test's main observation is the memory result. Prefix legality is instruction-specific, so adding cases needs care.

## Test/Build Signals
Expected stdout is a fixed list of `result for '<insn>' is <hex>` lines. Decode failures or incorrect treatment of HLE prefixes change either process behavior or final memory values.
