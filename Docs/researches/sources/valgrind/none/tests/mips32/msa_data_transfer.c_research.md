# Research: sources/valgrind/none/tests/mips32/msa_data_transfer.c

## Purpose

`msa_data_transfer.c` is a Valgrind none-test for MIPS32 MSA data movement instructions. It exercises MSA vector loads, stores, immediate loads, vector moves, scalar insertion, scalar fill, and scalar extraction, then prints deterministic results for expected-output comparison.

The meaningful test body is guarded by `#if defined(__mips_msa)`. Without MSA support, the program prints `This test requires MSA extension.` and exits successfully.

## Important APIs/Data Structures

- `data[1040]` is a byte-addressed input buffer initialized at runtime with `data[i] = (char)i + 0xa0`.
- `base` points to `data + 512`, allowing both negative and positive instruction offsets while remaining inside the allocated buffer.
- `out[2]` is the shared 128-bit output sink for vector results and store tests.
- `TEST_LD(instruction, offset, WD, RS)` loads a vector from `offset(RS)` into `WD`, stores the vector to `out`, and prints it.
- `TEST_ST(instruction, offset, WD, RS)` loads a source vector, stores it through the tested store instruction to an address arranged so the write lands in `out`, then prints `out`.
- `TEST_LDI(instruction, imm, WD)` executes MSA immediate vector load instructions and stores the resulting vector.
- `TEST_MOVE(instruction, offset, WD, WS)` loads a source vector and tests vector-to-vector movement with `move.v`.
- `TEST_INSERT(instruction, offset1, offset2, WD, pos, RS)` loads a vector, loads a scalar GPR value, inserts it into one lane, and stores the vector.
- `TEST_FILL(instruction, offset, WD, RS)` loads a scalar GPR value, fills every vector lane with it, and stores the vector.
- `TEST_COPY(instruction, offset, WS, pos, RD)` loads a vector, copies one lane into a GPR with signed or unsigned extension, stores that scalar to a local `outi`, and prints it.

## Control Flow

`main()` sets `base = data + 512`, initializes the full byte buffer, and then expands a fixed sequence of macro-generated inline assembly blocks.

The load tests cover `ld.d`, `ld.w`, `ld.h`, and `ld.b`. Each case moves `base` into a chosen GPR, executes the target MSA load with a positive or negative offset, stores the resulting vector with `st.d`, and prints the two 64-bit halves.

The store tests cover `st.d`, `st.w`, `st.h`, and `st.b`. The macro first loads a vector from `base + offset`, then sets the tested base register to `((char *)out) - offset`, so the tested store instruction writes into `out` at a stable address regardless of the immediate offset.

The remaining sections exercise register and scalar transfer forms: `ldi.*` broadcasts/immediates, `move.v` copies a vector register, `insert.*` replaces a lane from a GPR, `fill.*` replicates a GPR value across lanes, and `copy_s.*`/`copy_u.*` extracts a lane into a GPR with the expected signedness.

## Dependencies

- Standard C dependencies are `<stdint.h>` and `<stdio.h>`, though this file mainly uses plain character and integer storage plus `printf`.
- The useful path requires MIPS32 MSA compiler and assembler support, including MSA registers `w0` through `w31`.
- Inline assembly uses MIPS GPRs `$t0` through `$t5`, vector loads/stores, scalar `lw`/`sw`, `move`, and `.set push`, `.set noreorder`, `.set pop`.
- Correctness depends on exact MSA instruction encodings and lane semantics for byte, halfword, word, and doubleword variants.

## Integration Points

- This file integrates with Valgrind's MIPS32 none-test suite through stdout-based regression comparison.
- It exercises Valgrind's MSA memory access implementation, immediate decoding, vector register copy behavior, GPR-to-vector lane insertion/fill, and vector-lane-to-GPR extraction paths.
- The varied offsets and register choices intentionally stress address calculation, sign of immediates, alignment-sensitive access widths, all 32 MSA vector registers, and several MIPS temporary GPRs used as base or scalar registers.

## Risks

- The test cannot be meaningfully built or run without MSA assembler support; the fallback path only reports that MSA is required.
- `char` signedness is implementation-defined in C, but the buffer is used as raw bytes by assembly. Expected output depends on the actual byte pattern, not C arithmetic after initialization.
- Store tests rely on pointer arithmetic that places the tested store at `out`; changing `out` type, alignment, or macro address calculation would alter the regression target.
- Output text and ordering are part of the test contract. Reordering invocations or changing format strings would require expected-output updates.
- The inline assembly clobbers list covers explicit GPRs and memory, but vector registers are named in the assembly template. This is appropriate for a standalone test, but fragile if reused in optimized application code.

## Test/Build Signals

- Non-MSA build signal: stdout contains only `This test requires MSA extension.`
- MSA build signal: stdout contains deterministic lines for `ld.*`, `st.*`, `ldi.*`, `move.v`, `insert.*`, `fill.*`, `copy_u.*`, and `copy_s.*` instruction forms.
- Coverage signal: each instruction family is invoked 32 times with varied vector registers, offsets, positions, and GPR operands. Covered families are `ld.b/h/w/d`, `st.b/h/w/d`, `ldi.b/h/w/d`, `move.v`, `insert.b/h/w`, `fill.b/h/w`, `copy_u.b/h`, and `copy_s.b/h/w`.
- Practical validation is a MIPS32 MSA-capable build plus stdout diffing under the Valgrind test harness against expected output.
