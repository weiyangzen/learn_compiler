# Research: sources/valgrind/none/tests/amd64/insn_basic.def

## Purpose

This file is declarative test data for `gen_insn_test.pl`. It describes amd64 integer, bit, flag, move, shift/rotate, compare, exchange, and logical instruction cases using a compact line format. Each active line becomes one generated C test that initializes operands, executes the named instruction, and verifies registers, memory pseudo-operands, and/or selected `rflags` bits.

## Important APIs/Data Structures

- The file format is `instruction [presets :] [arguments] [=> results]`.
- Presets such as `rflags[mask,set]` initialize status flags before instruction execution.
- Arguments use typed operand descriptors such as `imm8[...]`, `r8.ub[...]`, `r16.uw[...]`, `r32.ud[...]`, `r64.uq[...]`, `m8.ub[...]`, `m16.uw[...]`, `m32.ud[...]`, and `m64.uq[...]`.
- Results reference argument positions with `0`, `1`, and so on, or name architectural state such as `rflags[mask,set]`.
- Lines beginning with `#` are skipped by the generator; many disabled cases use `###` to document known-uncovered or problematic variants while keeping them inert.
- Numeric values include decimal, hexadecimal, signed immediates, and width-specific unsigned expectations.

## Control Flow

The file itself has no runtime control flow; input order controls generated-test order. `gen_insn_test.pl` reads each active row, assigns a per-mnemonic sequence number, emits a C function, and later emits `main()` calls in the same order. Instruction groups are organized by mnemonic families, starting with carry arithmetic (`adc`), arithmetic/logical operations (`add`, `and`, `xor`), bit scan and bit test operations, sign extension instructions, flag operations, comparisons, and continuing through data movement, shifts, rotates, `test`, `xadd`, and `xchg`.

Each active row specifies just enough state to validate the intended behavior. For example, carry-sensitive `adc*` cases preset the carry flag, `bt*` and compare/test cases validate specific flag masks, and read-modify-write memory forms expect both source-return and destination-update values where applicable.

## Dependencies

This file depends on the grammar implemented in `gen_insn_test.pl`; it is not a standalone assembler or C source. It assumes the generator's operand type maps, register allocator, flag-mask handling, and AT&T syntax emission. The generated tests require an amd64 compiler/assembler and the runtime signal/stdio support emitted by the generator.

## Integration Points

The direct integration point is generation of an amd64 instruction-test executable, likely paired with an expected stdout file for `insn_basic`. The file provides broad behavioral coverage for Valgrind's integer instruction decoder and executor. It also serves as a compact regression inventory: adding a row adds a generated function and a new expected output line, while prefixing a row with `#` removes it from active coverage without deleting the documented case.

## Risks

Because the file is data interpreted by regexes, syntax drift can break generation globally. Some disabled `###` rows show that not every natural operand form is active, so coverage is broad but not exhaustive. Expected flag masks intentionally check selected bits rather than the full `rflags` word; this avoids unstable reserved bits but can miss regressions in unchecked flags. Immediate sign-extension cases are subtle, especially for 64-bit instructions with `imm32` operands, and must match the generator's literal handling.

## Test/Build Signals

Generation success is the first signal: every active row must parse cleanly through `gen_insn_test.pl`. Build success then confirms that emitted AT&T assembly is accepted by the amd64 toolchain. Runtime success is expressed through generated stdout lines ending in `... ok`; mismatches produce `... not ok` plus actual/expected values, and unsupported instructions produce `... failed` via the generator's `SIGILL` path. The source file itself should not be edited to mark checklist progress.
