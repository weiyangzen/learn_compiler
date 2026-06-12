# Research: sources/valgrind/none/tests/arm64/atomics_v81.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_86b8116dfd7b_0001: lines 1-4157
- chunk_35a9ce242915_0002: lines 4158-7590

## Synthesized Findings

### chunk_86b8116dfd7b_0001 lines 1-4157

# Chunk Research: chunk_86b8116dfd7b_0001

Source path: `sources/valgrind/none/tests/arm64/atomics_v81.c`
Line range: 1-4157

## Scope

This chunk is the opening and first large execution slice of Valgrind's AArch64 ARMv8.1 atomics test program. It defines the local test harness macros, numeric pattern constants, and the beginning of `test_atomics()`. The visible runtime body allocates one 64-bit test memory cell and runs a long flat sequence of inline-assembly tests for ARMv8.1 load/store atomic and compare-and-swap instructions.

The chunk is not a complete translation unit by itself. It starts `test_atomics()` at line 187 but does not close the function in this range. The full file later frees additional allocations, closes `test_atomics()`, and defines `main()`.

## APIs And Data Defined

- Standard headers used here are `stdio.h`, `malloc.h`, `stdint.h`, and `string.h`.
- Local typedefs provide Valgrind-style scalar aliases: `UChar`, `UInt`, `Int`, `UShort`, `ULong`, and `Long`. In this chunk, `Int` and `ULong` are the actively used aliases.
- `CHECK(name, check_expr, size)` generates size-specific result validators. The chunk instantiates `add_check_64`, `add_check_16`, `add_check_8`, `clr_check_64`, and `eor_check_64`.
- `ATOMIC_TEST1(instruction, base_addr, mem_val_, rs_, chkfunc, size)` is the generic harness for load-operation atomics that return the original memory value in `Rt` and update memory from `mem_val` and `Rs`.
- `ATOMIC_TEST_CAS(instruction, rsz, base_addr, mem_val_, rs_, rt_, dsz)` is the harness for single-register CAS variants. It masks comparisons with `dsz`, allowing byte, word, and doubleword-width checks while using `ULong` C temporaries.
- `ATOMIC_TEST_CASP(instruction, rsz, base_addr, mem_val0_, mem_val1_, rs0_, rs1_, rt0_, rt1_)` is defined for pairwise CAS instructions but is not invoked in this chunk.
- Pattern constants cover 64-, 32-, 16-, and 8-bit values: all-5s, mostly-5s, all-As, mostly-As, all-Fs, mostly-Fs, ascending, descending, pi-like, and e-like test data. Not every width has every "MOST" variant.

Visible instruction coverage includes:

- `LDADD`, `LDADDA`, `LDADDL`, `LDADDAL` doubleword forms.
- `LDADDH`, `LDADDAH`, `LDADDALH`, `LDADDLH` halfword forms.
- `LDADDB`, `LDADDAB`, `LDADDALB`, `LDADDLB` byte forms.
- `LDCLR` doubleword only in this chunk; comments mark missing acquire/release, byte, and halfword variants as TODO.
- `LDEOR` doubleword only in this chunk; comments mark missing acquire/release, byte, and halfword variants as TODO.
- `CAS`, `CASA`, `CASAL`, and `CASL` word and doubleword forms.
- `CASB`, `CASAB`, `CASALB`, and the beginning of `CASLB` byte forms.

The visible body contains 322 `ATOMIC_TEST1` invocations and 2,568 `ATOMIC_TEST_CAS` invocations. No `ATOMIC_TEST_CASP` invocation occurs before line 4158.

## Control Flow

The visible runtime entry is `test_atomics()`. It allocates `mem` with `malloc(sizeof(ULong))`, then executes test groups in source order. There are no loops; coverage is expanded as repeated macro invocations separated by `printf()` section headers.

For `ATOMIC_TEST1`, each test follows this flow:

1. Convert C inputs to `ULong` locals `rs` and `mem_val`.
2. Print the instruction name and pre-test values.
3. Inline assembly moves the target address into `x5`, stores the initial memory value through `[x5]`, moves `rs` into `x11`, executes the requested instruction string, reloads memory, and copies `x12` into the C `rt` output.
4. Print the post-test memory value.
5. Validate that memory changed according to the selected checker and that `rt` equals the original memory value.

For `ATOMIC_TEST_CAS`, each test follows this flow:

