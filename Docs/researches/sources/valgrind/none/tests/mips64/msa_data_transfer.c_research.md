# Research: sources/valgrind/none/tests/mips64/msa_data_transfer.c

## Purpose

This file is a standalone Valgrind `none/tests` C test for MIPS64 MSA data-transfer instructions. It exercises vector loads, vector stores, vector immediate loads, register-to-register vector moves, scalar insert/fill operations into vectors, and vector element copy-out operations. The test prints deterministic output for each case so the surrounding regression harness can compare native and Valgrind behavior.

The executable is guarded by `#if defined(__mips_msa)`. On non-MSA builds it prints `This test requires MSA extension.` and returns success.

## Important APIs/Data Structures

- `data[1040]`: byte-addressed input region initialized in `main` with `(char)i + 0xa0`. The size allows offsets from `base` across a wide negative and positive range while staying inside the array.
- `base`: pointer set to `data + 512`, giving the inline assembly a centered address for signed load/store offsets.
- `out[2]`: 128-bit output buffer used to print vector results after load, store, immediate, move, insert, and fill tests.
- `TEST_LD(instruction, offset, WD, RS)`: loads an MSA vector from `base + offset` using `ld.b`, `ld.h`, `ld.w`, or `ld.d`, then stores it to `out` with `st.b`.
- `TEST_ST(instruction, offset, WD, RS)`: loads a vector from `base + offset`, stores it through the tested `st.*` instruction into an adjusted address that targets `out`, then prints `out`.
- `TEST_LDI(instruction, imm, WD)`: tests `ldi.b/.h/.w/.d` by filling a vector register from an immediate and storing the result.
- `TEST_MOVE(instruction, offset, WD, WS)`: tests `move.v` after loading a source vector.
- `TEST_INSERT(instruction, offset1, offset2, WD, pos, RS)`: tests `insert.b/.h/.w/.d` by loading an initial vector, loading a scalar GPR value, inserting it into a selected lane, and printing the updated vector.
- `TEST_FILL(instruction, offset, WD, RS)`: tests `fill.b/.h/.w/.d` by broadcasting a scalar GPR value into all lanes of a vector register.
- `TEST_COPY(instruction, offset, WS, pos, RD)`: tests `copy_u.*` and `copy_s.*` by loading a vector, copying one lane into a GPR, storing that GPR to `outl`, and printing the scalar result.

The file invokes 28 instruction forms with 32 cases each: `ld`, `st`, `ldi`, `insert`, and `fill` over `.b/.h/.w/.d`, `move.v`, unsigned copy over `.b/.h/.w`, and signed copy over `.b/.h/.w/.d`.

## Control Flow

`main` first sets `base = data + 512` and initializes every byte of `data`. Under `__mips_msa`, it then executes a generated list of macro invocations in fixed order. Each invocation is independent and prints one output line.

The macros share the same general flow: move `base` or an adjusted `out` address into a selected temporary GPR, execute one MSA data-transfer instruction, write the vector or scalar result to a C object, and print the result in hexadecimal. The offset set intentionally includes negative, positive, zero, edge, and unaligned values appropriate to each lane width, so decoder and address-generation behavior are exercised broadly.

There is no loop over the generated test cases; the source expands every case explicitly. The only C loop is the initial byte initialization loop for `data`.

## Dependencies

- Standard C headers: `stdint.h` and `stdio.h`.
- MIPS64 GNU-style inline assembly with MSA vector registers `w0` through `w31`.
- MIPS general-purpose temporary registers `$t0`, `$t8`, and caller-selected `$t0` through `$t3` operands.
- Compiler-defined `__mips_msa`.
- Assembler support for `.set push`, `.set noreorder`, MSA load/store/immediate/move/insert/fill/copy instructions, scalar `ld`, `sd`, and `move`.

## Integration Points

This test lives in `sources/valgrind/none/tests/mips64` and is intended to be run as an architecture-specific regression test. Its integration contract is stdout: the surrounding test framework can compare each printed line against expected output to catch changes in Valgrind's MIPS64 MSA instruction translation.

The file specifically stresses integration between scalar GPR state, vector register state, memory addressing, lane indexing, sign extension, zero extension, vector store formatting, and the MSA decoder. The insert/fill/copy cases are especially useful for validating transfers crossing the GPR/vector boundary.

## Risks

- The source is not portable C; it requires a MIPS64 compiler and assembler with MSA support.
- Inline assembly uses fixed vector registers but does not expose vector-register clobbers to the C compiler. The test relies on each macro fully controlling the relevant MSA registers before observing output.
- The store tests depend on `((char*)out) - offset` so that the tested store to `offset(RS)` lands on `out`. That is compact but easy to break if the macro or output object layout changes.
- Printed vector word order and byte interpretation are endian-sensitive.
- The `data` initializer casts integer values to `char`, so signedness of plain `char` can affect C-level representation, although the assembly observes raw bytes and the pattern is intended to wrap modulo 256.
- Many offsets are near the available window around `base`; changing `data` size or base placement without recomputing offsets can create out-of-bounds assembly memory accesses.

## Test/Build Signals

- Compile signal: successful MIPS64 MSA compilation should accept all inline assembly mnemonics and lane-index forms.
- Runtime signal: successful execution prints 896 generated test lines, then returns `0`.
- Regression signal: changes in MSA load/store width handling, immediate replication, lane insertion, fill broadcast, signed copy, unsigned copy, or GPR/vector transfer semantics should produce changed stdout.
- Local research signal: no build or test was run for this report because the current environment is not assumed to provide MIPS64 MSA execution.
