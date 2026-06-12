# Research: sources/valgrind/none/tests/x86/x86locked.c

## Purpose
This x86-only regression test validates Valgrind's decoding, execution, and condition-code modelling for lock-prefixed memory instructions. It covers arithmetic, logical, unary, and bit-test operations, then reduces the huge output space to a deterministic CRC so the test can remain compact in normal regression runs.

## Important APIs/Data Structures
The file defines local Valgrind-style scalar aliases such as `UInt`, `UChar`, `ULong`, `Long`, `UWord`, and `HChar`. `myrandom()` is a deterministic multiply-with-carry generator used by the bit-test stress paths.

The CRC machinery is centered on `crc32Table`, `crcBytes()`, `crcFinalise()`, global `theCRC`, global `outBuf`, and `send()`. The generated test functions write formatted trace records into `outBuf`; `send()` validates the buffer shape and folds each trace into `theCRC`. `VERBOSE` can be changed to print each trace.

The main instruction generators are `GEN_do_locked_G_E`, `GEN_do_locked_imm_E`, and `GEN_do_locked_unary_E`. They emit noinline functions for `lock` forms of `add`, `or`, `adc`, `sbb`, `and`, `sub`, `xor`, `dec`, `inc`, `neg`, and `not` over byte, word, and long memory operands. Flag constants `CC_C`, `CC_P`, `CC_A`, `CC_Z`, `CC_S`, `CC_O`, and `CC_MASK` define the tested condition-code subset.

Bit-test helpers include `btsl_mem()`, `btsw_mem()`, `btrl_mem()`, `btrw_mem()`, `btcl_mem()`, `btcw_mem()`, `btl_mem()`, and `btw_mem()`, all implemented with inline assembly and `setc`/`setb` to capture the carry flag. `mash_mem_L()` and `mash_mem_W()` exercise immediate bit-test forms on the low four bits of a memory word.

## Control Flow
The generated locked arithmetic/logical functions iterate across selected operand values from `val[]` and all combinations of the six tracked input flags. Each iteration places the intended flags, register operand, and memory operand address into a small `block[]`, restores flags with `pushl`/`popfl`, executes the lock-prefixed instruction against memory through `ebx`, captures output flags with `pushfl`, and sends a trace record containing operands, input flags, output memory value, and masked output flags.

The immediate generators do the same flag sweep for each selected memory value and immediate literal. The unary generators sweep each selected memory value and input flag combination for `dec`, `inc`, `neg`, and `not`.

`do_bt_G_E_tests()` allocates a 200-byte zeroed block, offsets the working pointer into its middle, then performs 10,000 deterministic random bit operations with signed bit offsets in the range `-800..799`. It records a carry-dependent accumulator and final memory digest for long and word forms. `do_bt_imm_E_tests()` runs low-nibble immediate bit-test sequences for values `0x0..0xf`.

`main()` calls every generated locked instruction test, then the register-indexed and immediate bit-test tests. It finalizes `theCRC` and compares it to expected CRC `0xB2D75045`, printing either a pass line or a failure line with diagnostic guidance.

## Dependencies
The file includes `<stdio.h>`, `<stdlib.h>`, and `<assert.h>`. It depends on GCC-style x86 inline assembly, 32-bit register names, `pushfl`/`popfl`, and memory operands reachable through 32-bit `ebx`, so it is specific to the x86 test directory. It uses `calloc()`/`free()` for bit-test memory blocks and `sprintf()` for trace creation.

## Integration Points
This source is intended to be built and run by Valgrind's `none/tests/x86` regression harness. Its output is deliberately reduced to one CRC status line, making it suitable for `.stdout.exp` comparison. The comment near the end also documents an integration expectation for disassembly-based auditing: the compilation unit should contain 87 lock-prefixed instructions after excluding unrelated symbol names.

## Risks
The inline assembly assumes 32-bit x86 conventions and writes to flags directly, so compiler mode, ABI, or register allocation changes can break the test rather than the emulator. The cast of a memory address through `(int)(long)` is safe only for the intended 32-bit x86 build. Because the expected result is a CRC over many trace lines, a single semantic or formatting change causes a broad failure without immediately localizing the specific instruction. `sprintf()` writes into a fixed 1024-byte buffer, guarded only by assertions in `send()`.

## Test/Build Signals
The primary success signal is stdout containing `x86locked: PASS: CRCs actual 0xB2D75045 expected 0xB2D75045`. A mismatch prints `x86locked: FAIL` with actual and expected CRCs and suggests enabling `VERBOSE` for diagnosis. Assertion failures indicate internal buffer, carry-value, or allocation assumptions were violated.