1. Convert compare value `rs`, replacement value `rt`, and initial memory value to `ULong`.
2. Choose an 8-hex-digit or 16-hex-digit print width from the register-size token `w` vs `x`.
3. Compute expected swap behavior in C as `rs == mem_val`.
4. Inline assembly moves the address to `x5`, stores the initial value, sets compare/replacement registers `w11/w12` or `x11/x12`, executes the selected CAS instruction, and reloads memory.
5. Validate that memory equals the replacement when the compare matched, or remains the initial value when it did not, after applying the supplied data-size mask.

There is no conditional branching in the test driver except inside macro-generated validation logic. The effective control flow is a deterministic print-and-test stream intended to be compared against Valgrind/VEX AArch64 instruction behavior.

## State And Data Effects

- The primary mutable state in this chunk is the single allocated `ULong *mem` at line 189. Every visible test writes an initial value to this address and then executes one target atomic instruction against it.
- Inline assembly uses fixed architectural registers: `x5` as base address, `x11`/`w11` for source or expected value, `x12`/`w12` for returned or replacement value, and `x13`/`w13` as the staging register for the initial store. `ATOMIC_TEST_CASP` also reserves `x8` through `x11`, `x13`, and `x14`, though it is unused in this range.
- All inline assembly blocks declare `"memory"` clobbers and relevant register clobbers. The C compiler sees each block as volatile and cannot reorder memory across it freely.
- Output state is mostly textual: the harness prints before/after rows and appends `FAIL:` messages for mismatches. There is no accumulated pass/fail counter and no nonzero exit status generated in this chunk.
- The load-operation checks model wrapping integer arithmetic and bitwise behavior by casting through fixed-width signed integer types generated from `stdint.h`, such as `int64_t`, `int16_t`, and `int8_t`.
- CAS checks use explicit masks like `0xFFFFFFFF` and `0xFF`; byte CAS in this chunk intentionally checks only the low byte of the loaded memory word.

## Dependencies

- This file depends on an AArch64 compiler that accepts ARMv8.1 atomic mnemonics. The compile comment requests `aarch64-linux-gnu-gcc -march=armv8.1-a -Wall -g -O0`.
- Runtime execution depends on an ARMv8.1-A capable CPU or an emulator/Valgrind target that implements the tested atomics.
- The harness is highly dependent on GNU C inline assembly syntax, fixed AArch64 register names, and token-pasted register-size modifiers such as `%w0` and `%x0`.
- `strcmp()` from `string.h` is used inside `ATOMIC_TEST_CAS` and `ATOMIC_TEST_CASP` to choose print widths based on macro token text.
- `printf()`, `malloc()`, and later `free()` come from libc. This chunk allocates but does not visibly free `mem`; cleanup is outside the requested range.
- The broader Valgrind test framework likely consumes the program's stdout as the behavioral oracle, but no `.exp` file or harness runner is visible in this chunk.

## Risks And Invariants

- The source path is named `atomics_v81.c`, while the compile comment refers to `atomics_v8.1.c` and output `atomics_v8.1`. That may be historical naming drift, but it is a visible documentation mismatch.
- The fixed-register inline assembly is fragile. Any change to clobbers, early-clobber constraints, or hard-coded registers can make the C compiler allocate operands unsafely or can change the instruction under test.
- The `CHECK` macro uses signed fixed-width arithmetic for expected `add` results. Signed overflow in C is undefined, so tests involving values such as `-1`, all-Fs, or large patterned constants rely on compiler behavior that is risky in strict C terms even at `-O0`.
- `ATOMIC_TEST_CAS` determines whether a swap should happen with full-width `rs == mem_val`, but byte-width tests later validate only `mem_val_after & 0xFF`. If high bits differ while low bits match, the C-side swap expectation may not reflect byte-CAS architectural compare semantics.
- The same `ULong *mem` allocation is used for byte, halfword, word, and doubleword atomics. This gives sufficient alignment, but byte and halfword tests intentionally operate on the low-address part of an 8-byte cell and only partially validate memory.
- `malloc()` return values are not checked in this chunk.
- The harness has no aggregate failure state. It emits `FAIL:` text but does not force an immediate process failure from within this range.
- The huge unrolled call sequence is easy to desynchronize manually. The repeated groups encode coverage by convention rather than by data-driven loops, so adding or removing a pattern can silently break symmetry across instruction variants.
- TODO comments show that `LDCLR` and `LDEOR` coverage is incomplete compared with `LDADD`.

