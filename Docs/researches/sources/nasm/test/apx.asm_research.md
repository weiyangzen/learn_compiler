# Research: sources/nasm/test/apx.asm

## Purpose

`apx.asm` is a 64-bit NASM parser and encoder regression fixture for Intel APX syntax. It covers conditional compare forms, extended general-purpose registers, push/pop pair syntax, APX no-flags and zero-upper decorators, EVEX selection, immediate sizing, and condition-code set forms.

## Important APIs/Data Structures

- `bits 64` enables long-mode register and addressing syntax.
- APX-specific decorators include `{dfv=...}`, `{nf}`, `{zu}`, and `{evex}`.
- Extended registers such as `r25b`, `r25d`, `r27`, and `r31` test EGPR encoding.
- Conditional compare examples use `ccmpnz`, while arithmetic and flag-setting coverage uses `add` and `setc`.

## Control Flow

The file is linear assembly input. It first exercises `ccmpnz` variants over register, memory, and immediate operands; then tests `push`, `pushp`, `pop`, and pair syntax; then expands many `add` forms across byte and dword operands, memory/register combinations, EGPR addressing, decorators, and immediate widths; finally it checks `setc` output sizes and APX decorators, with invalid forms gated behind `%ifdef ERR`.

## Dependencies

The test depends on NASM APX instruction-table support, EVEX/APX prefix encoding, decorator parsing, EGPR register classes, and immediate-size matching. It does not depend on runtime libraries.

## Integration Points

This fixture is relevant to the instruction parser, operand matcher, prefix/decorator normalization, and x86 encoder. The `%ifdef ERR` block lets a negative-test configuration enable forms expected to fail, while the default path remains an assembly-success test.

## Risks

APX syntax is dense and ambiguous: decorator order, pair-register notation, and three-operand arithmetic can be confused with older encodings. Immediate forms on memory operands are especially sensitive because `byte`, `dword`, and `strict dword` should drive different match paths.

## Test/Build Signals

A successful default build assembles without errors in 64-bit mode and emits stable encodings for APX forms. With `ERR` defined, the deliberately invalid `setc` memory-size/decorator cases should be rejected rather than silently encoded.
