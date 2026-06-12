# Research: sources/nasm/test/andbyte.asm

## Purpose

`andbyte.asm` is a focused 16-bit NASM encoding regression test for arithmetic and logical operations on `sp` with negative immediates. It checks that explicit `byte` and `word` size qualifiers, plus the unqualified immediate form, select the expected short or full-width encodings.

## Important APIs/Data Structures

- `bits 16` selects 16-bit operand and address defaults.
- The tested instruction set is `add`, `adc`, `and`, `sbb`, and `sub`.
- The operand pattern is consistently `sp, immediate`, with `-0x10` encoded as either sign-extended 8-bit or 16-bit immediate data.

## Control Flow

The file is linear test input with no labels or runtime execution path. Each opcode family is emitted three times: forced byte immediate, assembler-selected immediate width, and forced word immediate.

## Dependencies

The file depends only on NASM's x86 parser and encoder for 16-bit mode. It exercises immediate-size inference, sign-extension rules, and register-specific accumulator/non-accumulator opcode selection for `sp`.

## Integration Points

This fixture integrates with the NASM test suite as an assembly-only encoding case. It is useful when changing immediate optimization, operand-size matching, or signed constant handling in the instruction tables.

## Risks

The main risk is a silent encoding-size regression: an optimization pass could choose a word immediate when the byte form is valid, or could ignore the explicit `word` qualifier. Because all immediates are negative, signed range logic is also under test.

## Test/Build Signals

A successful signal is clean assembly in 16-bit mode with stable bytes for all fifteen instructions. Failures would appear as assembly errors, warnings about operand-size ambiguity, or byte diffs in the generated binary/listing output.