## Unresolved Cross-Chunk References

- `test_atomics()` continues after line 4157. This chunk ends in the middle of the `CASLB <Ws>, <Wt>, [<Xn|SP>]` section, after the `MOSTas_32` versus `ALLfs_32` cases and before the remaining `MOSTas_32`, `ALLfs_32`, `MOSTfs_32`, `UP_32`, `DOWN_32`, and later groups.
- The closing cleanup for `mem`, additional allocations such as pairwise CAS memory, and `main()` are outside this chunk. In the full file, `main()` calls `test_atomics()` and returns `0`.
- Pairwise CAS tests are only scaffolded here through `ATOMIC_TEST_CASP`; their actual instruction coverage appears later in the file.
- Any expected-output file, build-system rule, or Valgrind test metadata that decides whether `FAIL:` lines fail the test is outside the requested range.
- The architectural correctness of acquire/release ordering suffixes cannot be validated from this single-threaded harness alone. This chunk tests functional memory results and returned values, not inter-thread ordering.


### chunk_35a9ce242915_0002 lines 4158-7590

# Chunk Research: chunk_35a9ce242915_0002

Source path: `sources/valgrind/none/tests/arm64/atomics_v81.c`
Line range: 4158-7590

## Scope

This chunk is the final, generated-style portion of the ARMv8.1 atomic instruction test program. It lives inside `test_atomics()` for almost the whole range, starts in the middle of the `CASLB` byte-release test matrix, then continues through the remaining halfword compare-and-swap tests, all pair compare-and-swap tests, cleanup, and `main()`.

The chunk contains no new macros, typedefs, or helper functions. Its executable surface is a dense sequence of `printf` section labels and calls to the pre-existing `ATOMIC_TEST_CAS` and `ATOMIC_TEST_CASP` macros. These macros expand to inline AArch64 assembly, seed memory, run one atomic instruction, reload memory, and print a failure when the observed memory result does not match the expected swap/no-swap behavior.

## APIs And Entry Points

- `test_atomics()` continues from earlier chunks and remains the core test driver. In this line range it executes compare-and-swap instruction matrices and releases both heap buffers used by the test.
- `main()` is fully visible at the end of the chunk. It calls `test_atomics()` and returns `0`.
- The visible macro APIs used here are:
  - `ATOMIC_TEST_CAS(instruction, rsz, base_addr, mem_val_, rs_, rt_, dsz)` for single-location CAS tests. In this chunk it is used 1,016 times.
  - `ATOMIC_TEST_CASP(instruction, rsz, base_addr, mem_val0_, mem_val1_, rs0_, rs1_, rt0_, rt1_)` for pair CAS tests. In this chunk it is used 1,408 times.

Instruction families covered in this chunk:

- Single-register byte/halfword CAS via `ATOMIC_TEST_CAS`: the tail of `caslb`, then full `cash`, `casah`, `casalh`, and `caslh` sections.
- Pair 32-bit CAS via `ATOMIC_TEST_CASP`: `casp`, `caspa`, `caspal`, and `caspl` using `w8/w9` as compare registers and `w10/w11` as replacement registers.
- Pair 64-bit CAS via `ATOMIC_TEST_CASP`: `casp`, `caspa`, `caspal`, and `caspl` using `x8/x9` as compare registers and `x10/x11` as replacement registers.

## Control Flow

The control flow is intentionally linear:

1. The range starts inside the `CASLB <Ws>, <Wt>, [<Xn|SP>]` section, completing the remaining value-pattern combinations for the byte-sized release CAS instruction.
2. It runs four halfword single-CAS sections: `CASH`, `CASAH`, `CASALH`, and `CASLH`.
3. It calls `free(mem)` after all single-address CAS tests finish.
4. It allocates `memp = malloc(sizeof(ULong) * 2)` for pair CAS tests.
5. It runs 32-bit pair CAS sections for no ordering suffix, acquire, acquire-release, and release forms.
6. It runs the same four pair CAS ordering forms for 64-bit registers.
7. It calls `free(memp)`, exits `test_atomics()`, and `main()` invokes `test_atomics()`.

There are no loops or branches in the source text. Branching is inside the macro expansions: each macro computes whether the compare value should match the seeded memory, executes the instruction, then checks either the swap result or no-swap result.

## State And Data Effects

The chunk operates on two heap buffers created in `test_atomics()`:

