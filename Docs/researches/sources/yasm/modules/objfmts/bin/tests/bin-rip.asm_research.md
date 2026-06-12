# Research: sources/yasm/modules/objfmts/bin/tests/bin-rip.asm

## Purpose
This fixture tests RIP-relative addressing in flat binary output for absolute EQU symbols, text labels, and data labels.

## Important APIs/Data Structures
It uses `bits 64`, `org 0x100`, `foo_equ equ 0x12345678`, `.text` and `.data` sections, labels `foo_text` and `foo_data`, and memory operands of the form `[symbol wrt rip]`.

## Control Flow
The code emits two `nop` instructions, six RIP-relative loads into `rax` and `rbx`, then data bytes and the `foo_data` label.

## Dependencies
It depends on x86-64 RIP-relative encoding, `wrt rip` expression semantics, cross-section address resolution, and binary output's absolute folding of labels under ORG.

## Integration Points
The fixture is run by `bin_test.sh` and compared against `bin-rip.hex`.

## Risks
RIP-relative offsets are sensitive to instruction length and current-position calculations. Cross-section data references must be resolved without relocation support in the bin object format.

## Test/Build Signals
A pass indicates the generated RIP displacements match the expected bytes in `bin-rip.hex`.