- `mem` is a single `ULong *` allocated before this chunk. The visible single-CAS calls reuse it as the target address and then release it with `free(mem)`.
- `memp` is allocated inside this chunk as two `ULong` slots and is used by all pair-CAS calls. It is released with `free(memp)` before `test_atomics()` returns.

Each `ATOMIC_TEST_CAS` call resets memory before executing the instruction. The macro moves the base address into `x5`, stores `mem_val` at `[x5]`, moves the compare operand into `w11`, moves the replacement operand into `w12`, executes the instruction string, reloads the resulting memory, and checks only the data-size mask supplied by the call. In this chunk that mask is `0xFF` for the byte-sized tail of `caslb` and `0xFFFF` for halfword `cash/casah/casalh/caslh`.

Each `ATOMIC_TEST_CASP` call resets two adjacent memory words before executing the instruction. The macro stores `mem_val0` and `mem_val1` with `stp`, loads compare operands into register pair `w8/w9` or `x8/x9`, loads replacement operands into `w10/w11` or `x10/x11`, executes the pair CAS instruction, reloads both memory words with `ldp`, and validates that both compare operands matched before expecting a swap.

The test patterns are constants defined before this chunk. Visible uses include `ALL5s_32`, `MOST5s_32`, `ALLas_32`, `MOSTas_32`, `ALLfs_32`, `MOSTfs_32`, `UP_32`, `DOWN_32`, `PI_32`, `E_32`, and their 64-bit pair-test counterparts. The single-CAS sections use three-call groups for each memory/compare/replacement pattern: compare mismatch with zero memory, compare mismatch with zero compare, and compare match with equal memory/compare values. The pair-CAS sections use analogous paired values for low/high halves.

## Dependencies

- Requires an AArch64 compiler and assembler that accept ARMv8.1 atomic instructions. The compile note near the top of the file uses `aarch64-linux-gnu-gcc -march=armv8.1-a`.
- Depends on standard C library facilities from headers outside this chunk: `printf`, `malloc`, `free`, and `strcmp`.
- Depends on local typedefs and macros declared before this chunk: `ULong`, `Int`, `ATOMIC_TEST_CAS`, `ATOMIC_TEST_CASP`, and all test-pattern constants.
- Depends on GCC-style extended inline assembly and register names. The macros hard-code registers `x5`, `x8`-`x14`, and their `w` aliases, and include a `"memory"` clobber.
- Semantically depends on the target instruction definitions for ARMv8.1 CAS/CASP acquire, release, and acquire-release variants. The chunk validates data-result behavior, not memory-ordering behavior.

## Risks And Invariants

- The chunk is extremely repetitive, so copy/paste drift is the main maintenance risk. A wrong instruction mnemonic, mask, register width token, or pattern constant could compile but test the wrong case.
- The single-CAS macro computes swap eligibility with full `ULong` equality before checking a masked result. For byte and halfword instructions this remains correct for the visible cases because the pattern constants are chosen so equality/mismatch is deliberate, but future high-bit-only cases would need care.
- `mem` and `memp` allocation results are not checked for `NULL`. This is consistent with a small test program but is still a possible failure mode outside normal test conditions.
- Pair-CAS tests require appropriate alignment for paired atomic memory operands. `malloc(sizeof(ULong) * 2)` should provide sufficient alignment for `ULong`, but the exact architectural pair-atomic alignment expectation is an external assumption.
- The visible tests validate final memory contents only. They do not verify that compare registers are updated with the loaded old value after a failed compare, and they do not directly validate acquire/release ordering semantics.
- Output volume is large: every macro invocation prints before/after state, with failures embedded in the printed stream. Test harnesses must compare or filter this output accordingly.

## Unresolved Cross-Chunk References

- The chunk starts after the `CASLB` section heading and initial `caslb` cases. Lines before 4158 contain the beginning of `CASLB`, including the simple 0/1 cases and earlier pattern groups.
- Definitions for `ATOMIC_TEST_CAS`, `ATOMIC_TEST_CASP`, typedefs, includes, and test-pattern constants are outside this chunk near the top of the file.
- The allocation of `mem` happens before this chunk; only its later use and `free(mem)` are visible here.
- Earlier chunks contain all load-add/load-clear/load-eor tests and earlier CAS sections. This chunk only documents the tail of the file and should be merged with prior chunk reports for a complete per-file view.

